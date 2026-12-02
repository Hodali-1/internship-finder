# InternPath

**Find your first real work experience.** InternPath is a website that finds internships. You type a role and a city, and it shows live listings that you can filter, sort, and save.

| | |
|---|---|
| **Live site** | http://35.179.146.25 |
| **Demo video** | https://www.loom.com/share/6485f5d634f249e3818f4768d71f85a5 |
| **Source code** | https://github.com/Hodali-1/internship-finder |

---

## What it is and why it is useful

Finding a first internship usually means checking many job sites. InternPath puts live listings in one place and keeps only roles whose titles say intern, trainee, graduate, apprentice, or learnership. Users can narrow the list by field, city, and salary, and save the listings they like to come back to later.

## The three parts

**1. The page (front end).** `index.html`, `style.css`, and `app.js` in the `public` folder draw the search boxes, filters, and result cards. When you press Search, the page asks the app's own server for listings and displays them. It never talks to Adzuna directly.

**2. The server (`server.js`).** It does three jobs:
- It hands the page to the browser.
- It receives each search, adds the Adzuna ID and key, and asks Adzuna for listings.
- It keeps only internship-style listings, remembers the answer for 10 minutes so repeat searches do not use up API calls, and sends the result back.

**3. Adzuna.** This is the outside service that holds the job listings, the external API this project is built on.

## What happens when you press Search

1. The page sends your words to the server.
2. The server adds the secret keys and asks Adzuna.
3. Adzuna answers with jobs.
4. The server filters them and sends them back.
5. The page shows the result cards.
6. If anything fails (the server is down, the keys are rejected, nothing is found, or the answer is invalid), the page shows a clear message and does not crash.

## Features

- **Search** by role or skill, and by city
- **Filter** by field, or show only listings that state a salary
- **Sort** by newest or highest salary
- **Save** internships in the browser, so they are still there after a refresh
- **Clear error messages** for every kind of failure
- **Caching** of results on the server for 10 minutes
- **Secure keys:** the Adzuna keys stay on the server and are never sent to the browser
- **Load-balancer proof:** every response carries an `X-App-Server` header that names the server that answered

## Why the keys stay on the server

My first version called Adzuna straight from the browser, which meant anyone could open the page source and copy the key. Now the keys live in a `.env` file on the server only. Git ignores that file, so it never reaches GitHub, and the Docker image leaves it out too. `.env.example` shows which settings are needed, with fake values. The Adzuna ID and key are given to the graders in the Canvas submission comment.

---

## Where it runs

The app runs on two web servers behind a load balancer.

| Server | Hostname | Public address | Internal address | Role |
|---|---|---|---|---|
| Web01 | 7273-web-01 | 35.179.138.149 | 10.30.14.74 | App under pm2, behind Nginx on port 80 |
| Web02 | 7273-web-02 | 18.130.181.134 | 10.30.2.53 | App under pm2 on port 3000 |
| Lb01 | 7273-lb-01 | 35.179.146.25 | | HAProxy, round robin, port 80 |

- **Web01 and Web02** are two identical copies of the app. Each has Node.js, the project, its own `.env`, and **pm2**, a tool that keeps the app running and restarts it after a crash or reboot.
- **Web01 has one extra piece, Nginx.** Port 3000 is blocked from outside, and Web01 already serves an earlier project on port 80. So a separate Nginx site named `internpath.local` listens on port 80 and forwards requests to the app, and the earlier project is untouched.
- **Lb01 is the load balancer** (HAProxy). Visitors only use its address. It passes each request to the next server in turn, Web01, then Web02, then Web01 again (round robin), and it skips a server that stops answering its health check.

---

## Run it locally

You need Node.js 18 or higher.

1. Clone the project: `git clone https://github.com/Hodali-1/internship-finder.git`
2. Move into it: `cd internship-finder`
3. Install the dependencies: `npm install`
4. Create a file named `.env` in the main folder. Copy `.env.example` and fill in your own values for `ADZUNA_APP_ID`, `ADZUNA_APP_KEY`, `ADZUNA_COUNTRY` (for example `za`), and `PORT` (for example `3000`).
5. Start the server: `npm start`
6. Open http://localhost:3000

### With Docker (optional)

1. Build the image: `docker build -t internpath .`
2. Run it: `docker run -d --name internpath -p 3000:3000 --env-file .env internpath`

With Docker, write the `.env` values without quotes. The keys are passed in when the container starts and are never stored in the image.

---

## Deploy it

### Web01 and Web02 (same steps on both)

1. Connect to the server over SSH.
2. Install Node.js 20 and Git.
3. Clone the repository and run `npm install --omit=dev`.
4. Create the `.env` file by hand with the Adzuna settings. It is not in the repository.
5. Install pm2: `sudo npm install -g pm2`
6. Start the app: `pm2 start server.js --name internpath`
7. Save the process list: `pm2 save`
8. Run `pm2 startup`, then run the command it prints, then `pm2 save` again. The app now restarts after a reboot.
9. Check it: `curl http://localhost:3000/api/server` returns the server's hostname.

### Web01 only: Nginx

Create a separate Nginx site named `internpath.local` that listens on port 80 and forwards every request to the app on port 3000, passing along the original host and client address. Enable it, check it with `sudo nginx -t`, and reload Nginx. The existing site is not changed. Web02 is reached directly on port 3000, so it needs no Nginx.

### Lb01: HAProxy

1. Install HAProxy and back up the existing configuration.
2. Create one frontend on port 80 that sends all traffic to one backend.
3. In the backend, use **round robin** and add both servers: Web01 on its internal address at port 80, and Web02 on its internal address at port 3000.
4. Turn on health checks. HAProxy asks each server for `/api/server`, and a server that does not answer stops receiving traffic.
5. Set the `Host` header to `internpath.local` on every request, so Nginx on Web01 picks the right site.
6. Check the file: `sudo haproxy -c -f /etc/haproxy/haproxy.cfg`
7. Enable it at boot and restart it: `sudo systemctl enable haproxy` and `sudo systemctl restart haproxy`.

---

## Proof that the load balancer works

Every response carries an `X-App-Server` header with the hostname of the server that answered. Requesting the load balancer six times in a row gave this result:

| Request | Server that answered |
|---|---|
| 1 | 7273-web-02 |
| 2 | 7273-web-01 |
| 3 | 7273-web-02 |
| 4 | 7273-web-01 |
| 5 | 7273-web-02 |
| 6 | 7273-web-01 |

The requests alternate, so traffic is shared between the two servers. To repeat the test:

- **Terminal:** run `curl -I http://35.179.146.25` several times and read the `x-app-server` line.
- **Browser:** open http://35.179.146.25, run a few searches, and watch the `x-app-server` header in the Network tab of the developer tools (F12).

**Practice run.** Before using the assigned servers, I rehearsed the same steps in three Docker containers on my own computer: two web servers and one load balancer.

---

## How this project meets the assignment

| Requirement | Where it is covered |
|---|---|
| Uses an external API | Adzuna Jobs API, credited below |
| Interacts with the data | Search, filter, sort, and save |
| Handles API keys safely | Keys only in `.env`, never in Git or the browser |
| Handles errors | Clear messages for server down, rejected keys, empty results, and invalid responses |
| Runs on two web servers | Web01 and Web02 |
| Uses a load balancer | HAProxy on Lb01, round robin |
| Bonus: caching | Results cached on the server for 10 minutes |
| Bonus: containers | `Dockerfile` and `.dockerignore` |

---

## API and credits

- **Adzuna Jobs API:** https://developer.adzuna.com/. Listings are provided by [Jobs by Adzuna](https://www.adzuna.com).
- Tools and libraries: [Express](https://expressjs.com/), [dotenv](https://github.com/motdotla/dotenv), [pm2](https://pm2.keymetrics.io/), [Nginx](https://nginx.org/), [HAProxy](https://www.haproxy.org/), [Docker](https://www.docker.com/)
- Fonts: Bricolage Grotesque and Source Sans 3, from Google Fonts

## Credentials

The app has no login, so there are no user credentials to provide. The Adzuna app ID and key are in the Canvas submission comment.

## Challenges and how I solved them

- **Keeping the keys secret.** Calling Adzuna from the browser exposes the keys. I moved the call into a Node/Express server that reads them from `.env`.
- **Adzuna does not cover Rwanda.** I used a supported country (`za`, South Africa) so the app returns real listings.
- **Ordinary jobs in the results.** Adzuna matches the word "internship" anywhere in a listing. The server now keeps only titles that contain words like intern, trainee, graduate, or apprentice.
- **Port 3000 blocked on Web01.** I added a separate Nginx site and set the `Host` header in HAProxy, so the earlier project on that server kept working.
- **Handling failures.** The page shows a clear message instead of crashing, whatever goes wrong.
- **The `.env` file is not in Git.** It has to be created again on every machine and server, and without quotes when used with Docker.
- **Keeping everything running.** pm2 restarts the app after a reboot, and HAProxy is enabled at boot.

## Project structure

- `server.js`: Express server and Adzuna proxy
- `package.json`: dependencies and start command
- `.env.example`: settings template with no real keys
- `Dockerfile` and `.dockerignore`: optional Docker support
- `public/index.html`, `public/style.css`, `public/app.js`: the front end

## Author

Gatete Irene ([Hodali-1](https://github.com/Hodali-1))

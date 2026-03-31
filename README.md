# AirWatch 🌿
### Global Air Quality & Health Risk Monitor
> Version 1.0 · Single-page web application · RapidAPI powered

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Features](#2-features)
3. [Tech Stack](#3-tech-stack)
4. [Project Structure](#4-project-structure)
5. [Running Locally](#5-running-locally)
6. [Deploying to Web Servers](#6-deploying-to-web-servers)
7. [Infrastructure & Load Balancer Setup](#7-infrastructure--load-balancer-setup)
8. [API Reference](#8-api-reference)
9. [Challenges & Solutions](#9-challenges--solutions)
10. [Credits & Acknowledgements](#10-credits--acknowledgements)

---

## 1. Project Overview

AirWatch is a lightweight, single-page web application that lets users look up real-time air quality data for any city in the world. It displays the US EPA Air Quality Index (AQI), individual pollutant concentrations, health risk breakdowns by demographic group, and actionable protective tips — all in a clean, readable interface.

The application was built as part of a full-stack web development assignment, with a focus on external API integration, responsive design, and multi-server deployment behind a load balancer.

**Live URL:** https://airwatch.nezza.tech    **DEMO VIDEO LINK** https://youtu.be/Ybe_yw4lqpU

---

## 2. Features

- Real-time AQI lookup for any city worldwide
- AQI scale visualisation with a colour-coded marker (Good → Hazardous)
- Individual pollutant cards: CO, NO₂, O₃, SO₂, PM2.5, PM10
- Health risk panel broken down by group: children, elderly, asthma/COPD, athletes
- Dynamic protective tips that escalate with AQI severity
- Quick-search chips for 10 African and global cities
- Fully responsive — works on mobile and desktop
- No framework dependencies — pure HTML, CSS, and vanilla JavaScript

---

## 3. Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript (ES5/ES6) |
| Fonts | Playfair Display, Sora (Google Fonts) |
| API | Air Quality by API-Ninjas via RapidAPI |
| Web Server | Nginx (Web01, Web02) |
| Load Balancer | HAProxy (Lb01) |
| SSL/TLS | Let's Encrypt via Certbot |
| Hosting | Ubuntu 22.04 on AWS EC2 |

---

## 4. Project Structure

```
airwatch/
├── index.html          # Main application (push to servers)
├── config.example.js   # API key template (push to GitHub)
├── config.js           # Real API key (servers only, never commit)
├── .gitignore          # Keeps config.js out of git
└── README.md           # This file
```

> **Important:** `config.js` is listed in `.gitignore` and should never be committed to GitHub. Only `config.example.js` goes to the repo.

---

## 5. Running Locally

AirWatch is a single HTML file with no build step or package manager required.

### Option A — Open directly in a browser

1. Clone the repository
2. Copy the config template and add your key:
```bash
cp config.example.js config.js
nano config.js   # paste your real RapidAPI key
```
3. Open `index.html` in any modern browser

> **Note:** Some browsers block `fetch()` calls from `file://` URLs. If the API does not respond, use Option B.

### Option B — Serve with a local HTTP server

**With Python:**
```bash
cd /path/to/airwatch
python3 -m http.server 8080
```
Then open `http://localhost:8080`

**With Node.js:**
```bash
npx serve .
```

### Getting an API Key

1. Sign up at [https://rapidapi.com](https://rapidapi.com)
2. Search for **Air Quality by API-Ninjas** and subscribe (free tier available)
3. Copy your `X-RapidAPI-Key` from the dashboard
4. Paste it into `config.js`:

```javascript
const CONFIG = {
    RAPIDAPI_KEY:  "your-real-key-here",
    RAPIDAPI_HOST: "air-quality-by-api-ninjas.p.rapidapi.com",
    RAPIDAPI_URL:  "https://air-quality-by-api-ninjas.p.rapidapi.com/v1/airquality"
};
```

---

## 6. Deploying to Web Servers

The application is deployed identically on both **Web01** and **Web02**. Run these steps on each server.

### Prerequisites
- Ubuntu 22.04
- Nginx installed: `sudo apt install nginx`
- SSH access to the server

### Step 1 — Copy files to the server
```bash
scp index.html config.example.js ubuntu@<SERVER_IP>:/home/ubuntu/
```

### Step 2 — Move files to the web root
```bash
sudo cp /home/ubuntu/index.html /var/www/html/index.html
sudo cp /home/ubuntu/config.example.js /var/www/html/config.js
```

### Step 3 — Add your real API key on the server
```bash
sudo nano /var/www/html/config.js
# Replace "your-rapidapi-key-here" with your actual key
```

### Step 4 — Fix file permissions
```bash
sudo chown www-data:www-data /var/www/html/index.html /var/www/html/config.js
sudo chmod 644 /var/www/html/index.html /var/www/html/config.js
```

### Step 5 — Configure Nginx
```bash
sudo nano /etc/nginx/sites-available/default
```

Replace contents with:
```nginx
server {
    listen 80;
    server_name airwatch.nezza.tech;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    error_page 404 /404.html;
    location = /404.html {
        internal;
    }
}
```

### Step 6 — Test and reload Nginx
```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## 7. Infrastructure & Load Balancer Setup

Traffic is distributed across Web01 and Web02 by **HAProxy** running on a dedicated load balancer (Lb01). SSL terminates at Lb01; the web servers communicate over plain HTTP internally.

### Architecture

```
Internet  →  Lb01 (HAProxy, ports 80/443)  →  Web01 (Nginx, port 80)
                                            →  Web02 (Nginx, port 80)
```

### DNS Setup

The A record for `airwatch.nezza.tech` must point **only to Lb01's public IP** — not to the web servers directly.

```
airwatch.nezza.tech  →  <Lb01_public_IP>
```

Verify with:
```bash
dig airwatch.nezza.tech +short
```

### SSL Certificate (on Lb01)

```bash
# Stop HAProxy so port 80 is free for the ACME challenge
sudo systemctl stop haproxy

# Get the certificate
sudo certbot certonly --standalone -d airwatch.nezza.tech

# Bundle into HAProxy format (cert + key in one file)
sudo mkdir -p /etc/haproxy/certs
sudo cat /etc/letsencrypt/live/airwatch.nezza.tech/fullchain.pem \
        /etc/letsencrypt/live/airwatch.nezza.tech/privkey.pem \
        | sudo tee /etc/haproxy/certs/airwatch.nezza.tech.pem

# Start HAProxy back up
sudo systemctl start haproxy
```

### HAProxy Config (`/etc/haproxy/haproxy.cfg`)

```haproxy
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
    stats timeout 30s
    user haproxy
    group haproxy
    daemon
    tune.ssl.default-dh-param 2048

defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    timeout connect 5000
    timeout client  50000
    timeout server  50000

frontend www-http
    bind *:80
    mode http
    timeout client 50000
    redirect scheme https code 301

frontend www-https
    bind *:443 ssl crt /etc/haproxy/certs/airwatch.nezza.tech.pem
    mode http
    timeout client 50000
    default_backend web-backend

backend web-backend
    mode http
    balance roundrobin
    timeout connect 5000
    timeout server  50000
    option httpchk HEAD / HTTP/1.1\r\nHost:\ localhost
    server web-01 54.236.233.81:80 check
    server web-02 3.86.193.135:80 check
```

### Start HAProxy
```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl start haproxy
```

### Firewall (Web01 and Web02)

Lock down the web servers so only Lb01 can reach them:
```bash
sudo ufw allow from <Lb01_IP> to any port 80
sudo ufw deny 80
sudo ufw reload
```

---

## 8. API Reference

### Air Quality by API-Ninjas (via RapidAPI)

**Documentation:** [https://rapidapi.com/apininjas/api/air-quality-by-api-ninjas](https://rapidapi.com/apininjas/api/air-quality-by-api-ninjas)

| Field | Value |
|---|---|
| Endpoint | `https://air-quality-by-api-ninjas.p.rapidapi.com/v1/airquality` |
| Method | `GET` |
| Parameter | `?city=Kigali` |
| Auth Header | `X-RapidAPI-Key: <your_key>` |
| Free Tier | 500 requests/month |

**Example request:**
```javascript
fetch("https://air-quality-by-api-ninjas.p.rapidapi.com/v1/airquality?city=Kigali", {
    method: "GET",
    headers: {
        "X-RapidAPI-Key": CONFIG.RAPIDAPI_KEY,
        "X-RapidAPI-Host": CONFIG.RAPIDAPI_HOST
    }
})
```

**Example response:**
```json
{
  "overall_aqi": 42,
  "CO":    { "concentration": 180.5, "aqi": 2  },
  "NO2":   { "concentration": 12.3,  "aqi": 11 },
  "O3":    { "concentration": 54.1,  "aqi": 42 },
  "SO2":   { "concentration": 3.2,   "aqi": 4  },
  "PM2.5": { "concentration": 8.6,   "aqi": 36 },
  "PM10":  { "concentration": 14.2,  "aqi": 13 }
}
```

### AQI Scale (US EPA Standard)

| AQI Range | Category | Colour |
|---|---|---|
| 0 – 50 | Good | Green |
| 51 – 100 | Moderate | Yellow |
| 101 – 150 | Unhealthy for Sensitive Groups | Orange |
| 151 – 200 | Unhealthy | Red |
| 201 – 300 | Very Unhealthy | Purple |
| 301 – 500 | Hazardous | Maroon |

---

## 9. Challenges & Solutions

### Challenge 1 — Nginx returning 403 Forbidden
**Problem:** Nginx was returning 403 errors because `index.html` was owned by the `ubuntu` user instead of `www-data`, and the `try_files` directive had incorrect syntax (`try_files / =404` instead of `try_files $uri $uri/ =404`).

**Solution:** Fixed ownership with `sudo chown www-data:www-data` and corrected the Nginx config.

---

### Challenge 2 — DNS pointing to web servers instead of load balancer
**Problem:** The A records for `airwatch.nezza.tech` pointed to both Web01 and Web02 directly, bypassing HAProxy entirely and breaking SSL termination.

**Solution:** Updated DNS to a single A record pointing only to Lb01's public IP.

---

### Challenge 3 — Certbot failing with a redirect loop
**Problem:** Running certbot while HAProxy was active caused a redirect loop. HAProxy was forwarding the ACME challenge request to HTTPS before certbot could complete the HTTP-01 challenge.

**Solution:** Stopped HAProxy before running certbot in standalone mode, then rebundled the certificate and restarted HAProxy.

---

### Challenge 4 — HAProxy PEM file format
**Problem:** HAProxy requires the certificate and private key concatenated into a single `.pem` file, unlike Nginx which takes them separately.

**Solution:** Used `cat` to merge `fullchain.pem` and `privkey.pem` into one file at `/etc/haproxy/certs/airwatch.nezza.tech.pem`.

---

### Challenge 5 — API key exposed in source code
**Problem:** The RapidAPI key was hardcoded directly in `index.html`, meaning it would be visible to anyone who viewed the source or browsed the GitHub repo.

**Solution:** Moved the key into a separate `config.js` file that is excluded from git via `.gitignore`. A `config.example.js` template is committed instead so other developers know what keys are needed.

---

### Challenge 6 — City name spelling sensitivity
**Problem:** Some city names (e.g. `DarSalam`) returned empty results because the API is sensitive to exact spelling.

**Solution:** Fixed the quick-search city names to use correct spellings (e.g. `Dar es Salaam`) and added user-facing error messages prompting users to check spelling.

---

## 10. Credits & Acknowledgements

### API
- **Air Quality by API-Ninjas** — [https://api-ninjas.com](https://api-ninjas.com)
- **RapidAPI platform** — [https://rapidapi.com](https://rapidapi.com)

### Fonts
- **Playfair Display** — Google Fonts — [https://fonts.google.com/specimen/Playfair+Display](https://fonts.google.com/specimen/Playfair+Display)
- **Sora** — Google Fonts — [https://fonts.google.com/specimen/Sora](https://fonts.google.com/specimen/Sora)

### Infrastructure
- **Let's Encrypt** — free SSL certificates — [https://letsencrypt.org](https://letsencrypt.org)
- **Certbot** — EFF's ACME client — [https://certbot.eff.org](https://certbot.eff.org)
- **HAProxy** — open-source load balancer — [https://www.haproxy.org](https://www.haproxy.org)
- **Nginx** — open-source web server — [https://nginx.org](https://nginx.org)

### Standards & References
- **US EPA Air Quality Index** — [https://www.airnow.gov/aqi/aqi-basics](https://www.airnow.gov/aqi/aqi-basics)
- **WHO Air Quality Guidelines** — [https://www.who.int/news-room/fact-sheets/detail/ambient-(outdoor)-air-quality-and-health](https://www.who.int/news-room/fact-sheets/detail/ambient-(outdoor)-air-quality-and-health)

### Development Notes
- No external JavaScript libraries were used — all UI logic is vanilla JS
- AQI colour palette and health breakpoints based on official EPA guidance
- WHO pollutant limits referenced in source code as a planned future enhancement

---

*AirWatch · Built for cleaner air awareness*
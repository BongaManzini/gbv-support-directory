# South Africa GBV Support Directory

**Discipline:** Software Engineering

A static web directory of emergency hotlines, safe shelters, and Thuthuzela Care Centres across South Africa's nine provinces for Gender-Based Violence (GBV) survivors. It is built so people on shared or monitored phones and computers can look up crisis resources without leaving browsing history, cached session data, or tracking behind.

Live demo: https://bongamanzini.github.io/gbv-support-directory/

## Features

- **Quick Exit (`ESC` or button):** Clears `localStorage` and `sessionStorage` and redirects to Google Weather via `window.location.replace()`, removing the page from the browser's back-button stack.
- **Disguised Tab Mode:** Toggles the browser tab title and favicon to "South Africa Weather & News" for discreet browsing.
- **No tracking:** No analytics cookies, third-party telemetry, or server-side IP logging.
- **Emergency hotlines:** Quick reference for the National GBV Command Centre (`0800 428 428` / USSD `*120*7867#`), SAPS Emergency (`10111`), TEARS Foundation (zero-airtime USSD `*134*7355#`), and Childline South Africa (`116`).
- **Shelter and TCC locator:** Filterable list of provincial shelters and Thuthuzela Care Centres across Johannesburg, Soweto, Cape Town, Durban, East London, Polokwane, and surrounding areas.
- **Safety planning checklist:** Practical steps for securing documents and planning emergency transport before leaving an unsafe environment.

## Stack

- HTML5 and Vanilla JavaScript (ESNext)
- Tailwind CSS
- Lucide Icons
- GitHub Pages

## Running locally

This is a single-page static site with no build step or package dependencies.

1. Clone the repository:
   ```bash
   git clone https://github.com/BongaManzini/gbv-support-directory.git
   cd gbv-support-directory
   ```
2. Open `index.html` directly in a browser, or serve the folder locally:
   ```bash
   python3 -m http.server 8000
   ```

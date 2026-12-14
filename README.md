# My Cycle Calendar 🌸

A lightweight, privacy-focused menstrual cycle tracker that helps users record period dates, monitor cycle history, and understand their menstrual patterns through a simple, responsive interface.

## Live Demo

**[My Cycle Calendar](https://my-cycle-calendar.vercel.app/)**

## Features

- **Period Tracking:** Record period start and end dates.
- **Cycle History:** View previously recorded period details.
- **Cycle Calculations:** Automatically calculate average and latest cycle lengths.
- **Record Management:** Add, edit, and delete period records.
- **Excel Backup:** Export records to Excel and import them whenever needed.
- **Date Validation:** Validate entered dates and prevent duplicate records.
- **Responsive Design:** Access the application across desktop and mobile devices.
- **Privacy-Focused Storage:** Store period records locally in the browser.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application logic and interactions |
| Browser Local Storage | Storing period records |
| Vercel | Application deployment and hosting |

## Progressive Web App (PWA)

The application is developed as a Progressive Web App (PWA), providing an app-like experience through:

- Installability on supported devices.
- Offline access using a service worker.
- Application configuration through a web app manifest.
- Standalone display experience.

Installation is optional. Users can access the application directly through their browser or add it to their home screen.

## Project Structure

```text
my-cycle-calendar/
│
├── index.html
├── manifest.webmanifest
├── sw.js
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
│
└── README.md
```

## Getting Started

1. Visit [My Cycle Calendar](https://my-cycle-calendar.vercel.app/).
2. Start tracking your periods directly in the browser.
3. Optionally, select **Add to Home Screen** on your mobile device to access it like an app.

## Data Privacy

- Period records are stored in the browser using Local Storage.
- No user account or backend database is required.
- Each browser profile maintains its own records.
- Data is not automatically synchronized across devices.
- Users can export their records as an Excel backup.

**Note:** Anyone using the same browser profile on the same device may be able to access its locally stored records.

## Disclaimer

This application is intended for personal menstrual cycle tracking and awareness. Cycle length calculations are estimates based on previously recorded data. They are not medical diagnoses, guaranteed predictions, or a method of contraception.

---

*A simple, private, and convenient way to track menstrual cycles and maintain personal period history.*
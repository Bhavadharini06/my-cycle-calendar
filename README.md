
# My Cycle Calendar 🌸

A simple, responsive menstrual cycle tracker that helps users record period dates and understand their cycle patterns.

## Features

- **Period Tracking:** Add period start and end dates.
- **Cycle Calculation:** Automatically calculate the latest and average cycle length based on saved records.
- **Record Management:** Edit and delete existing period records.
- **Monthly Records:** View previously recorded period dates.
- **JSON Backup:** Export records as a JSON file and import them later.
- **Progressive Web App (PWA):** Install the application on supported devices.
- **Offline Support:** Access the app offline using the service worker.
- **Responsive Design:** Designed for both mobile and desktop screens.
- **Local Data Storage:** Records are stored in the browser's Local Storage.

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Browser Local Storage
- PWA (Web App Manifest and Service Worker)
- Vercel (Deployment)

## Project Structure

```text
my-cycle-calendar/
│
├── index.html
├── manifest.webmanifest
├── sw.js
├── README.md
│
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

## How to Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Bhavadharini06/my-cycle-calendar.git
   ```

2. Open the project folder:

   ```bash
   cd my-cycle-calendar
   ```

3. Run the application using a local development server, such as the VS Code Live Server extension.

4. Open the local URL in your browser.

> A local server is recommended because service workers require a secure context, such as HTTPS or localhost.

## Data Privacy

- Period records are stored locally in the browser using Local Storage.
- The application does not require a user account or backend database.
- Records are not automatically synchronized between devices or browsers.
- Clearing browser site data may permanently remove saved records.
- Use the JSON backup option to keep a separate copy of your records.

## Deployment

The application can be deployed as a static website using Vercel.

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Deploy it as a static project.
4. Open the generated HTTPS URL to use or install the application.

## Future Enhancements

- Predicted next-period dates.
- Symptom and mood tracking.
- Calendar-based cycle visualization.
- PDF and Excel report exports.
- Optional data backup and synchronization.

**My Cycle Calendar** — A simple way to keep track of your cycle.

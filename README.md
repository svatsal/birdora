# Birdora 
### Bird Discovery & eBird Hotspot Explorer

Birdora is a browser-based bird discovery and eBird hotspot research application designed to help birders explore species diversity, historical observations, and seasonal patterns at birding locations.

It uses the eBird API to retrieve bird observation data and transform it into useful species summaries and observation reports.

---

🌐 [View Birdora Live](https://birdora.netlify.app/)

Try Birdora directly in your browser. Explore eBird hotspots, discover species, investigate historical observations and analyse seasonal patterns.

No installation required!
---
## 🚀 Download Birdora V1.0.0

Ready to explore bird species and eBird hotspots?

**[⬇️ Download Birdora V1.0.0](https://github.com/svatsal/birdora/releases/download/v1.0.0/index.html)**

Birdora is a standalone browser-based application. No installation or backend setup is required.

### Getting Started

1. Download `index.html` using the link above.
2. Open the downloaded file in a modern web browser.
3. Enter your eBird API key.
4. Enter a hotspot ID and start exploring bird observations.

For source code, documentation and previous releases, visit the [Birdora GitHub repository](https://github.com/svatsal/birdora).

---
## Features

- **Hotspot Exploration:** Retrieve bird species and observation information for an eBird hotspot.
- **Species Summary:** Generate a consolidated species checklist for the selected hotspot.
- **Historical Observations:** Retrieve observations across selected months and years.
- **Seasonal Analysis:** Explore species occurrence patterns across different months and years.
- **Observation Details:** Review observation dates, counts, and related information.
- **Recent Hotspot Activity:** View the latest activity reported for a hotspot.
- **CSV and JSON Export:** Download species summaries and observation details for further analysis.
- **Cancellable Retrieval:** Stop an ongoing data retrieval operation.
- **API Key Management:** Optionally remember the eBird API key in browser Local Storage.

## Technology Stack

- HTML5
- CSS3
- JavaScript
- eBird API

Birdora currently uses a standalone HTML architecture. It does not require a backend server or a frontend build process.

## Getting Started

### Prerequisites

- A modern web browser.
- An eBird API key.

### Running Birdora

1. Clone the repository:

   ```bash
   git clone https://github.com/svatsal/birdora.git
   ```

2. Open the project directory:

   ```bash
   cd birdora
   ```

3. Open `index.html` in your browser.

4. Enter your eBird API key and the required hotspot details.

5. Start exploring bird observations and species information.

## eBird API

Birdora uses the eBird API to retrieve hotspot and observation information.

API documentation:

https://documenter.getpostman.com/view/664302/S1ENwy59

An eBird API key is required.

**API key security:** If the remember option is enabled, the API key is stored in the browser's Local Storage. Local Storage is not encrypted. Avoid using this option on shared or public computers. Never commit API keys or credentials to GitHub.

## Project Structure

```text
Birdora/
│
├── index.html
│
├── assets/
│   ├── images/
│   │   └── birdora-logo.png
│   │
│   └── icons/
│       └── favicon.png
│
├── docs/
│
├── releases/
│
├── README.md
│
└── .gitignore
```

## Documentation

Project documentation is maintained in the `docs/` directory.

Planned documentation:

- Architecture and application design
- eBird API integration
- User guide
- Data retrieval and export behaviour

## Releases

Stable application versions and release notes are maintained in the `releases/` directory.

The `main` branch represents the stable version of Birdora.

## Data and Limitations

- Birdora retrieves data from the eBird API.
- The completeness and availability of results depend on the API response.
- Observation records represent submitted eBird observations, not a complete census of birds present at a location.
- Reported observation counts may be unavailable for some records.
- Seasonal patterns should be interpreted in the context of the available observations and selected date range.

## Project Goals

Birdora aims to make birding research more accessible by bringing hotspot exploration, species discovery, historical observations, and seasonal analysis together in one simple application.

## Author

**Siddhartha Vatsal**

## License

License to be determined.
# Birdora Changelog

All notable changes to Birdora are documented in this file.

The project follows a versioning approach that distinguishes production releases from development iterations.

## [V1.0.0] – 2026-12-18

### Initial Production Release

Birdora V1 is the first production release of the Birdora bird discovery and eBird hotspot research application.

### Features

- Standalone browser-based application.
- Integration with the eBird API.
- Hotspot information retrieval.
- All-time hotspot species list.
- Historical observation retrieval.
- Recent hotspot activity for the last 30 days.
- Species taxonomy integration.
- Seasonal frequency analysis.
- Observation statistics, including:
  - Total observations with numeric counts.
  - Unknown-count observations.
  - Days seen.
  - First and last seen dates.
  - Months seen.
- CSV export for species summaries.
- CSV and JSON export for observation details.
- Cancellation of historical data retrieval.
- User-friendly API error handling.
- Optional API key persistence through browser Local Storage.
- Embedded application favicon.

### Documentation

- Project overview and setup instructions.
- Application architecture documentation.
- eBird API integration documentation.
- Contribution guidelines.
- MIT License.

### Architecture

- Client-side application.
- No backend service required.
- Direct communication with the eBird API.
- Browser-based data processing.
- Read-only access to eBird observations.

### Known Limitations

- Historical data retrieval can require multiple API requests.
- Retrieval time depends on API availability and response times.
- Data completeness is subject to eBird API response limitations.
- Observation statistics should not be interpreted as population estimates.

---

## Versioning

- **Major version:** Significant architectural changes or major functionality.
- **Minor version:** New features and enhancements.
- **Patch version:** Bug fixes and small improvements.

Future releases will follow semantic versioning conventions.
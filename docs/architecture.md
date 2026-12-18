# Birdora – Application Architecture

## 1. Overview

Birdora is a standalone, browser-based bird discovery and eBird hotspot research application.

It retrieves bird observation data from the eBird API and presents the information through species summaries, historical observation reports, and seasonal analysis.

The application currently follows a client-side architecture without a dedicated backend service.

## 2. Architecture Principles

Birdora follows these principles:

- **Simplicity:** Maintain a lightweight application without unnecessary infrastructure.
- **Read-only data access:** Birdora retrieves information from eBird. Users continue to submit and manage their observations directly through eBird.
- **API-driven:** Use eBird as the primary source of bird observation data.
- **Client-side processing:** Process and analyse retrieved information within the browser.
- **Data transparency:** Distinguish reported observations from actual population estimates.
- **Portability:** Keep the application easy to run locally or host as a static website.

## 3. High-Level Architecture

```text
+------------------------------------------+
|                  USER                    |
|                                          |
|  Select Hotspot | Date Range | API Key   |
+----------------------+-------------------+
                       |
                       v
+------------------------------------------+
|              BIRDORA FRONTEND            |
|                                          |
|  +------------------------------------+  |
|  |       User Interface               |  |
|  |                                    |  |
|  | Hotspot Details                    |  |
|  | Species Summary                    |  |
|  | Historical Observations             |  |
|  | Seasonal Analysis                  |  |
|  | Recent Activity                    |  |
|  +------------------------------------+  |
|                                          |
|  +------------------------------------+  |
|  |       Application Logic            |  |
|  |                                    |  |
|  | API Requests                       |  |
|  | Data Processing                    |  |
|  | Species Aggregation                |  |
|  | Statistics Calculation             |  |
|  | CSV / JSON Export                  |  |
|  +------------------------------------+  |
+----------------------+-------------------+
                       |
                       | HTTPS
                       v
+------------------------------------------+
|                eBIRD API                 |
|                                          |
|  Hotspot Information                    |
|  Species Lists                          |
|  Historical Observations                |
|  Recent Observations                    |
|  Taxonomy                               |
+------------------------------------------+
```

## 4. Application Components

### 4.1 User Interface

The user interface provides the interaction layer for birders.

Responsibilities include:

- Accepting hotspot identifiers.
- Accepting the eBird API key.
- Selecting observation periods.
- Displaying hotspot information.
- Presenting species summaries and observation details.
- Providing export and cancellation controls.

### 4.2 API Integration

The application communicates directly with the eBird API over HTTPS.

The API key is supplied through the `X-eBirdApiToken` request header.

The application supports retrieval of:

- Hotspot metadata.
- All-time hotspot species.
- Historical hotspot observations.
- Recent hotspot observations.
- eBird taxonomy.

### 4.3 Data Processing

Retrieved observations are processed within the browser.

Processing responsibilities include:

- Species aggregation.
- Observation date calculations.
- Reported count aggregation.
- First and last observation dates.
- Monthly occurrence analysis.
- Seasonal frequency calculations.
- Export preparation.

### 4.4 Data Export

Birdora supports exporting research results in CSV and JSON formats.

Exports include species summaries and observation details.

## 5. External Integration

**Primary external service:** eBird API

**API authentication:** eBird API token supplied through the request header.

**Transport:** HTTPS

Birdora does not maintain its own observation database in the current architecture.

## 6. Security Considerations

- API keys are entered by the user.
- Optional API key persistence uses browser Local Storage.
- Local Storage is not encrypted.
- API keys must never be committed to source control.
- HTTPS should be used when hosting Birdora publicly.

## 7. Deployment Architecture

The current application is a standalone HTML file.

It can be executed locally by opening `index.html` in a supported browser.

It can also be hosted using static web hosting without requiring an application server.

## 8. Current Architecture Limitations

- No dedicated backend service.
- No central application database.
- No server-side caching.
- Data availability depends on eBird API responses.
- Large historical retrievals can take time.
- API rate limits and availability are controlled by eBird.

## 9. Future Architecture Considerations

Potential future enhancements include:

- Improved caching and retrieval efficiency.
- Dedicated backend services if required.
- Advanced species distribution and seasonal analytics.
- Interactive hotspot maps.
- Enhanced research and comparison capabilities.

These are future possibilities and are not part of the current implementation.

## 10. Architecture Status

**Current baseline:** Birdora V13

**Architecture:** Standalone browser-based application

**Data source:** eBird API

**Application mode:** Read-only observation research
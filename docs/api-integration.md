# Birdora – API Integration

## 1. Overview

Birdora uses the eBird API to retrieve hotspot information, species checklists, historical observations, and recent bird activity.

The application is read-only. Users can explore and analyse eBird data through Birdora, while all observation entry and editing remain within eBird.

## 2. API Authentication

Birdora uses an eBird API key supplied by the user.

The key is sent through the following HTTP request header:

`X-eBirdApiToken`

### API Key Handling

- Users enter their API key through the Birdora interface.
- Saving the key in browser Local Storage is optional.
- The application does not require a backend to manage API credentials.
- Users can remove a previously saved key.
- Local Storage is not encrypted. Avoid saving API keys on shared or public computers.
- API keys must never be committed to GitHub.

## 3. eBird API Endpoints

Birdora uses the following endpoints.

### 3.1 Hotspot Species List

**Endpoint:**

`/product/spplist/{hotspotId}`

**Purpose:**

Retrieves the all-time species list associated with a hotspot.

**Used for:**
- Retrieving species recorded at a hotspot.
- Building the species reference list for analysis.

### 3.2 Hotspot Information

**Endpoint:**

`/ref/hotspot/info/{hotspotId}`

**Purpose:**

Retrieves hotspot metadata.

**Used for:**
- Displaying hotspot information.
- Providing context for the selected hotspot.

### 3.3 eBird Taxonomy

**Endpoint:**

`/ref/taxonomy/ebird?fmt=json&locale=en`

**Purpose:**

Retrieves eBird taxonomy information.

**Used for:**
- Resolving species information.
- Supporting consistent species names and taxonomy references.

### 3.4 Historical Observations

**Endpoint:**

`/data/obs/{hotspotId}/historic/{year}/{month}/{day}?detail=full&rank=mrec&sppLocale=en`

**Purpose:**

Retrieves historical observations for a selected hotspot and date.

**Used for:**
- Fetching historical observations across selected years.
- Analysing species activity.
- Calculating observation statistics.
- Supporting seasonal analysis.

Historical data retrieval can involve multiple API requests, depending on the selected date range.

### 3.5 Recent Observations

**Endpoint:**

`/data/obs/{hotspotId}/recent?back=30&sppLocale=en`

**Purpose:**

Retrieves recent observations from the selected hotspot.

**Used for:**
- Displaying the latest hotspot activity.
- Identifying the most recent observation date.
- Showing whether there has been activity within the last 30 days.

## 4. Data Processing

Birdora processes the retrieved observations within the browser.

The application derives statistics such as:

- Total observations with numeric counts.
- Unknown-count observations.
- Days seen.
- First and last seen dates.
- Months seen.
- Seasonal frequency across selected years.

### Seasonal Frequency Categories

| Category | Frequency |
|---|---:|
| Very High | ≥ 80% |
| High | ≥ 50% |
| Moderate | ≥ 25% |
| Occasional | > 0% and < 25% |

Seasonal frequency is calculated using the selected month and years.

## 5. Data Export

Birdora supports exporting research results in the following formats:

- Species Summary – CSV
- Observation Details – CSV
- Observation Details – JSON

Downloaded filenames include the hotspot identifier and selected month to make research files easier to organise.

## 6. Error Handling and Cancellation

Birdora provides user-facing error messages when API requests fail.

Historical data retrieval supports cancellation. When the user cancels an operation:

- The active request is aborted where possible.
- Further date requests are stopped.
- The interface restores the Fetch button.
- Incomplete results are not presented as finalized data.

## 7. API and Data Limitations

- API availability and response times depend on eBird.
- API rate limits and access restrictions are controlled by eBird.
- Historical retrieval can take time because it may require multiple requests.
- The API response should not be interpreted as a complete measure of bird populations.
- Observation counts and checklist coverage depend on the data returned by eBird.

## 8. References

- eBird API documentation: https://documenter.getpostman.com/view/664302/S1ENwy59

## 9. Document Status

- Application baseline: Birdora V13
- Integration: eBird API
- Authentication: User-provided API key
- Processing: Client-side
- Data access: Read-only
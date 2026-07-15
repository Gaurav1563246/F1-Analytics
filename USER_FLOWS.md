# Core User Journeys
### Overview
FastF1's user flows are designed to provide a seamless experience from obtaining F1 data to analyzing it for insights.
- **Accessing Data:** Users can retrieve historical and real-time data through the RESTful API endpoints provided by FastF1. They can choose specific parameters such as race, driver, session time, etc., to customize their search.

### Key Journeys:
#### 1. Retrieve Race Information

- **User Input:** Provide options for selecting a specific race or date range.
- **FastAPI Request:** Send the chosen parameters via `GET /data`
- **Database Query:** Fetch relevant data from PostgreSQL database based on the user's selection.
- **Response:** Return JSON object containing detailed information about the selected race and session details. Users can view this information in real-time or offline for analysis or predictions.

#### 2. Retrieve Session Data

- **User Input:** Provide options for selecting a specific session, driver, date range, etc.
- **FastAPI Request:** Send chosen parameters via `GET /telemetry/{sessionID}`
- **Database Query:** Fetch session-specific data from the database based on the user's selection. Users can view session details in real-time or offline for analysis or predictions.

#### 3. View Schedule

- **User Input:** No input required as the API returns current event information directly, updated in real-time.
- **FastAPI Request:** Send empty parameters via `GET /schedule`
- **Database Query:** Fetch data from the events table to return a list of upcoming races and sessions.
- **Response:** Return JSON object containing upcoming race dates, locations, times, etc., for users to track their favorite drivers' performances.
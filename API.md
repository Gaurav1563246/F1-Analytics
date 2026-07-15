# FastF1 Project API
## Overview
The FastF1 project's RESTful API is designed to simplify the process of accessing F1 data and telemetry. The main API endpoints are as follows:
- **/data:** Retrieves race information for a specific race, driver, session time range, etc.
- **/telemetry/{sessionID}** : Returns detailed telemetry data from a specific session ID or all sessions if no ID is provided
- **/schedule**: Provides real-time updates on upcoming races and sessions.
# Database Schema Design
The FastF1 project utilizes PostgreSQL as its database. The following tables are designed to store the necessary information:

### `events`
| Column Name   | Data Type  | Description                                                                                                      |
|----------------|------------|--------------------------------------------------------------------------------------------------------------------|
| id             | Integer    | Unique identifier for each event                                                                                      |
| name           | String     | Event title or name of the race                                                                    |
| date           | DateTime   | Date and time of the event                                                                                |
| venue          | String     | Venue where the event was held                                                                                    |
| location       | String     | Location details of the venue (city, country)                                                                                     |
| category       | String     | Race type or category (e.g., Formula One), etc.                                                                         |

### `telemetry`
| Column Name   | Data Type  | Description                                                                                                                                                       |
|----------------|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| sessionID      | Integer    | The ID of the session, which is specific to each event                                                                                             |
| driverID       | String     | Driver's unique identifier                                                                                                     |
| lapTime        | DateTime   | Time spent by the car on a given lap in this session
|
**Note:** This table includes detailed information about the session, including data points like `lapTime` and more.

### Additional Tables (optional):
- **events_sessions**: Maps each event to its respective sessions, useful for cross-referencing events with their associated sessions or vice versa

## Data Relationships
In addition to the primary tables (`events`, `telemetry`), there could be other secondary tables that link specific data points from various sources.
**Example:**
- **event_drivers**: Maps each event to its respective drivers, useful for tracking driver participation across multiple events. This table would have a many-to-many relationship with the `drivers` and `events` tables.
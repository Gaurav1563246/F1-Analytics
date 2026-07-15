# FastF1 Project Architecture
## Tech Stack
FastF1 leverages the following technologies:
- Python: For scripting and data manipulation
- Pandas: For handling large datasets efficiently
- Matplotlib: For visualizing data trends in real-time
- Flask/Flask-Restful: For building RESTful APIs
- SQLAlchemy: For database interaction (currently PostgreSQL)

## Database Schema
The FastF1 project stores its data in a PostgreSQL database. The main table is called `events`, which includes information about the races and sessions. Additional tables may be created based on specific use cases.

### Events Table
| Column Name  | Data Type  | Description                                                                                                                                                           |
|--------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id           | Integer    | Unique identifier for each event                                                                                                                               |
| name         | String     | Event title or name of the race                                                                   |
| date         | DateTime   | Date and time of the event                                                                                  |
| venue        | String     | Venue where the event was held                                                                                                                                |
| location     | String     | Location details of the venue (city, country)                                                                                                 |
| category     | String     | Race type or category (e.g., Formula One)                                                                                                               |

## API Structure
FastF1's API follows RESTful principles and is structured as follows:
- GET /data: Retrieve all races with details of the event.
- GET /telemetry/{sessionID}: Get session data for a specific session ID, or retrieve all sessions if no ID provided.
- GET /schedule: View upcoming events in real-time.

## Component Design
FastF1's components are designed to be modular and easily extensible. The `app.py` file serves as the main entry point for FastF1's API server.
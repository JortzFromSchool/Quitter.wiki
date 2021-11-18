Welcome to the Quitter wiki!

[Live Link to Quitter](https://quittr.herokuapp.com/)

# Background & Overview
Quitter is an app designed to help you monitor and adjust the frequency of your habits. In the typical use case, a Quitter user would pick or define a habit that they would like to either reinforce or mitigate and begin logging instances in which they engage in the habit. Assuming they are trying to quit the habit, the app would then provide data such as trend lines and average frequency of engagement, a "hold out until" time goal that would lower their average frequency time if met, and log achievements such as highest streak of non-engagement and biggest improvement in frequency. Assuming they are trying to reinforce the habit, the app would provide data such as trend lines, average frequency engagement, a "do by" goal that would improve their average frequency time if met, and log achievements such as highest daily streak and biggest improvement in frequency. Users would also be able to join groups with other users reinforcing or mitigating the same habits and see their achievements and stats in addition to their own.

# Planned Features MVP

## Deliverable
### Users
* User Auth
* User Profile
* Graphed Frequency Data
* Average Interval Between Habit Instances
* Streaks
### Habits
* Pre-Existing Tags and Custom Tags (labelling habits)
### Logs
* Instance of habit use data point
### Groups
* Admin Edit Access
* View Group User's Stats

## Bonus
* Alerts
* Friends
* Feed Showing Friend's Streaks
* Points / Trophies (user-uploaded images) for Group Competition

# Technologies & Challenges
Quitter is built with the MERN stack (MongoDB, Express, React and Node).

**Backend: Node, Express, MongoDB**

Quitter's back-end HTTP API will be small as it is mostly limited to retrieving users and their habit data points (logs).

**Frontend: React, Plotly, and Moment. **

The data will be visualized in a web application using the [Plotly](https://plotly.com/javascript/react/) library. The visualization will take the form of a point plot with a trend line and bar graphs. We also used [Moment](https://www.npmjs.com/package/react-moment) to make calculations upon date objects.

Technical Challenges:
* Reading data points from MongoDB and organizing for display
* Constructing visualization

# Group Members and Work Breakdown
Jonathan Ortiz, George Tsimis, Neil Pandya, Matteo Rossant

**Weekend**
* User Auth
* Log and User Models
* Frontend Setup

**November 15**
* **Neil** - allow user to create a log / create page that shows plot of freq of logs vs time
* **Jon** - Frontend Setup / Backend Flex
* **George** - Backend CRUD for logs
* **Matteo** - User Show Page Front End

**November 16**
* **Neil** -  algorithm calculating the user’s next allowed participation of habit for downward trend
* **Jon** - Frontend Flex / Backend Flex
* **George** - Backend user prof
* **Matteo** - Groups Front end components

**November 17**
* **Neil** - friends + style
* **Jon** - Frontend Flex / style
* **George** - Backend
* **Matteo** - groups / Friends

**November 18th**
* **Neil** - style + heroku push
* **Jon** - style + heroku push
* **George** - Backend, style + heroku push
* **Matteo** - Frontend, style + heroku push







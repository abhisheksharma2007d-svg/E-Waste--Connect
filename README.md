# E-Waste Connect

A web platform that helps households, students and institutions channel unwanted electronics to authorized recyclers.
**Team CodeXAI** · Bennett University, Greater Noida · SDG 12 (Responsible Consumption and Production)

## Problem
Improper disposal of e-waste is a growing problem in India. CPCB reported an estimated 16,01,155 tonnes of e-waste generated in FY 2021-22 and 5,27,131.57 tonnes dismantled and recycled, showing the need for better channelization.

## Features (Milestone 2 prototype)
- Submit an e-waste pickup request (category, quantity, city, condition, name)
- Find recyclers by city (sample demo data)
- Track request status: Requested → Scheduled → Collected → Recycled
- Impact dashboard (requests, kg pledged, kg recycled; rough estimates)

## Run
Open `index.html` in any modern browser. No install or build step needed. Data is kept in the browser's localStorage.

## Structure
- `index.html` – page structure
- `style.css` – styling (light/dark aware)
- `app.js` – request logic, recycler list, status tracking, impact

## Roadmap
Backend API and database, authentication, recycler dashboard, verified CPCB/SPCB recycler data, location-based matching.

## Team
| Member | Roll / ID | Role |
|---|---|---|
| Abhishek Sharma (Leader) | S26BMTCSU0001 | Team Leader, coordination and Git repository |
| Sohung Rana | S26BMTCSU0020 | Front-end (HTML and CSS) |
| Saksham Rai | S26BMTCSU0021 | Application logic (JavaScript) |
| Raunak Tiwari | S26BMTCSU0014 | System design, diagrams and testing |
| Jivesh Chauhan | S26BMTCSU0025 | Documentation, report and demo video |

## Documentation
- `docs/Milestone2_Report.pdf` – Milestone 2 report (design, demo screenshots, test results)
- `docs/screenshots/` – demo screenshots

> Recycler names are sample demo data.

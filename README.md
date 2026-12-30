# One Week Apart

**Rescue animal dashboard · Python · MongoDB · Dash · Plotly · Dash Leaflet**

A German Shepherd appears in two searches at 156 weeks and only one at 157. When a record seems to disappear, I want to be able to trace that change from the table back to a specific database rule.

[Interactive filter study](docs/index.html) · [Dashboard notebook](ProjectTwoDashboard%20%281%29%20%281%29.ipynb) · [Database module](animal_shelter.py) · [Project report](Project2CompletedCS340%20%281%29.docx)

## Try the boundary case

Open `docs/index.html` locally and switch between 156 and 157 weeks. The fictional dog is an intact male German Shepherd. The mountain filter includes week 156. The disaster filter continues through week 300. Switch to the water example to see how a mixed breed can match a case-insensitive pattern.

| Search | Age in weeks, inclusive | Sex upon outcome |
| --- | --- | --- |
| Water | 26–156 | Intact Female |
| Mountain | 26–156 | Intact Male |
| Disaster | 20–300 | Intact Male |

The browser study uses the notebook’s three query definitions against a synthetic record. These are coursework filters, not a professional assessment of rescue suitability.

## From MongoDB to the dashboard

I kept the database operations in an AnimalShelter class so the dashboard can request records without managing the connection. The filter callback calls `get_query`, reads matching documents and prepares the table with pandas. The table feeds a top-ten breed chart and a map of the selected record.

The full notebook requires JupyterLab, JupyterDash, Dash, Dash Leaflet, Plotly, pandas, PyMongo and access to a compatible MongoDB shelter collection. Check the host, database and collection in the module first. Keep the logo and module next to the notebook. Enter credentials only at the runtime prompts. The standalone study works offline.

## Original project reflection



One of the biggest lessons I learned in this course was the importance of writing code that is maintainable, readable, and adaptable. In Project One, I created a reusable CRUD Python module that separated all database operations from the dashboard itself. Instead of placing MongoDB queries throughout the dashboard code, I could simply call methods from the `AnimalShelter` class whenever data was needed. This made the dashboard much easier to read, debug, and modify.

This project also changed the way I approach problems as a computer scientist. Rather than immediately writing code, I first focused on understanding the client's requirements and breaking the project into smaller pieces. I designed the database connection first, then verified that queries returned the correct data before connecting them to the dashboard widgets.

Computer scientists create software that helps people solve real-world problems more efficiently. In this project, the dashboard allows Grazioso Salvare to quickly identify dogs that meet specific rescue training requirements instead of manually searching through thousands of records. Interactive filters, maps, and charts make the information easier to understand and help support faster decision-making.

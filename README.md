# CampusFlow — Student Planner
**Author:** Cho Yoonseo | Data Literacy Foundations, Assignment 4

CampusFlow is a lightweight, responsive student workspace for organizing assignments and exams and tracking deadlines.

## Run locally
Open **index.html** in Chrome or Edge. All HTML, CSS and JavaScript are embedded in this file so no dependency, internet connection, installation or build step is needed. If a browser blocks local storage for file URLs, the planner still works for the current session, but data may not persist.

- Overview: counts, upcoming deadlines and completion indicator.
- My planner: add, complete, reopen, delete, search and filter tasks.
- Progress: completion rates overall and by course.
- Sample tasks: load examples and remove only sample records.
- Data is stored locally in the current browser when available.

## Files
- `index.html`: standalone webpage (ready for local use and Vercel), with embedded styles and script.
- `index.template.html`, `style.css`, `script.js`: separated editable source for the same webpage.
- `test.js`: run `node test.js` to check task logic in a simulated DOM.

## Deploy to Vercel
**Live website:** https://campusflow-smoky.vercel.app/

**GitHub repository:** https://github.com/yunseeoo-ux/CampusFlow

1. Upload `index.html`, `README.md`, and optionally all other source files to the root of a GitHub repository.
2. Import that repository into Vercel.
3. Choose the **Other** framework preset and no build command; deploy from the repository root.
4. Open the production URL and test the task interactions.

## Limitations
No cross-device synchronization, backend, or user account. Clearing browser storage removes tasks. Browser rendering and online deployment must be verified independently of the automated logic test.

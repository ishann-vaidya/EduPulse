# EduPulse — AI Student Progress Coach

EduPulse is a two-page HTML web app that helps a teacher turn student score data into useful classroom actions.

## In simple words

You paste in a list of students and their scores. EduPulse then asks Claude AI to:

- find which students are doing well or need help
- suggest a short study plan for each student
- draft a friendly parent email
- show a class dashboard with risk levels and grades
- create links that open Google Sheets, Google Docs, Gmail, and Google Calendar with the right content filled in

## Pages

- [index.html](index.html) - the input page where you paste scores or edit the roster
- [results.html](results.html) - the results page where Claude analysis, study plans, emails, and exports appear

## What you can do with it

- Paste CSV-style data or type student data into the table
- Load demo data instantly for a presentation
- Analyze all students in parallel with Claude
- View results in three tabs:
  - Class Overview
  - Student Study Plans
  - Parent Emails
- Export results to Google services
- Copy study plans or email drafts to the clipboard

## File

- [index.html](index.html) - the entire app, including layout, styling, and JavaScript

## How to use it

1. Open `index.html` in a browser.
2. Enter your Anthropic API key at the top.
3. Add student data by pasting CSV or using the table.
4. Click **Analyze with Claude**.
5. Review the separate results page and use the Google export buttons.

## Demo data

The **Load demo data** button fills the app with six sample students:

- 2 high-risk declining students
- 2 medium stable students
- 2 strong improving students

This is useful for a hackathon demo or a quick walkthrough.

## Notes

- The API key is kept only in memory while the page is open.
- If the API key is missing, the app can still show a local fallback version of the analysis so the demo keeps working.
- The app now uses two HTML pages so the input screen and the results dashboard are separated.

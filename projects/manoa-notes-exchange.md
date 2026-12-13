---
layout: project
type: project
image: img/manoa-notes-exchange/mne-square.png
banner: img/banners/manoa-notes-exchange-1600x800.jpg
title: "Manoa Notes Exchange"
date: 2026-12-12
published: true
labels:
  - Next.js
  - TypeScript
  - PostgreSQL
  - Team Project
summary: "A web app where UH Mānoa students share and rate study materials by course, semester and instructor, built by a team of five."
---

Manoa Notes Exchange is a web application where UH Mānoa students share study materials for their courses. Students sign up with a hawaii.edu email, find a course, and see notes, study guides and practice problems organized by semester and instructor. They can upload links to their own materials, rate courses and individual materials, bookmark what they want to come back to, and report anything that doesn't belong. Admins manage courses and semester offerings, review reports, and can remove a material without deleting it.

Five of us built it over three milestones for ICS 314 at UH Mānoa. The app uses Next.js and TypeScript, React Bootstrap for the interface, Prisma with a PostgreSQL database, and Playwright tests that run on every push through GitHub Actions. The live version is deployed on Vercel with a Neon database.

<img class="img-fluid" src="../img/manoa-notes-exchange/mne-browse.jpg" alt="A course page on Manoa Notes Exchange showing filters, ratings and two shared materials">

*A course page, with filters by instructor, type and semester, course and material ratings, and Report buttons.*

## My contributions

I worked with Claude throughout this project, both to understand the parts of the stack I was new to and to write and check the code. I applied every change myself and reviewed it with `git diff`, lint, build and the test suite before merging.

- **Setup and deployment:** created the team's GitHub organization, deployed the app to Vercel with a Neon PostgreSQL database, and applied every database migration to the live database before its code was merged, so the live site never ran code that expected tables it didn't have yet.
- **Upload:** built the Upload page and the server function that saves a material. Links are only accepted from Google Drive, Google Docs, Slides or Sheets, and GitHub, and the same rules are checked again on the server, so a lookalike link or a request that skips the page is refused.
- **Data model:** added the instructor and semester offering tables that the rest of the app builds on, so a material belongs to a specific course, semester and instructor.
- **Ratings, reports and admin tools:** course and material ratings, a Report button with an admin Reports tab (Keep or Remove), and admin tools to rename and delete courses and instructors safely.
- **Sign-up and security fixes:** limited sign-up to hawaii.edu addresses with the check repeated on the server, made email sign-in case-insensitive, and fixed form errors that weren't showing in Safari.
- **Project management and docs:** wrote and organized the issues and boards for each milestone, wrote team guides on how the app and database fit together, kept the project home page and User Guide current, and handled the final merges and test fixes before each submission.

<img class="img-fluid" src="../img/manoa-notes-exchange/mne-upload.jpg" alt="The Upload page with course, semester, instructor, type, link and description fields">

*The Upload page. The instructor list narrows to the chosen semester, and only links from approved hosts are accepted.*

## What I learned

Most of the websites I'd built before this were single pages that handed anything server-side to an outside service. This was the first application where we wrote and maintained our own back end, and it taught me a few things I don't think I'd have learned working alone.

The first was that there are two databases to think about, not one. Each of us had a local database for development, and the live site had its own. A change to the database had to reach the live one before the code that needed it, and a command pointed at the wrong one could do real damage. I got into the habit of checking which database a command was targeting before running it.

The second was that the server has to check everything itself. Validation in the browser makes a form easier to use, but anyone can skip the page and send a request directly. Who's allowed to do something, and who did it, has to come from the signed-in session, not from anything the form sends.

The third was about working as a team. Some of the issues I wrote early on were longer and more detailed than they needed to be, which made them harder for teammates to pick up, not easier. Smaller issues with a clear definition of done worked better. Near the end, a test that passed on my machine failed on a fresh database because it depended on data that only existed locally, which was a good reminder that "works for me" isn't the same as working.

<img class="img-fluid" src="../img/manoa-notes-exchange/mne-admin-reports.jpg" alt="The admin Reports tab listing an open report with Keep and Remove buttons">

*The admin Reports tab. Keep closes a report, and Remove hides the material from every page without deleting it.*

## Links

- Project home page and documentation: <a href="https://manoa-notes-exchange.github.io/" target="_blank" rel="noopener noreferrer">manoa-notes-exchange.github.io</a>
- Source code: <a href="https://github.com/manoa-notes-exchange" target="_blank" rel="noopener noreferrer">github.com/manoa-notes-exchange</a>
- Live app: <a href="https://manoa-notes-exchange.vercel.app/" target="_blank" rel="noopener noreferrer">manoa-notes-exchange.vercel.app</a>

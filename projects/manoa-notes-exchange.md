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

Manoa Notes Exchange is a web application where UH Mānoa students can share study materials for their courses. Students sign up with a hawaii.edu email, look up a course, and find notes, study guides and practice problems organized by semester and instructor. They can upload links to their own materials, rate courses and individual materials, bookmark materials they want to come back to, and report anything that doesn't belong. Admins manage courses and semester offerings, review reports, and can remove a material without deleting it.

Five of us developed the application over three milestones for ICS 314 at UH Mānoa. It uses Next.js and TypeScript, React Bootstrap for the interface, and Prisma with a PostgreSQL database. Playwright tests run on every push through GitHub Actions, and the deployed version runs on Vercel with a database hosted on Neon.

<img class="img-fluid" src="../img/manoa-notes-exchange/mne-browse.jpg" alt="A course page on Manoa Notes Exchange showing filters, ratings and two shared materials">

*A course page with filters for instructor, type and semester, course and material ratings, and Report buttons.*

## My contributions

I worked with Claude throughout this project, both to understand parts of the stack that were new to me and to help write and review code. Rather than letting it modify our repository directly, I applied the changes myself and reviewed them with `git diff`, lint, the build and our tests before merging.

- **Setup and deployment:** I set up our GitHub organization and deployed the application to Vercel with a PostgreSQL database on Neon. I also handled applying database migrations to the deployed database before the related code was merged, so the live site wouldn't run code that expected tables it didn't have yet.
- **Upload:** I worked on the Upload page and the server-side function that saves a material. Links are only accepted from Google Drive, Google Docs, Slides or Sheets, and GitHub, and the same rules are checked again on the server, since someone could skip the page and send a request directly.
- **Data model:** I added the instructor and semester offering tables that other parts of the application rely on, so each material belongs to a specific course, semester and instructor.
- **Ratings, reports and admin tools:** I worked on course and material ratings, a Report button with an admin Reports tab where a report can be kept or the material removed, and admin tools for renaming and deleting courses and instructors.
- **Sign-up fixes:** I helped restrict sign-up to hawaii.edu addresses with the check repeated on the server, made sign-in emails case-insensitive, and fixed form error messages that weren't showing in Safari.
- **Project management and documentation:** I drafted and organized the issues and project boards for each milestone, wrote guides on how our application and database fit together, kept our project home page and User Guide up to date, and handled the final merges and test fixes before each submission.

<img class="img-fluid" src="../img/manoa-notes-exchange/mne-upload.jpg" alt="The Upload page with course, semester, instructor, type, link and description fields">

*The Upload page. The instructor list narrows to the selected semester, and only links from approved sites are accepted.*

## What I learned

Before this project, most of the websites I'd developed were single pages that relied on outside services for anything that needed server-side processing. This was the first application where we had to develop and maintain our own back end, and there were a few things I don't think I would have learned to the same extent working on my own.

The first was that there were two databases to keep in mind rather than one. Each of us had a local database for development, and the deployed application had its own. A change to the database had to reach the deployed one before the code that depended on it, and a command run against the wrong database could cause real problems. I got into the habit of checking which database a command was targeting before running it.

The second was that the server needs to check things for itself. Validation in the browser makes a form easier to use, but someone could bypass the page and send a request directly. My understanding now is that decisions about who is allowed to do something, and who did it, should come from the signed-in session rather than from what the form sends.

The third was about working as a team. Some of the issues I wrote early on were longer and more detailed than they needed to be, which made them harder for teammates to approach rather than easier. Smaller issues with a clearer idea of what "done" meant worked better for us. Near the end of the project, a test that passed on my machine failed on a fresh database because it depended on data that only existed locally. That made me more aware that something working in my own environment doesn't necessarily mean it works everywhere else.

I don't think I could have developed every part of this application independently at my current level of experience. Working on it with my team and with Claude gave me a better understanding of how the pieces fit together, and a clearer sense of what I still need to learn.

<img class="img-fluid" src="../img/manoa-notes-exchange/mne-admin-reports.jpg" alt="The admin Reports tab listing an open report with Keep and Remove buttons">

*The admin Reports tab. Keep closes a report, and Remove hides the material from every page without deleting it.*

## Links

- Project home page and documentation: <a href="https://manoa-notes-exchange.github.io/" target="_blank" rel="noopener noreferrer">manoa-notes-exchange.github.io</a>
- Source code: <a href="https://github.com/manoa-notes-exchange" target="_blank" rel="noopener noreferrer">github.com/manoa-notes-exchange</a>
- Live app: <a href="https://manoa-notes-exchange.vercel.app/" target="_blank" rel="noopener noreferrer">manoa-notes-exchange.vercel.app</a>

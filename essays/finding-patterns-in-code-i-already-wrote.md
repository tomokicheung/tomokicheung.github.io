---
layout: essay
type: essay
title: "Finding patterns in code I already wrote"
# All dates must be YYYY-MM-DD format!
date: 2026-12-02
published: true
labels:
  - Software Engineering
  - Design Patterns
  - Final Project
---

When I first learned that design patterns were a common topic in software engineering interviews, I was under the impression that they were something developers decided on before writing their code, similar to choosing which framework to use for a project. While reviewing the code for our final project, Manoa Notes Exchange, with the assistance of Claude, I learned that we were already making use of several design patterns. Some were present in the template and libraries we used, while others were present in parts of the application we developed ourselves. What I found interesting was that I had already worked with some of these patterns without knowing what they were or why they were structured that way.

My understanding of a design pattern is that it's a reusable approach to solving a problem that commonly occurs in software development. It isn't a piece of code that can be copied from one project to another, but rather a way of organizing code to address a particular kind of problem. I think one of the benefits of learning about design patterns is having the vocabulary to describe how a piece of software is structured.

Something that helped me better understand these concepts was breaking down what happens when a student shares a link to their course materials on our website. What appears to be a relatively simple operation from the student's perspective involves several different parts of our application. Looking at those parts individually and how they interact with one another helped me make connections between our code and some of the design patterns covered in this module.

## Separating form validation

On our Upload page, students provide information such as the title of their material, the course, semester, instructor, and a link to the material itself. We use React Hook Form to manage the form and Yup to define the validation rules for the information being submitted.

```ts
useForm<UploadMaterialData>({
  resolver: yupResolver(UploadMaterialSchema),
});
```

This is an example of the **Strategy pattern**. Rather than having the validation logic tied directly to the form, React Hook Form allows us to specify a resolver that handles the validation. If we were to use a different validation library, such as Zod, we could change the resolver and its corresponding schema without having to restructure the form itself.

Separating the validation rules from the form also allows us to reuse those rules elsewhere in our application. We use the same `UploadMaterialSchema` on both the client and the server, including the rule that only accepts links from Google Drive, Google Docs or Slides, and GitHub. Although we perform validation on the client, a user could bypass the Upload page entirely and send a request directly to the server. Reusing the schema allows us to enforce the same rules on the server rather than assuming that the information has already been validated.

![The Upload page refusing a lookalike link](../img/essay/upload-refused-link.png)

*The Upload page refusing a lookalike link that contains "drive.google.com" but points somewhere else.*

## One function, several steps

Once the form is submitted, it makes a call to a function named `addMaterial()`. There are several things that need to happen before the material can be saved to our database. The function verifies that the user is signed in, validates the submitted information, identifies the uploader through their session rather than from the form, and checks that the selected course offering exists before saving the material.

This resembles the **Facade pattern**, which provides a simplified interface for interacting with a more complex system. The Upload page doesn't need to handle each of these operations individually. It can make a call to `addMaterial()` without needing to know how each step is implemented.

I can see why this approach becomes more useful when working in a team. There are five of us working on different parts of the same application, and `addMaterial()` is defined in a file called `dbActions.ts` alongside other functions that change our database, such as adding a course offering or bookmarking a material. Having these operations handled through designated functions reduces the need for us to implement similar logic independently. It also reduces the possibility of overlooking an important step, such as verifying the identity of a user before modifying the database.

## Connecting Prisma to PostgreSQL

Another example was in our `src/lib/prisma.ts` file, which came with the template we started from.

```ts
const adapter = new PrismaPg({ connectionString });
const prisma = new PrismaClient({ adapter });
```

Our application uses Prisma to interact with a PostgreSQL database hosted on Neon for the deployed version of our website. The `PrismaPg` adapter allows Prisma to communicate with PostgreSQL through the `node-postgres` driver. This is an example of the **Adapter pattern**, where an interface is adapted into one that another part of the system can work with. One analogy that helped me understand this was a travel adapter. Rather than having to change the plug of a device or the outlet itself, we introduce something in between that allows the two to work together.

The same file also provides a shared instance of `PrismaClient` that the rest of our application, including our seed script, imports instead of creating its own instance whenever it needs to interact with the database. This resembles the **Singleton pattern**, although sharing an instance through a module doesn't necessarily guarantee that only one instance exists across the entire application. From what I understand, one benefit of sharing the instance is avoiding the unnecessary creation of additional database clients and their associated connection pools.

## Looking back

Before learning about design patterns, I was mostly concerned with understanding what a piece of code was doing and whether it worked. I still think those are important considerations, but learning about design patterns has given me another way to look at code, particularly when trying to understand why certain parts of an application are structured the way they are.

What I found interesting throughout this module was that many of the patterns I learned about were already present in our project. Having Claude help me break down the code and relate it to these patterns made the concepts easier for me to understand. At the same time, I don't think being able to follow an explanation of a design pattern in existing code necessarily means I would have recognized it on my own or known when to implement it myself.

I think that's an area where I still need more experience. Going forward, I'd like to get better at recognizing these patterns when reading code, understanding the problems they're intended to address, and eventually being able to make more of those design decisions myself.

*AI use: I used Claude to help examine our project's implementation, identify potential examples of design patterns, and understand their purpose through technical breakdowns, mappings, and analogies. I also used Claude to check the essay against our project's repository and to suggest revisions to its wording and structure. I used ChatGPT for grammar, wording, and structural feedback while revising this essay. The experiences, opinions, and examples discussed are my own.*

# Bug ticket gatekeeper

A clickable prototype of a bug report form that asks for missing details **before** a ticket reaches developers.

**[Try the demo](https://natasabozic90-web.github.io/bug-gatekeeper/)**

## The problem

Throughout my career in product and business analysis, I have seen the same thing: bug tickets that say "it's broken" and little else. Someone then has to chase the reporter for details before a developer can even take a first look.

## How it works

1. The reporter describes the bug in their own words and clicks **Create ticket**.
2. The check runs as part of that click. It looks for four things:
   - **Context:** which feature or page is this about?
   - **Steps to reproduce:** what did the person do, in order?
   - **Expected result:** what should have happened?
   - **Actual result:** what happened instead?
3. If something is missing or too vague, the form asks only about that.
4. When everything is clear, the ticket goes to the developer queue in a standard format.

## Product decisions

- **The check is part of creating a ticket.** People in a hurry would skip a separate "Check my ticket" button.
- **There is a way out.** "Submit anyway" asks for a reason and marks the ticket as incomplete, so an urgent problem is never blocked.
- **A screenshot or video is strongly encouraged, not required.** Some problems can't be captured.
- **It should never guess.** An invented step can waste more developer time than a missing one.
- **The reporter sees only what they need.** The finished ticket and the developer queue are shown in this demo, but they wouldn't be part of the reporter's screen.

## Why use AI?

A normal form can check that a field is filled in, but it would accept "it doesn't work" as an answer. AI can judge whether the answer is useful to a developer.

## What is real in this demo

- The four examples use **prepared results**, not live AI.
- This version does not check your own text. A separate version, which runs inside Claude, is set up to do that with live AI.
- All data is invented, and "Factuo" is a fictional app.
- Tickets are not saved. They disappear when you close the page.

## What I would measure

- Share of tickets that are complete when first submitted
- How often people use "Submit anyway", and why
- Time from ticket created to a developer's first look
- How often the check asks for something the reporter already gave

## Next step

Test the live check on a set of invented tickets, compare its results with my own review, and write down where it is too strict or too soft.

## About

This is a personal project. I defined the problem, the rules and the user flow, and built the prototype with Claude.

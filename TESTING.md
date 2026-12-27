# Guide for reviewers and AI testers

## How to test

Use a real browser. The page is drawn by JavaScript, so fetching the HTML alone shows only the template and data.

Test at two sizes: desktop (1366 x 900) and phone (390 x 844).

If you can't run a browser, read `index.html`: markup is in `<template id="ui">`, data and logic are in the scripts below it.

## Things to try

1. **First visit:** from Feed, pick a town, then topics. Does the feed change right away? Remove one and use Undo.
1. **Next step bar:** scroll down before and after picking a town. Is the one suggested action useful and easy to dismiss?
1. **Cards:** open a summary, save a decision, then find it under Saved.
1. **Rating and donating:** rate the feed or a meeting page, or finish the weekly signup. A donation ask should appear only after a good rating or a signup, and "Not now" should stop it.
2. **Search:** find Auburn, then a topic such as data centers.
3. **Meetings:** filter the list, open one, then use the Summary, Decisions and Transcript tabs.
4. **Votes:** open Phenix City, May 19, 2026, then the Votes tab.
5. **Reels:** play, skip, follow a topic, and move between meetings.
6. **Topic map:** from Reels, try This meeting, All meetings and All towns. Tap a pin, then its time.
7. **Back button:** it should close a panel before it leaves a page.
8. **Keyboard:** reach the main controls with Tab.

## Please report

- What you did, the screen size, what happened, and what you expected
- Problems that stop someone first, then wording, then looks
- Whether you used a browser or only read the code

## Decisions already made

Please don't suggest changing these:

- The logo, brand colors and tagline
- No separate create-account page
- No email box for the newsletter: it goes to the email on a person's account
- No footer in Reels
- Donations are never the first ask
- Zeffy and Every.org show only for towns in AL, IA, ID, MO, NE, SD and TX. Everyone else sees PayPal Giving Fund only
- City outlines instead of street maps
- Private properties shown only as a rough area

## Known limits

- This is a mockup. Sign-in, alerts and feedback notes are not connected to anything.
- The donation links open real donation pages. Please don't submit a gift while testing.
- Only some meetings, towns and transcripts are loaded.
- Pins were checked by hand and some places are missing.
- Meeting videos are real YouTube videos and play with sound. YouTube blocks some automated browsers and shows "Video unavailable" or asks for a sign-in. That is YouTube's block, not a fault in the page, so please don't report it.

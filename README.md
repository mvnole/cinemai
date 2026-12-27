<img src="public/logo-cinemai.png" alt="CinemAI" width="112">

# CinemAI
**A React film catalogue and video player · Archived prototype**

I wanted a viewer to be able to search for a film, inspect it without losing their place, and move into playback. CinemAI explores that journey across a catalogue, a film detail overlay and a dedicated viewing page.

## Explore the source

| Interaction | Implementation |
| --- | --- |
| Browse and switch screens | [Application routes](src/App.js) |
| Search the catalogue | [Search view](src/pages/SearchPage.js) |
| Choose or edit a viewer profile | [Profile manager](src/pages/ManageProfilesPage.js) |
| Review account preferences | [Settings](src/components/SettingsPage.jsx) |
| Open the sign-in flow | [Login view](src/pages/LoginPage.js) |

## Technical choices

React Router separates browsing, profile management and playback. Framer Motion handles view transitions. The original implementation used Supabase for account and data services and Backblaze B2 for object storage.

**React 18 · JavaScript · Tailwind CSS · React Router · Framer Motion**

## Project status

The original backend has been retired. This repository is a source walkthrough. Authentication, remote media and database features require replacement services. Keep credentials outside version control and privileged operations on a trusted server.

[More projects by Alex Manolache](https://github.com/mvnole)


# UH Mānoa Lost & Found

### A centralized lost and found website for the UH Mānoa community

## Team Members

| | Name | GitHub |
|:-:|---|---|
| <img src="https://github.com/rikisane.png" width="80"> | Riki Sanehira | [rikisane](https://github.com/rikisane) |
| <img src="https://github.com/linsammi.png" width="80"> | Sammie Lin | [linsammi](https://github.com/linsammi) |
| <img src="https://github.com/ethankirkham04.png" width="80"> | Ethan Kirkham | [ethankirkham04](https://github.com/ethankirkham04) |
| <img src="https://github.com/JZu808.png" width="80"> | Jeremy Molina | [JZu808](https://github.com/JZu808) |

## Overview

UH Mānoa Lost & Found is a web application designed to help students and staff find lost items around campus. Currently, lost items are reported through different offices, social media pages, and group chats, making it difficult for people to find their belongings.

Our goal is to create one website where users can report lost or found items, search through existing posts, and connect with others to recover their belongings.

## Features

Our application will include:

- **Lost and Found Posts:** Users can post items with pictures, descriptions, categories, and locations.
- **Search and Filtering:** Users can search for items based on category, description, or location.
- **User Accounts:** Users can sign in, manage their posts, and save possible matches.
- **Automatic Matching:** The system can suggest potential matches between lost and found items.
- **Notifications:** Users can receive notifications when a possible match is found.
- **Item Verification:** Finders can ask verification questions before returning an item. After successful verification, the system can provide a redemption code for pickup.

## Planned Pages

We plan to develop the following pages:

1. **Landing Page:** Introduces the application and provides login options.
2. **Browse Items Page:** Displays lost and found items with search and filtering.
3. **Report Item Page:** Allows users to submit lost or found item reports.
4. **Item Details Page:** Displays information about a specific item.
5. **User Dashboard:** Allows users to manage their posts and saved matches.

## Mockups

Below are our initial hand-drawn mockups for the UH Mānoa Lost & Found application.

![UH Mānoa Lost & Found Mockups](mockup.png)

## Development Tools

- Next.js
- React
- Bootstrap 5
- TypeScript
- GitHub
- Vercel

## Project Links

- [GitHub Organization](https://github.com/UHM-LaF)
- [Application Repository](https://github.com/UHM-LaF/lost-and-found)
- [Website Repository](https://github.com/UHM-LaF/uhm-laf.github.io)
- [Team Contract](https://docs.google.com/document/d/1efYDjcV5zIe6wEJnHB0GmTwKt06BOGtC7FJocyD_SZk/edit?tab=t.0)

## Development Progress

### Milestone 1 (M1)

Our first milestone focuses on developing the landing page, creating mockups for the main application pages, and deploying the initial version of the application.

Additional screenshots, deployment links, and project board information will be added as development continues.

## Developer Guide

This section explains how to download, install, run, and modify UH Manoa Lost & Found.

### Prerequisites

Install these first:

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (LTS version)
- [PostgreSQL](https://www.postgresql.org/download/) (remember the password you set for the `postgres` user)

### 1. Download and install

~~~
git clone https://github.com/uhm-laf/lost-and-found.git
cd lost-and-found
npm install
~~~

### 2. Set up the database

Copy `sample.env` to a new file called `.env` (on Windows PowerShell use `copy` instead of `cp`):

~~~
cp sample.env .env
~~~

Open `.env` and set `DATABASE_URL` to your local PostgreSQL, replacing `YOURPASSWORD` with your `postgres` password:

~~~
DATABASE_URL="postgresql://postgres:YOURPASSWORD@localhost:5432/lostandfound?schema=public"
AUTH_SECRET=any-long-random-string
AUTH_URL=http://localhost:3000
~~~

Then create the tables and load the sample data:

~~~
npx prisma migrate dev
npm run seed
~~~

The `.env` file is ignored by Git. Never commit it.

### 3. Run the app

~~~
npm run dev
~~~

Open [http://localhost:3000](http://localhost:3000). You can sign in with the default accounts listed in `config/settings.development.json` (password: `changeme`).

To look at or edit the database directly, run `npx prisma studio`.

### 4. Check your code

Run ESLint:

~~~
npm run lint
~~~

Run the Playwright tests (the first time, run `npx playwright install` to download the browsers):

~~~
npm run playwright
~~~

GitHub Actions runs ESLint and the Playwright tests automatically on every push and pull request.

### 5. Project structure

| Path | What it holds |
|---|---|
| `src/app/` | One folder per page (`browse`, `report`, `items/[id]`, `dashboard`). Each page is `page.tsx`. |
| `src/components/` | Shared components such as the Navbar and Footer. |
| `src/lib/prisma.ts` | The database connection used by pages. |
| `prisma/schema.prisma` | The database tables (`User`, `Item`). |
| `tests/` | Playwright tests. |

### 6. Making changes

We follow Issue Driven Project Management:

1. Pick an issue on the project board and note its number.
2. Create a branch for it: `git checkout -b issue-NN`
3. Make your changes, then run `npm run lint`.
4. Bring in the latest work: `git checkout main`, `git pull`, `git checkout issue-NN`, `git merge main`
5. Push and open a pull request with `Closes #NN` in the description.
6. Merge once all checks pass.

### 7. Deployment

The app is deployed on [Vercel](https://vercel.com/). Every merge to `main` deploys automatically, and every pull request gets its own preview link. The production database URL and `AUTH_SECRET` are stored in the Vercel project's Environment Variables, not in the repository.

## Project Status

[![CI](https://github.com/uhm-laf/lost-and-found/actions/workflows/ci.yml/badge.svg)](https://github.com/uhm-laf/lost-and-found/actions/workflows/ci.yml)

- [Live App](https://lost-and-found-eight-flax.vercel.app)
- [M1 Project Board](https://github.com/orgs/uhm-laf/projects/1)
- [M2 Project Board](https://github.com/orgs/uhm-laf/projects/2)
- [M3 Project Board](https://github.com/orgs/uhm-laf/projects/5)

## User Guide

### Welcome Page

The site opens on a full-screen welcome page with the campus photo. "Enter the site" goes to the Home page, and "Browse Items" goes straight to the posts. The Welcome link in the navbar comes back here.

![Welcome Page](images/welcome.png)

### Home

Home explains how the site works in three steps: find items, report items, and get notified. The laf. logo in the top left always comes back to this page.

![Home](images/home.png)

### Browse Items

Every lost and found post shows as a green card with a LOST or FOUND header, a photo, where it was lost or found, and when. Posts with a reward show a gold reward plate. Users can search by keyword, filter by type, category, and location, and sort by newest, oldest, or highest reward. The heart button saves an item for later.

![Browse Items](images/browse.png)

### Item Pop-up

Clicking a post opens it in a pop-up that grows out of the card, so users never leave the page they were on. It shows the photos (with arrow buttons when there are several), the description, the spot on the campus map, and a Contact button that shows the poster's email. "Open full page" gives a link that can be shared.

![Item Pop-up](images/item-popup.png)

### Item Details

The same details as the pop-up on their own page, for shared links.

![Item Details](images/item-details.png)

### Report an Item

The Report button in the bottom-right corner of every page slides out the report form without leaving the page. Signed-in users choose "I Lost an Item" or "I Found an Item", add a title, category, and description, and drop a pin on the campus map (or search for a building or parking zone). Lost items can offer an optional reward, paid in person. Up to 3 photos can be added, and they show as previews before posting.

![Report an Item](images/report.png)

### Sign In and Forgot Password

Accounts use UH

![Sign In](images/signin.png)

![Forgot Password](images/forgot-password.png)

### Dashboard

Signed-in users have their own dashboard. My Posts shows their posts as the same green cards, marked Active or Resolved, with a button to remove a post. Saved Items, Notifications, and Settings each have their own tab.

![Dashboard](images/dashboard.png)

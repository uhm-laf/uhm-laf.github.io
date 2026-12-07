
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

## Project Status

[![CI](https://github.com/uhm-laf/lost-and-found/actions/workflows/ci.yml/badge.svg)](https://github.com/uhm-laf/lost-and-found/actions/workflows/ci.yml)

- [Live App](https://lost-and-found-eight-flax.vercel.app)
- [M1 Project Board](https://github.com/orgs/uhm-laf/projects/1)
- [M2 Project Board](https://github.com/orgs/uhm-laf/projects/2)
- [M3 Project Board](https://github.com/orgs/uhm-laf/projects/5)

## User Guide

### Landing Page

The landing page introduces UH Manoa Lost & Found and lets users sign in or browse items.

![Landing Page](images/landing.png)

### Browse Items

Users can see every lost and found post, search by keyword, and filter by type, category, and location. Clicking a card opens that item's details.

![Browse Items](images/browse.png)

### Report an Item

Signed-in users can report something they lost or found. They choose Lost or Found, fill in the title, category, location, and description, and can upload photos.

![Report an Item](images/report.png)

### Item Details

Shows everything about one item: photo, Lost/Found badge, location, when it was posted, and description. Clicking Contact Finder shows the poster's email so users can reach them.

![Item Details](images/item-details.png)

### Dashboard

Signed-in users can see and manage their own posts and saved items.

![Dashboard](images/dashboard.png)
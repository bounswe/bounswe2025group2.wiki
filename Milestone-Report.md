# Executive Summary

## Current Status (Just bulletpoints, needs change/expansion)
- Wiki pages like designs & requirements ✔
- External APIs ✔
- Most basic functions of the MVP ✔
- Mentor functions ╳

### Backend

### Fronted

### Mobile (settings.py part needs expansion)
- [Ekin Menken](https://github.com/bounswe/bounswe2025group2/wiki/Ekin-Menken)
- [Güney Yüksel](https://github.com/bounswe/bounswe2025group2/wiki/G%C3%BCney-Y%C3%BCksel)
- [Talha Başıbüyük](https://github.com/bounswe/bounswe2025group2/wiki/Talha-Ba%C5%9F%C4%B1b%C3%BCy%C3%BCk)
- [Volkan Bora Seki](https://github.com/bounswe/bounswe2025group2/wiki/Volkan-Bora-Seki)

Entire project is built with React Native. Currently the app has almost all of the necessary funcitons of an MVP. But it lacks any function related to Challanges & Leaderboards. It has 2 non-domain-specific external APIs accessible; one returns random cat facts and other returns your location based on your IP. Contrary to the frontend, the mobile works with a local server. Before setting up the server, the settings.py inside backend folder needs to be altered.

## Project Plan

# Individual Contribution

<details><summary>Güney Yüksel</summary><blockquote>

- Took on moderator role in our meetings.
- Took part in designing the Class Diagram.
- Took part in writing the nonfunctional parts of the requirements.
- Created the main page mockup, we used that design with some tweaks in the actual app.
- Created the first version of our [project](https://github.com/orgs/bounswe/projects/106).
- Initially took part in both Frontend and Mobile team but then shifted to mobile when that part needed more help.
- After Ayhan wrote the initial version of the frontend, I made a general design overhaul. Updated it with our color schemes and added a Dark Mode(which abandoned later on). I added some mock data too, which mostly got overriden once the actual backend conections were secured.
- Wrote the inital version of the mobile. This version included a basic navigation logic, top bar, bottom bar, and home page with mock data.
- Designed setting page in both mobile and frontend.
- Wrote every API connection of our mobile part except for the notifications. (Login, Registration, Feed, Settings, Thread Interactions, etc.)
- Fixed quite a lot of bugs about mobile-backend connections as they happened. 
- Recorded a basic [demo](https://github.com/bounswe/bounswe2025group2/blob/main/demo_videos/mobile-demo.mp4) for the mobile part.

The links to my work in this repo is accessible via my [contribution table](https://github.com/bounswe/bounswe2025group2/wiki/Güney-Yüksel#contribution-tables) in my wiki page.

The biggest challange for me was the 403 error code we got on Login operations. Mobile started API connections in later stages so changing the backend to suit our needs was not a viable option. We needed a CSRF token to overcome any authorization problem. Which frontend cookies handle automatically. In mobile, I also added cookies. To get the token we needed any GET function from our backend. After login this wasn't a big issue but we got 403 even before Login in some occasions. Until fixing this bug the only solution was to rebuild the server all over again. After our external APIs added, I called one of their GET functions since most of them weren't depending on user being logged in. I didn't use the body I got as a response in anywhere but it helps the code to secure credentials.

- [Commits](https://github.com/bounswe/bounswe2025group2/commits/main/?author=SouthAscend)
- [Unit Test](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_ip_location.py)
- [Pull Requests](https://github.com/bounswe/bounswe2025group2/pulls?q=is%3Apr+assignee%3ASouthAscend), all got reviewed.
- Code Review: In most of my work, Volkan designed the mobile part and I connected it to our backend after reviewing his work. These PR's fall under that category: [PR #252](https://github.com/bounswe/bounswe2025group2/pull/252), [PR #287](https://github.com/bounswe/bounswe2025group2/pull/287), [PR #302](https://github.com/bounswe/bounswe2025group2/pull/302). I also made other reviews: [PR #183](https://github.com/bounswe/bounswe2025group2/pull/183), [PR #180](https://github.com/bounswe/bounswe2025group2/pull/180), [PR #174](https://github.com/bounswe/bounswe2025group2/pull/174)
- [External API description](https://github.com/bounswe/bounswe2025group2/wiki/Güney-Yüksel#external-api-in-352-milestone--ip-api)
- [External API PR](https://github.com/bounswe/bounswe2025group2/pull/268)
</blockquote>
</details>

# Evaluation of Tools & Processes

## Backend

## Frontend

## Mobile
**React Native:** Learning React Native was challanging because of its component-based structure. But after the learning curve, it was a relatively developer-friendly code due to how easy it is to read and write.

**Metro & Emulator:** Installing it was difficult due to the specific configurations needed. Even after installing there were some issues. Building the app took upto an hour on some occasions. But the devtools of Metro was really helpful for logging and debugging.

**Working with server:** Our backend team did an excellent job on writing documentations on building the server and connecting to endpoints. But working with it was really hard on the computer's RAMs. When we're working on the mobile code we needed to keep a lot of windows open. 2 terminals for emulator, metro terminal, app running terminal, Docker, server running terminal, dbeaver, IDE, browser if needed. These are not including any extra tabs on browsers, background apps unrelated to our app, file explorers, or any other software for personal use.
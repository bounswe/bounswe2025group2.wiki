# Executive Summary

## Current Status (Just bulletpoints, needs change/expansion)
- Wiki pages like designs & requirements ✔
- External APIs ✔
- Most basic functions of the MVP ✔
- Mentor functions ╳

### Backend

### Fronted
- [Ali Ayhan Gunder](https://github.com/bounswe/bounswe2025group2/wiki/Ali-Ayhan-Gunder)
- [Guney Yuksel](https://github.com/bounswe/bounswe2025group2/wiki/G%C3%BCney-Y%C3%BCksel)
- [Ahmet Salih Turkel](https://github.com/bounswe/bounswe2025group2/wiki/Ahmet-Salih-Turkel-%E2%80%90-Introduction)
- [Ahmet Burak Cicek](https://github.com/bounswe/bounswe2025group2/wiki/Ahmet-Burak-%C3%87i%C3%A7ek)

The Web_Frontend part of the bounswe/bounswe2025group2 project is a modern web application built with React and TypeScript. It uses Vite for fast development and build processes, and Tailwind CSS for styling. The project structure includes separate directories for the client (frontend), server (backend/API), and shared code. It also supports containerized deployment via Docker.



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

<details><summary>Ali Ayhan Gunder</summary><blockquote>

## Individual Contribution Report

### Overview

This report details my contributions throughout the duration of the project. It highlights my involvement in meetings, documentation, coding, feature implementations, pull requests, API integration, issue handling, and extensive unit testing.

### Contributions by Activity Type

#### Meetings

* Regular attendance and active participation in weekly synchronization meetings and special sessions such as customer meetings and web-focused discussions.
* Engaged actively in project planning, synchronization activities, and progress discussions.

#### Documentation

* Created detailed documentation covering advanced Git topics, scenarios, and meeting notes.
* Maintained and updated various Wiki pages including personal effort tracking and API documentation.
* Produced comprehensive documentation for Cohere LLM integration including technical setup, API endpoints, and privacy considerations.

#### Research & Learning

* Conducted extensive research on effective scenario creation methods and UML class diagram fundamentals.
* Studied React for frontend development and learned web app implementation practices.
* Researched and learned the methodologies for writing effective unit tests and milestone reports.

#### Implementation & Coding

* Developed critical frontend web components, specifically focusing on the Goals and Challenges pages.
* Integrated LLM API chatbot functionality into the Challenges page to enhance user interaction.
* Implemented advanced features and contributed significantly to frontend system construction.
* Managed mockup design tasks for user interaction scenarios, specifically mentor registration and mentor-user contact.

#### Pull Requests

* **#PR136:** Developed the core functionality for the Goals page, enabling dynamic interactions and tracking.
* **#PR174:** Enhanced the Goals page with additional user-friendly features, significantly improving usability.
* **#PR242:** Addressed bugs and enhanced the functionality for the Goals and Challenges pages, improving reliability and user experience.
* **#PR267:** Added robust unit tests for the Goals and Challenges pages to ensure software quality and reliability.
* **#PR277:** Quickly resolved an edge case bug that occurred during goal creation, ensuring seamless operation.

#### Issues

* **#208:** Fixed migration-related bugs in the frontend web part.
* **#213:** Developed the Challenges page functionality.
* **#219:** Learned and implemented unit tests effectively.
* **#221:** Integrated the LLM chatbot for guiding users on the Challenges page.
* **#253:** Conducted research about milestone reporting.

#### API Implementation

* Successfully integrated the Cohere LLM API, adding intelligent chatbot support for fitness challenges. Documented technical details including SDK setup, API authentication, and generation parameters.
* Ensured robust error handling and context management for the Cohere API integration, optimizing performance and user experience.

#### Unit Tests

* Implemented comprehensive unit tests to validate functionality and ensure code quality.
* Wrote detailed unit tests covering authorization rules, data validation, business logic validations, and edge cases.
* Conducted rigorous reviews of unit tests written by teammates, focusing on API implementations such as Zenquotes and Nutritionix.
* Added targeted unit tests to validate critical functionalities of Goals and Challenges pages, significantly improving code reliability.

#### Reviews & Bug Fixing

* Regularly conducted thorough code and design reviews for frontend implementations, API integrations, and test coverage.
* Actively debugged and resolved migration issues and frontend bugs, ensuring stable deployment and operation.
* Contributed significantly to bug identification and resolution, improving the overall software quality and reliability.

### Highlighted Contributions

* **Weeks 7 & 10:** Led coding efforts for web application setup, initial implementations, and extensive feature development for the Goals page.
* **Weeks 12 & 13:** Dedicated extensive efforts towards bug resolution, unit testing, and feature enhancements, ensuring high standards for the project.
* **Week 13:** Conducted significant API implementation and comprehensive testing to guarantee robust and reliable software functionality.

### Overall Effort

* Maintained consistent and proactive weekly contributions across multiple project roles.
* Demonstrated substantial growth in technical expertise, specifically in web frontend technologies, API integrations, and unit testing practices.

### Conclusion

My consistent efforts and proactive approach significantly contributed to the project's progress. My focus on detailed documentation, thorough code reviews, robust API integrations, and comprehensive testing underscore my commitment to delivering high-quality software solutions.


</blockquote>
</details>

# Evaluation of Tools & Processes

## Backend

## Frontend

**React & TypeScript:**  
Learning React with TypeScript was initially challenging, especially getting used to strong typing and component-based structure. However, once the fundamentals were grasped, developing became much more manageable and maintainable. The clear type definitions helped catch bugs early and made the codebase easier to navigate.

**Vite & Build Tools:**  
Setting up Vite as the development server and build tool was smooth and provided fast feedback during development. The hot reloading and fast builds improved productivity. However, integrating some plugins required additional configuration, particularly when combining with Tailwind CSS and TypeScript.

**Tailwind CSS & UI Libraries:**  
Integrating Tailwind CSS sped up the design process, though learning its utility-first approach took some adjustment. Using Ant Design and Radix UI provided ready-to-use components, but customizing them to fit the project’s theme sometimes added complexity. Overall, these tools made it easier to build a consistent and visually appealing UI.

**State Management & Data Handling:**  
React Query and Drizzle ORM made managing server state and database interactions straightforward, but required a good understanding of async patterns and hooks. The learning curve for Drizzle ORM was steeper compared to more mainstream ORMs, but once set up, it was efficient.

**Working with Backend:**  
The backend team provided clear documentation for API endpoints, which made integration easier. Still, running both the frontend and backend locally was resource-intensive, especially when Docker containers were involved. Often, multiple terminals and tools (Vite server, API server, Docker, IDE, browser, and database clients like DBeaver) had to be open, which could slow down less powerful machines.

**Docker & Deployment:**  
Dockerizing the frontend made deployment on different environments consistent. However, initial setup and troubleshooting Docker-specific issues (e.g., networking, cross-platform compatibility) took some effort.

**General Developer Experience:**  
Once the initial setup hurdles were overcome, the development process became efficient. Modern tools and clear structure contributed to a developer-friendly experience, but the number of moving parts (frontend, backend, Docker, DB, etc.) made onboarding new developers a bit daunting.


## Mobile
**React Native:** Learning React Native was challanging because of its component-based structure. But after the learning curve, it was a relatively developer-friendly code due to how easy it is to read and write.

**Metro & Emulator:** Installing it was difficult due to the specific configurations needed. Even after installing there were some issues. Building the app took upto an hour on some occasions. But the devtools of Metro was really helpful for logging and debugging.

**Working with server:** Our backend team did an excellent job on writing documentations on building the server and connecting to endpoints. But working with it was really hard on the computer's RAMs. When we're working on the mobile code we needed to keep a lot of windows open. 2 terminals for emulator, metro terminal, app running terminal, Docker, server running terminal, dbeaver, IDE, browser if needed. These are not including any extra tabs on browsers, background apps unrelated to our app, file explorers, or any other software for personal use.
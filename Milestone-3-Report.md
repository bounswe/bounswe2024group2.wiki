# CMPE352 Group 2 Milestone 3 Report

## Contributors

* **Rukiye Aslan**
* **Osman Yasin Baştuğ**
* **Kamil Deniz Coşkuner**
* **Muhammed Erkam Gökcepınar**
* **Halil İbrahim Kasapoğlu**
* **Mahmut Buğra Mert**
* **Furkan Şenkal**
* **İrem Nur Yıldırım**

## Table of Contents

1. **Executive Summary**
2. **Project Status**
3. **Links**
4. **Challenges Encountered**
5. **Lessons Learned**
6. **Individual Contribution Report**

## Executive Summary

As we continue to develop SemanticFlix, our film-focused social media app, this third milestone report documents our team’s advancements in implementation, testing, and refining our application. This milestone reflects on our teamwork, the tools and processes we utilized, and the lessons learned during this phase. We evaluate the effectiveness of our strategies and pinpoint areas for improvement to ensure continued progress. The report includes detailed contributions from each team member, focusing on the roles they played in the development stages since the last milestone. By detailing these contributions, we aim to showcase the practical application of our skills in a collaborative setting and the lessons we've learned that will influence our approach moving forward.

This report also serves as a comprehensive record of our development journey with SemanticFlix. We present our updated application, which demonstrates key functionalities such as user registration, login, film exploration, and social interactions among users. It also outlines our next steps in enhancing the platform’s capabilities to enrich the user experience and expand our service offerings.

## Project Status

We have completed the following since the last milestone:
- Developed and integrated additional features for both web and mobile platforms.
- Deployed the updated application using Docker.
- Updated and enhanced our UML diagrams to reflect the current state of the application.
- Implemented unit tests and performed extensive testing to ensure the reliability of new features.
- Addressed and resolved several challenges encountered during development.

### Completed Requirements
- User authentication (login/signup, email verification, password reset)
- Film exploration and semantic search functionalities
- User profile management
- Initial social interaction features (comments, likes)
- Frontend and backend integration
- Mobile app development (APK creation and deployment)

### Screenshots and Basic Functionality
![Screenshot 1](link_to_screenshot_1)
![Screenshot 2](link_to_screenshot_2)

### URLs and Links
- GitHub Code Repository: [Repository](https://github.com/bounswe/bounswe2024group2)
- Release Tag: [Group2-Practice-App-Release-v0.2](https://github.com/bounswe/bounswe2024group2/releases/tag/Group2-Practice-App-Release-v0.2)
- Deployed Application: [Deployed Application](http://207.154.242.6:3000/)
- APK File: [APK](link_to_apk)
- Documented API: [Swagger API](link_to_api)
- Final SRS: [SRS Document](link_to_srs)
- Final Design Diagrams: [Design Diagrams](link_to_design_diagrams)
- Project Plan: [Project Plan](link_to_project_plan)
- Meeting Notes: [Meeting Notes](link_to_meeting_notes)
- Instructions for Building and Deploying using Docker: [Quickstart](https://github.com/bounswe/bounswe2024group2/wiki/Quickstart)
- Testing Information: 
  - Username: testuser
  - Password: testpassword
  - Communities: testcommunity

## Challenges Encountered

### Backend
- **Slow Semantic Queries**: Initially, the Wikidata API struggled with the volume of entities, causing slow query responses. We resolved this by integrating QLever, a more efficient SPARQL engine.
- **CORS Settings**: Configuring proper CORS settings for frontend-backend communication was challenging due to modern web browsers' security measures. We resolved most issues, but some persist when using certain networks.
- **SMTP Configuration**: Setting up Google's SMTP server for email verification required obtaining an app password due to Google's security measures.

### DevOps
- **Deployment Platform**: We initially used Digital Ocean's App Platform but switched to a droplet for better control and logging, despite the more complex setup process.

### Frontend
- **Search Bar**: Implementing a debouncing system for the search bar was challenging, so we used a simpler implementation that updates on "enter" keypress.
- **Mock Data**: Accidentally deleted mock reviews in the last push, affecting the presentation.
- **Movie Banners**: Placeholders were used instead of real banners due to time constraints in fetching from IMDB API.

### Mobile
- **Third-Party Library Compatibility**: Ensuring stability and compatibility with the latest React Native versions was challenging.
- **Debugging**: Debugging React Native apps required extra effort compared to traditional web development.
- **Environment Setup**: Initial setup of React Native CLI encountered many user-specific issues, requiring patience and problem-solving.

## Lessons Learned

### Evaluation of Tools
- **VSCode**: Reliable for both frontend and backend development across different operating systems.
- **GitHub Desktop**: Useful for handling branches and commits initially, but switched to terminal after issues with branch deletion.
- **React and React Native**: Provided ease of implementation and extensive resources, despite initial setup challenges for React Native.
- **Django**: Enhanced backend development with its MVC architecture and ORM, supported by clear documentation.
- **Docker**: Crucial for consistent deployment across stages, with Docker Compose simplifying multi-service builds.
- **Digital Ocean**: Provided scalable infrastructure, with benefits from a free starter pack and SSH connectivity.
- **Discord and WhatsApp**: Facilitated team communication and organization, with Discord used for development channels and WhatsApp for urgent messages.

### Evaluation of Processes
- **Pull Requests and Naming**: Improved issue-related naming for branches and maintained reviewer checks for pull requests.
- **Teaming**: Distributed workload evenly and ensured reviewer presence for all work.
- **Meeting Notes**: Maintained thorough documentation with moderators, note-takers, and wiki editors.
- **Issue Tracking**: Enhanced tracking and management of tasks with new issue templates.

## Individual Contribution Report

### Rukiye Aslan
- **Contributions**: 
  - **Pull Requests**
      - Implemented post and like endpoints in the backend([PR1](https://github.com/bounswe/bounswe2024group2/pull/180))
      - Implemented search post functionality([PR2](https://github.com/bounswe/bounswe2024group2/pull/198))
      - Implemented getting posts with usernames([PR3](https://github.com/bounswe/bounswe2024group2/pull/193))
  - **Issues**
      - Implemented Post Endpoints in Backend ([Commit1](https://github.com/bounswe/bounswe2024group2/issues/172))
      - Implemented Like Post Endpoints in Backend ([Commit2](https://github.com/bounswe/bounswe2024group2/issues/172))
      - Implemented Search Post Endpint in Backend([Issue3](https://github.com/bounswe/bounswe2024group2/issues/197))
  - **Wiki Documentation**
      - Personal Wiki Page - [Rukiye Aslan](https://github.com/bounswe/bounswe2024group2/wiki/Rukiye-Aslan)
  - **Descriptions of third-party APIs and the API functions**
      - Post Endpoints:
          - **GET** /post/: Retrieve a list of all posts.
          - **POST** /post/: Create a new post.
          - **GET** /post/search/{search_query}/: Search for posts based on a query.
      - Like Endpoints:
          - **POST** /like/: Add a like.
          - **GET** /like/like-count/{_id}/: Retrieve the like count for a specific post.

  - **Sample API Call Transcripts**:
      - **Create a Post**:
        - **Request**: 
          ```http
          POST /post/
          Content-Type: application/json

          {
            "title": "New Post",
            "content": "This is the content of the new post.",
            "film": "Q123"
          }
          ```
        - **Response**:
          ```http
          HTTP/1.1 201 Created
          Content-Type: application/json

          {
            "_id": "1",
            "title": "New Post",
            "content": "This is the content of the new post.",
            "author": "1",
            "film": "Q123"
            "created_at": "2024-05-17T15:00:00Z",
            "updated_at": "2024-05-17T15:00:00Z"
          }
          ```
   - **Get Like Count for a Post**:
        - **Request**: 
          ```http
          GET /like/like-count/1
          ```
        - **Response**:
          ```http
          HTTP/1.1 200 OK
          Content-Type: application/json

          {
            "post_id": "60c72b2f5f1b2c001f8e4e6f",
            "like_count": 42
          }
          ```
- **Challenges**: 
  - Ensuring proper authentication
  -
### Osman Yasin Baştuğ
- **Contributions**: 
  - Created issue template, planned sequence diagrams, updated user scenarios, developed frontend features, search bar implementation, and milestone report preparation.
  - Developed film details page ([commit](https://github.com/bounswe/bounswe2024group2/commit/83c728c)).
  - Developed post page ([commit](https://github.com/bounswe/bounswe2024group2/commit/8231401)).
  - Implemented search for films ([commit](https://github.com/bounswe/bounswe2024group2/commit/412aa20)).
  - Created the post page ([commit](https://github.com/bounswe/bounswe2024group2/commit/58a3516)).
- **Challenges**: 
  - First-time frontend development, implementing search bar with debouncing system.

### Kamil Deniz Coşkuner
- **Contributions**: 
  - Attended meetings, initialized web development, organized frontend file structure, and reviewed code.
- **Challenges**: 
  - Starting backend server locally for testing.

### Muhammed Erkam Gökcepınar
- **Contributions**: 
  - Class diagrams creation, user scenarios update, mobile app initialization, and semantic search implementation.
- **Challenges**: 
  - Resolving submodule issue in GitHub and creating APK file.

### Halil İbrahim Kasapoğlu
- **Contributions**: 
  - Class diagrams creation, devops setup, backend development, semantic queries integration, and deployment.
  - Added endpoints for director and actor details ([commit](https://github.com/bounswe/bounswe2024group2/commit/fb3d63d)).
  - Added TMDB connection ([commit](https://github.com/bounswe/bounswe2024group2/commit/a396722)).
  - Fixed sparql queries ([commit](https://github.com/bounswe/bounswe2024group2/commit/ecbde96)).
  - Updated token expiration time ([commit](https://github.com/bounswe/bounswe2024group2/commit/21395c4)).
- **Challenges**: 
  - Setting up CORS, integrating QLever for semantic queries, and deployment setup.

### Mahmut Buğra Mert
- **Contributions**: 
  - Sequence diagrams creation, frontend development, project plan update, meeting notes, and demo presentation.
  - Created post page ([commit](https://github.com/bounswe/bounswe2024group2/commit/58a3516)).
  - Added profile page ([commit](https://github.com/bounswe/bounswe2024group2/commit/c927967)).
  - Merged branches and reviewed frontend features ([commit](https://github.com/bounswe/bounswe2024group2/commit/5d43c2e)).
- **Challenges**: 
  - Getting used to React environment and connecting frontend with backend.

### Furkan Şenkal
- **Contributions**: 
  - Mobile app development, user scenarios update, use case diagrams creation, and milestone report preparation.
- **Challenges**: 
  - Setting up React Native CLI and using correct git commands.

### İrem Nur Yıldırım
- **Contributions**: 
  - Use-case diagram creation, backend development, Docker setup, and user scenarios update.
  - Fixed genre, date, IMDB and Rotten Tomatoes ID info ([commit](https://github.com/bounswe/bounswe2024group2/commit/3aad5de)).
  - Updated genre endpoint ([commit](https://github.com/bounswe/bounswe2024group2/commit/6ccf173)).
  - Added director and genre endpoints ([commit](https://github.com/bounswe/bounswe2024group2/commit/c7b658c)).
  - Added poster and rating ([commit](https://github.com/bounswe/bounswe2024group2/commit/d1c36b9)).
  - Merged multiple branches for frontend features ([commit](https://github.com/bounswe/bounswe2024group2/commit/5c7a017)).
- **Challenges**: 
  - Understanding Docker container concepts and connecting containers.

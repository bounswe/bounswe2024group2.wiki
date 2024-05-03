# CMPE352 Group 2 Milestone 1 Report

## Contributors

- **Rukiye Aslan**
- **İrem Nur Yıldırım**
- **Halil İbrahim Kasapoğlu**
- **Buğra Mert**
- **Yasin Baştuğ**
- **Muhammed Erkam Gökçepınar**
- **Deniz Coşkuner**
- **Furkan Şenkal**

## Table of contents

   * 1 Introduction

   * 2 Project Status
   
   * 3 Links

   * 4 Evaluations and Lessons Learned 
      
      * 4.1 Evaluation of Tools
      * 4.2 Evaluation of Processes

   * 5 Challenges Encountered
   
   * 6 Individual Contribution Report

### Executive Summary

## 1 Introduction

As we progress in the development of SemanticFlix, our film-focused social media app, this second milestone report documents our team’s advancements in planning, design, and the initial stages of implementation. This phase has been instrumental in bringing our vision to life, transforming initial concepts into a functional prototype that caters to the needs of film enthusiasts. With both web and mobile platforms taking shape, SemanticFlix is poised to offer unique features such as movie exploration, ratings, discussions, and social interactions among users.

This milestone emphasizes the reflection on our teamwork and the methodologies that have guided our project. We evaluate the effectiveness of the tools and processes we’ve implemented and pinpoint areas for improvement to ensure continued progress. The report includes detailed contributions from each team member, focusing on the specific roles they played in the design and initial implementation stages. By detailing these contributions, we aim to showcase the practical application of our skills in a collaborative setting and the lessons we've learned that will influence our approach moving forward.

Moreover, this report serves as a comprehensive record of our development journey with SemanticFlix. We present our Minimum Viable Product (MVP), which demonstrates key functionalities such as user registration and login. It also outlines our next steps in enhancing the platform’s capabilities to enrich the user experience and expand our service offerings.

## 2 Project Status

We have updated our previous deliverables "User Scenarios, Requirements, Glossary and Project Plan". We have completed our UML diagrams to have a abstract of the process of implementation and to satisfy this milestone's requirements. We have published our first release corresponding the requirements we have written previously. We have developed features for our web and mobile application. Then we deployed our webpage and we created APK for mobile. We released our first version which contains authentication functions like login/signup, verifying emails, front-end for password resetting and semantic searches implemented for recently released films and search bar on the main page. Profile page is also implemented in mobile app. In the main page the functions not implemented in the backend has been featured with mock data in both mobile and webpage. 

## 3 List of Deliverable and Work Links 

| Deliverable/Work                       | Related Link |
| ------------------------- | ------------- | 
| Github Code Repository        | [Repository](https://github.com/bounswe/bounswe2024group2)        |
| Instruction to build Deployed Application       | [Quickstart](https://github.com/bounswe/bounswe2024group2/wiki/Quickstart)        |
| Release Tag    | [Group2-Practice-App-Release-v0.1](https://github.com/bounswe/bounswe2024group2/releases/tag/Group2-Practice-App-Release-v0.1)        |
| Class Diagram        | [Wiki](https://github.com/bounswe/bounswe2024group2/wiki/Class-Diagram)        |
| Sequence Diagram        | [Wiki](https://github.com/bounswe/bounswe2024group2/wiki/Sequence-Diagram)        |
| Use-Case Diagram        | [PDF](https://github.com/bounswe/bounswe2024group2/blob/main/diagrams/USE_CASE_PDF_3004.pdf)        |
| Updated Project Plan (RAM is under deliverables)      | [Wiki](https://github.com/bounswe/bounswe2024group2/wiki/Project-Plan)        |
| Meeting Notes on Practice App (9th)    | [Wiki](https://github.com/bounswe/bounswe2024group2/wiki/9th-Meeting,17.04.2024)        |
| Meeting Notes on Practice App (11th)    | [Wiki](https://github.com/bounswe/bounswe2024group2/wiki/11th-Meeting,25.04.2024)        |
| Meeting Notes on Practice App (12th)    | [Wiki](https://github.com/bounswe/bounswe2024group2/wiki/12th-Meeting,02.05.2024)        |
| Class Diagram        | [Wiki](https://github.com/bounswe/bounswe2024group2/wiki/Class-Diagram)        |
| RAM        | [Wiki](https://github.com/bounswe/bounswe2024group2/wiki/Responsibility-Assignment-Matrix) |
| Milestone 2 Report         | [Wiki](https://github.com/bounswe/bounswe2024group2/wiki/Responsibility-Assignment-Matrix) |

## 4 Lessons Learned

### 4.1 Evaluation of Tools
#### VSCode
VSCode has supported our development across both the front-end and back-end, providing a consistent and reliable environment for writing, testing, and debugging our code. Its cross-platform capability has also been crucial, as our team members use a mix of operating systems.=
#### Github Desktop
Github Desktop was useful at first since it allowed us to handle branches and commits easily but since we were not that familiar using it we deleted main branch at some point and had to reload it from one of the latest branches. This was a frustrating moment hence we used terminal afterwards.
#### React 
Since React is widely used for frontend applications it was easy for us to find examples we can learn and implement from. Also there was lots of tutorials of it. Also packages like NPM helped us utilize hot reloads on local which was again an advantage of using React and JS.
#### React Native
When creating the mobile application, we used React Native. Despite the complicated installation and clean-up process, the language's simplicity, and speed gave us an advantage when writing. One of the things that motivated us to use it was the fact that people who specialize in the mobile side are accustomed to it.
#### Django
For the backend development of our  film app, we used Django, a high-level Python web framework. Django's MVC architecture enhanced code readability and maintainability for our film app. Additionally, Django's built-in ORM facilitated seamless integration with our chosen database management system, MySQL. Finally, its clear documentation provided access to a wealth of tutorials, forums, and third-party packages that has helped us throughout our implementation.
#### Mermaid 
We used Mermaid when writing the use case and class diagrams. The most functional feature for us was that we did not need to download or pay anything to use the site's free live editor, and the editor also allowed us to instantly see the effect of the code we wrote on the diagram.
#### PlantUml
In order to create sequence diagrams we used Plant UML. As programmers it was delightful to only code and not draw anything for our diagram. Also we avoided repetitions and effort loss using it.
#### Docker
Docker has played a crucial role in our deployment strategy, providing a consistent environment for our application across different stages of development and production. Docker Compose tool helped us to build services at the same time and easily. 
#### Digital Ocean 
Digital Ocean has served as our hosting platform, offering scalable and reliable infrastructure to deploy and manage our application in a production environment. There was a 200$ free starter pack we benefited from. It enabled us to connect it with SSH so that we had full control (seeing logs etc.).
#### Discord
We continued to use Discord our weekly meetings and as we defined development teams like frontend, backend and mobile and we opened different channels to communicate and hold records separately. This feature helped us organize the development process.
#### WhatsApp
As before, we used WhatsApp for urgent things and meeting reminders. This helped us prioritize the messages from the WhatsApp group.
### 4.2 Evaluation of Processes
#### Pull-request and naming
We paid attention to have reviewers on each pull-request and have distinct branch names. We will be using a more issue related naming method now on because some branch names lacked descriptiveness.
#### Teaming
For creating diagrams and development of the application we gave importance to always distribute the load evenly and have reviewer for all work. Hence we created teams ensuring these. We will continue distribution of work this way.
#### Notes
We had moderators, note takers and wiki editors for every meeting hence there was a reviewing mechanism inherently and also they were neatly recorded. We will continue this method.
#### Issues
They allowed us to record and review all work we need to do and did. We also created new templates for issues which made issue opening easier and have a more general look. We agree that continuing this procedure will ensure that no work will lack documentation.



## 5 Challenges Encountered

### Backend

#### Slow Semantic Queries
Our domain films have a lot of entities like more than 100k on wikidata. For wikidata api it is hard to handle queries requiring a full scan on films. For example if we want to search a film that matches a given pattern, if there are no match we need to scan all the films. This is a huge bottleneck for us and validates our requirement of response time. Thus we have found a more powerful sparql engine called [QLever](https://qlever.cs.uni-freiburg.de/wikidata) and it worked pefectly for heavy sparql queries. We have decided to use it in our backend alongside with wiki data api which is used in more simple queries like getting film details where we have the film id.

#### Cors Settings
It was hard for us to connect frontend to backend with proper cors settings. 
`TODO more blah blah`

#### SMPT Config ? 
`TODO Rukiyeye sormak lazim, illaki zorluk cikmistir`

### Devops

#### App Platform vs Droplet
We have first tested the app platform for deployment in Digital Ocean. But it was way too simple and lacked proper logs for us to test. Thus we have decided to create a droplet and run our containers there. Droplet worked perfectly but it was much harder to set up than app platform.
Dependent Issues and Deadlines: Our workflow occasionally faced setbacks when certain tasks could not progress as planned due to dependencies on other unresolved issues. To mitigate this, we introduced more rigorous dependency tracking and proactive issue management like deadlines and reviewers. We used GitHub's issue tracking features to link dependent tasks and applied labels to identify and prioritize issues that were blocking others.

### Frontend

### Mobile

## 6 Individual Contribution Report
| Team Member  | Contributions |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| İrem Nur Yıldırım | I have attended our weekly team meetings and other brief huddle's at Discord.First week, I created a [wiki page](https://github.com/bounswe/bounswe2024group2/wiki/İrem-Nur-Yıldırım-,-About) for my personal information and searched for git version control management system, also documented the GitHub repository [ColBERT](https://github.com/bounswe/bounswe2024group2/wiki/ColBERT-Repo-Documentation-%E2%80%90İrem-Nur-Yıldırım).At first three meetings I moved the meeting notes taken by my colleagues to wiki.Other weeks we discussed on the project domain and I searched for domain's capability of being used via Wikidata API.After analysis part, I wrote [5 user scenarios](https://github.com/bounswe/bounswe2024group2/wiki/User-Scenarios) for our project and tried to reflect our idea from different aspects via different characters.Also I installed ProjectLibre and prepared the [Gant Chart](https://github.com/bounswe/bounswe2024group2/blob/main/Group2_Project_Plan.pdf) to document what we have done and what we are planning to do in near future for our project.After adding pod file to our repo, I initiated a project plan wiki page to attach essential planning-management files. | 
| Halil İbrahim Kasapoğlu | I have actively attended all of the weekly meetings and was the notetaker of the meetings [2](https://github.com/bounswe/bounswe2024group2/wiki/2nd-Meeting,21.02.2024) and [5](https://github.com/bounswe/bounswe2024group2/wiki/5th-Meeting,10.03.2024) and reviewed meeting notes [4](https://github.com/bounswe/bounswe2024group2/issues/59). I have created [mockups for mobile](https://github.com/bounswe/bounswe2024group2/wiki/%F0%9F%92%BB-Mockups#mobile-mockups) and reviewed the web mockups created by Rukiye. I have written the [non functional requirements](https://github.com/bounswe/bounswe2024group2/wiki/Requirements#2-non-functional-requirements) and reviewed the system requirements section. I have created three [issue templates](https://github.com/bounswe/bounswe2024group2/tree/main/.github/ISSUE_TEMPLATE) for our project, those issues created by are listed with the label issue template on issues section. I have also documented a [YAML template guideline](https://github.com/bounswe/bounswe2024group2/wiki/YAML-Issue-Template-Configs) on adding a new issue template on the repo. I have researched semantic web and analyzed & proposed [food and nutritions domain](https://github.com/bounswe/bounswe2024group2/wiki/Domain-Analysis#foods-and-nutrition) those notes are documented on the wiki by Furkan. I have created my own [personal information wiki page](https://github.com/bounswe/bounswe2024group2/wiki/Halil-%C4%B0brahim-Kasapo%C4%9Flu) and documented my research on [Godot](https://github.com/bounswe/bounswe2024group2/wiki/Godot-Repository-(Halil-%C4%B0brahim-Kasapo%C4%9Flu)) repository. I have designed an [application icon and banner](https://github.com/bounswe/bounswe2024group2?tab=readme-ov-file#semanticflix---2024-cmpe352-group-2) for wiki & readme. Documented the initial version of the communication plan and designed and initial sidebar. I have [reviewed past issues](https://github.com/bounswe/bounswe2024group2/issues/79) before milestone to check possible flaws like broken links. I also took part as the communicator of the project. For a more detailed view of contributions check out [weekly contribution details](https://github.com/bounswe/bounswe2024group2/wiki/Halil-%C4%B0brahim-Kasapo%C4%9Flu#-contributions) at personal page. | 
| ------------- | ------------------------------- | 
| Furkan Şenkal | I have attended all the meetings that we held and tried to participate to all discussions done and tried to be a helpful teammate to my team. In first week, I created [my personal wiki page](https://github.com/bounswe/bounswe2024group2/wiki/Furkan-Şenkal), created new issue labels and organized them with Erkam ([issue #15](https://github.com/bounswe/bounswe2024group2/issues/15)), and documented the [Rust repository](https://github.com/bounswe/bounswe2024group2/wiki/Rust-Repository-Document-(Furkan-Şenkal)) to wiki. In second week, I studied git as a version management system ([ issue #29](https://github.com/bounswe/bounswe2024group2/issues/29)) and reviewed the first issue template ([issue #26](https://github.com/bounswe/bounswe2024group2/issues/26)) of our repository. In third week, I did researches on Wikidata, Linked Data, SPARQL semantic queries, Wikidata API ([issue #49](https://github.com/bounswe/bounswe2024group2/issues/49)) and created a [wiki page](https://github.com/bounswe/bounswe2024group2/wiki/Wikidata,-Linked-Data,-SPARQL-semantic-queries,-and-Wikidata-API) for them using my teammates research notes. In fourth week, I did a research on domain analysis for Films subject, added [4th meeting notes](https://github.com/bounswe/bounswe2024group2/wiki/4th-Meeting,07.03.2024) to wiki, reviewed the [project plan](https://github.com/bounswe/bounswe2024group2/wiki/Project-Plan), and created a [wiki page for domain analysis](https://github.com/bounswe/bounswe2024group2/wiki/Domain-Analysis). In last week, I reviewed all the meeting notes and updated them([issue #73](https://github.com/bounswe/bounswe2024group2/issues/73)), also reviewed the issue revisions done by Halil ([issue #79](https://github.com/bounswe/bounswe2024group2/issues/79)), and finally, created this milestone 1 report with Yasin. | 
| Mahmut Buğra Mert | I attended to all meetings and tried to follow all discussions and contribute them. I attended weekly PSs. I informed my team members about the contents of PSs when I was the only attendee of the PS from my team. I created the first draft of wiki main page. Then, I made the final form of the wiki main page. I researched the repository LWM and documented my thoughts about it. I researched Git and watched the video about Git mentioned in the lesson. I created my personal page and entered my personal informations. I researched LinkedData and sent my research to Furkan to upload it to the wiki. I added a few things to Project Plan page such as links. | 
| Muhammed Erkam Gökcepınar | I have attended the weekly and sometimes additional meetings and tried to be open minded and collaborative with my team members. Also, I took the meeting notes 4. I have created my wiki page and researched [React Native repo](https://github.com/bounswe/bounswe2024group2/wiki/React%E2%80%90Native-Repository-Document-(M.Erkam-G%C3%B6kcep%C4%B1nar)) We organized the issue labels with @furkansenkal. The project part of the github is researched and a new project for our team is created. I learned and experienced the Sparql queries and Wikidata with my teammates, and I documented [Sparql](https://github.com/bounswe/bounswe2024group2/wiki/Wikidata,-Linked-Data,-SPARQL-semantic-queries,-and-Wikidata-API) in our wiki page. In order to choose our domain suitable to aim of using Wikidata, I made a research about possible domains, chose to do a [travel platform](https://github.com/bounswe/bounswe2024group2/wiki/Domain-Analysis) and documented it. For our project requirments, I met with my teammates(Halil and Rukiye) and discussed the what properties our film platform should have. Then, we wrote requirements and documented [them](https://github.com/bounswe/bounswe2024group2/wiki/Requirements). Besides those, I updated some wiki pages, readme file and project board. | 
| Osman Yasin Baştuğ | I have attended all of the meetings and took the notes on the 3rd one. I have researched PRAM and [documented](https://github.com/bounswe/bounswe2024group2/wiki/PRAW-Documentation) it. I have brought up discussions like Issue Formats. I have studied git to comprehend the workflow well. I have researched SPARQL and Wikidata to be able to work with semantic queries for our Semanticflix domain and I tried various queries to gather some data to discuss the feasibility of Archeological Sites domain. I have updated [RAM](https://github.com/bounswe/bounswe2024group2/wiki/Responsibility-Assignment-Matrix) by filling all the closed issues according to individual contribution. I developed [Elicitation Questions](https://github.com/bounswe/bounswe2024group2/wiki/Elicitation-Questions) for domain requirements to address possible discussions and decisions to be made in the flow of development of the project. Finally I prepared Milestone Report 1 with Furkan.| 
|Rukiye Aslan| I attended and actively contributed all the meetings and took the meeting notes for the 1st and 6th meetings. I also created a [wiki](https://github.com/bounswe/bounswe2024group2/issues/4) page for myself where I introduced myself, expressed my skills and contact details. I documented the Pydantic repository on [wiki](https://github.com/bounswe/bounswe2024group2/issues/14), as it had good issue templates and practices that we could utilize as a team. I studied [git](https://github.com/bounswe/bounswe2024group2/issues/25) as a version managament system and tried to use some of the practices that I learned on our repository. I did a research on Github Projects and [created](https://github.com/bounswe/bounswe2024group2/issues/30) the project board for our github repository. I also did a [research](https://github.com/bounswe/bounswe2024group2/issues/41) on Wikidata, Linked Data, SPARQL and [documented](https://github.com/bounswe/bounswe2024group2/issues/44) my research on Wikidata to be displayed on wiki. I did a research on domain selection which involved experimenting with some queries on Wikidata to check if a domain has enough data to be selected or not. I worked on [requirements elicitation](https://github.com/bounswe/bounswe2024group2/issues/75) with my teammates. Joined the extra meetings to write the requirements and [documented](https://github.com/bounswe/bounswe2024group2/issues/66) the User requirements on wiki. Also, our communication plan needed to be updated with the information about our extra meetings other than the weekly regular one. So, I [updated](https://github.com/bounswe/bounswe2024group2/issues/58) the communication plan. Finally, I learned mockup design on Figma and created the [web mockups](https://github.com/bounswe/bounswe2024group2/issues/71) for our project. |

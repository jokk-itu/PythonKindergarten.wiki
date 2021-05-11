# Table of contents
* [The last weeks](#The-last-weeks)
* [Week 10](#Week-10)
* [Week 9 and Easter break](#Week-9-and-Easter-break)
* [Week 8](#Week-8)
* [Week 7](#Week-7)
* [Week 6](#Week-6)
* [Week 5](#Week-5)
* [Week 4](#Week-4)
* [Week 3](#Week-3)
* [Week 2](#Week-2)
* [Week 1](#Week-1)

***

# The last weeks
## 📝Summary of this week
The main focus these last few weeks has been to fix issues related to the addition of Docker Swarm, as well as finalizing the migration from Travis to Github Action. We have also added one more analysis tool (CodeQl).

## 🔍Main focus
* Fixing issues related to Docker Swarm
* Finalizing migration to Github Action
* Adding one more analysis tool

## ✔ Changelog from last release
**Too long to add**

***

# Week 10
## 📝Summary of this week
The main focus of this week has been to implement the Docker Swarm and make it work. We had some issues with latest, which is now resolved. There were luckily no lost requests. We have also worked on getting codecoverage on sonarcloud, as well as migrating from Travis to Github Actions.

## 🔍Main focus
- Docker Swarm
- Getting codecoverage on sonarcloud
- Migrating from Travis to Github Actions.

## ✔ Changelog from last release
* Create an initial CI for releases
* Add internal ip address of production server
* Fix issues in Latest
* Add log information
* Fixed issues with Latest

## 📷 Screenshots
Nothing new to show

***

# Week 9 and Easter break
## 📝Summary of this week
During week 9 and the Easter break we have mainly focused on maintenance as well as logging. We now have a working logging setup (which also deletes logs after a while). We have also added license to our project (we choose Apache due to little to none limits it gives us). There have also been some work to the pipeline regarding tests, but this is not done yet. We also had some down periods during these times, so we have worked to fix this. We have also started looking into Docker Swarms.

## 🔍Main focus
- Maintenance
- Logging
- Testing in pipeline

## ✔ Changelog from last release
Add grafana dasboard as json file in grafana directory
Edit prometheus.yml to support prometheus:9090 endpoint
Edit TravisFile to support new user on Digitalocean
Re-enable ES logging
Add License for project
Update READ.ME

## 📷 Screenshots
Nothing new to show

***

# Week 8
## 📝Summary of this week
The main focus this week has been to implement logging and get Kibana up and running, which we successfully did. We did also implement ability to send direct messages between users, however there is currently no message persistence. We did also add a search bar, so that users of MiniTwit now are able to search for users form the front end.

## 🔍Main focus
* Implementing direct messages
* Implementing logging

## ✔ Changelog from last release
* Added postmortem for bug placement
* Added SLA
* Fix error message Unauthorized in UserTime view
* Changes to the Travis pipeline
* Add docker-compose file for database server
* Added basic chat functionality
* Bufixes
* Added ability to search for user
* Add Microsoft.Logging injection
* Add MQTT chat client over WS to support Blazor limitations
* Add private user chat using RabbitMQ

## 📷 Screenshots
![image](https://user-images.githubusercontent.com/20386318/112770016-c5ff5700-9024-11eb-9aaf-5cb5472c7d54.png)
![image](https://user-images.githubusercontent.com/20386318/112770037-e0d1cb80-9024-11eb-8734-73a725420a69.png)
![image](https://user-images.githubusercontent.com/20386318/112770051-f1824180-9024-11eb-9a5f-e14b7e7e9052.png)

***

# Week 7
## 📝Summary of this week
This week, the main focus has been to do improvements to our pipeline. We have implemented automatic release, as well as code check and refactoring with Sonnarscanner and Roslynator. However, there are still some work that need to be done on Roslynator, and it is therefore disabled for now. We have also implemented some small changes to front end and a flag tool/profanity filter.

## 🔍Main focus
- Improvements to the Travis pipeline
- Front end fixes and profanity filter

## ✔ Changelog from last release
- Implemented follows count
- Bug fixes
- Implemented follows count in front end
- Implemented followscount in backend
- Fix typo in API test script.
- Add script for calculating the average response time on API.
- Added flag tool/profanity filter
- Finished profanity filter with tests
- Folder restructuring
- Change directory for Templates into python_minitwit
- Add depenency file as text
- Add better folder structure.
- Add analyzers in ruleset file
- Added sonar_login
- Fix typo in travis.yml
- Add roslynator as static code check
- Deleted the scripts and css for UiKit in index.html
- Added new bootstrap alerts, removed uikit, fixed footer


## 📷 Screenshots
![image](https://user-images.githubusercontent.com/20386318/111922526-9687a200-8a9a-11eb-8f8a-14f95d6a4a7a.png)
![image](https://user-images.githubusercontent.com/20386318/111922531-a4d5be00-8a9a-11eb-9c56-b38abbde2316.png)

***

# Week 6
## 📝Summary of this week
This week, the main focus has been to add the monitoring tools for our system. This can be accessed from the link added to the misc. We have also have had some focus on improving the front-end user experience of our MiniTwit application. This has resulted in a new authentication method using cookies, as well as a redesign.

## 🔍Main focus
- Implementing monitoring
- Improving front-end experience

## ✔ Changelog from last release
- Add authentication and authorization to Startup.cs 68d9405
- Add logout and login endpoints using CookieAuthentication e1cbebe
- Add Error.razor 72498ce
- Add CustomAuthenticationStateProvider.cs to use AuthorizeView a2cb826
- Authorization and Authentication using Cookies works dbd215d
- MyTimeLine and UserTimeLine works with the new LoginSystem efe78ad
- Remove NagivateManager and Notifications in Views 5e6ad38
- Added new main design 16fe7eb
- Apply new design to messages/public timeline 69b7662
- Adapt register/login to the new design language 5331709
- Implement new design on my timeline cc01c2a
- Bugfixes 0008649
- Add new design to User timeline 5ae8c65

## 📷 Screenshots
![image](https://user-images.githubusercontent.com/20386318/111085082-0d122600-8516-11eb-84bb-5e1c0c781416.png)
![image](https://user-images.githubusercontent.com/20386318/111085090-156a6100-8516-11eb-8f8a-4be37df1f45c.png)
![image](https://user-images.githubusercontent.com/20386318/111085095-1c916f00-8516-11eb-9cc3-3694af4329d2.png)
![image](https://user-images.githubusercontent.com/20386318/111085106-27e49a80-8516-11eb-96a0-6ca1f5bb4b50.png)
![image](https://user-images.githubusercontent.com/20386318/111085114-2dda7b80-8516-11eb-8087-05b43486c144.png)

***

# Week 5
## 📝Summary of this week
This week, the main focus has been to implement a new database solution, as well as a making the deployment of the system automatic. We have also had focus on improving front end, with implementing login, add missing functionality to the timeline and so on. We also have worked on other fixes to ensure everything working with the API

## 🔍Main focus
- Working on the Travis pipeline and automatic deployment
- Fixes to ensure API working
- Front-end improvements

## ✔ Changelog
- Fixed pipeline
- Fixed issues in API
- Changed database
- Fixed statuscodes
- Made changes to latest
- Added API IP whitelisting
- Added ability to follow from front-end
- Added limitation to amount of messages displayed in front-end
- Improvements to "my timeline"

## 📷 Screenshots
![image](https://user-images.githubusercontent.com/20386318/110288388-37c91f80-7fe8-11eb-8ead-58ba80d1b3cd.png)
![image](https://user-images.githubusercontent.com/20386318/110288414-40215a80-7fe8-11eb-83b2-d22957c405f5.png)
![image](https://user-images.githubusercontent.com/20386318/110288476-5af3cf00-7fe8-11eb-9fff-8f80bb09e933.png)
![image](https://user-images.githubusercontent.com/20386318/110288538-76f77080-7fe8-11eb-8b30-6dfde224a063.png)

***

# Week 4
## 📝Summary of this week
This week, the main focus has been to try to implement a Travis pipeline. However, after many hours with work, we did not succeed, and have decided to work more on this next week. This release do contain an attempt to make it work, and it was as close as we got during this week. The Travis pipeline builds fine, but is not able to deploy. There has also been some small additions to the front-end.

## 🔍Main focus
- Working on the Travis pipeline

## ✔ Changelog
- Implemented a Travis file
- Added dockerfile
- Adapted our Vagrant file to our new pipeline
- Fixed bug with messages not showing in front-end
- Added possibility to post messages from "my timeline"
- Fixed bug where it was not possible to sign up for a user from front-end

## 📷 Screenshots
![image](https://user-images.githubusercontent.com/20386318/109433088-d49b2400-7a0e-11eb-8867-b186c029f1b5.png)
![image](https://user-images.githubusercontent.com/20386318/109433096-dfee4f80-7a0e-11eb-95a7-ce23fa4f9f82.png)

***

# Week 3
## 📝Summary of this week
This week, the main focus has been to implement the EntityFramework to the API, as well as creating a dependency graph. [The dependency graph can be found here](https://github.com/jokk-itu/PythonKindergarten/blob/master/MiniTwit-deps.png). We also tested the new API to the test given in class, and deployed it to a [server](https://206.81.16.21:5001/). It was also spent some time adjusting our API to the simulation endpoints. There has also been some minor changes to the front-end, however this was not a high priority this week.

## 🔍Main focus
- Implementing the EntityFramework
- Log dependencies and create a dependency graph
- Deploying and adjusting to the simulator endpoints

## ✔ Changelog
- Implemented the Entity Framework
- Changed endpoints in API to fit with simulation
- Added Vagrantfile and deployed for the first time
- [Created a dependencies graph](https://github.com/jokk-itu/PythonKindergarten/blob/master/MiniTwit-deps.png)
- Changes on timeline (user information)

## 📷 Screenshots
**Public timeline**
![image](https://user-images.githubusercontent.com/20386318/108675557-40e5c700-74e7-11eb-8281-12d2f37117da.png)

**Login**
![image](https://user-images.githubusercontent.com/20386318/108636512-f8e28800-7485-11eb-8f2c-de8ea45d3db7.png)

**Register** 
![image](https://user-images.githubusercontent.com/20386318/108636436-78238c00-7485-11eb-8c93-d11741869bd7.png)


***

# Week 2
## 📝Summary of this week
For this release, the MiniTwit-application has been refactored into a C# application. We have created a backend with a API living up to the specs given during class, as well as a front-end where some functionality have been implemented. We have also discussed and written a contribute.md file, which contains information about how we as a group and others will contribute to the project.

## 🔍Main focus
- Refactoring the old application into a semi-working C# application.
- Discussing and writing a contribute.md file

## ✔ Changelog
- Adding a .gitignore
- Creating a API
- Adding a controller and a repository
- Implementing the different timeline-views, depending on the pagepath
- Added page for login/register
- Implemented the old CSS
- Made messages from the API visible in the View
- Added method for getting the link to display the users Gravatar-profilepicture

***

# Week 1
- Released the minitwit project for python3

# Design and Planning

## Document Revision History
```
Rev. 1.0 2021-10-30 - Initial version
Rev. 1.1 2021-11-04 - Remove match_id field in Report Model
Rev. 1.2 2021-11-10 - Add tag info
Rev. 1.3 2021-11-24 - Update model diagram
Rev. 1.4 2021-11-26 - Update UI design, system architecture, backend dependency, axios design
```

## System Architecture
<img width="617" alt="스크린샷 2021-11-26 오후 1 33 37" src="https://user-images.githubusercontent.com/55074514/143527372-e2c13385-d10f-47ca-8872-557a8340df72.png">
<img width="617" alt="스크린샷 2021-10-28 오후 8 06 19" src="https://user-images.githubusercontent.com/55074550/139251704-2313b5d5-914f-4180-8618-5051b7bdaa57.jpeg">

- Frontend
    - Frontend Library: React.js
    - State Management Tool: Redux
- Backend
    - Backend Framework: Django
    - Database: Mysql

***
# Backend 
## Model
<img width="650" alt="스크린샷 2021-11-24 오전 9 03 43" src="https://user-images.githubusercontent.com/55074514/143147891-b00a4fbe-5432-434b-8023-31173eee94ce.png">

Above image describes a relation schema diagram for Django models of this service. It also shows the fields of each model. Each arrow indicates foreign key constraints and its relationship between two models.

## **[API Document](https://github.com/swsnu/swpp2021-team3/wiki/API-Document)**
### Riot API
We will use Riot Games Official Api([document](https://developer.riotgames.com/apis)) to get in-game data such as summoners and matches.

We are going to use **MATCH-V5** api to get matches data : 
- `GET /lol/match/v5/matches/{matchId}`
- `GET /lol/match/v5/matches/by-puuid/{puuid}/ids`

We are going to use **SUMMONER-V4** api to get summoner data :
- `GET /lol/summoner/v4/summoners/by-name/{summonerName}`

We are going to use **LEAGUE-V4** api to get summoner's detailed information data:
- `GET /lol/league/v4/entries/by-summoner/{encryptedSummonerId}`

### API Table
We can see the detailed information (ex.request and response) in this [page](https://github.com/swsnu/swpp2021-team3/wiki/API-Document).
|Description|API endpoint|GET|POST|PUT|DELETE|
|:---:|:---:|:---:|:---:|:---:|:---:|
|Description|API endpoint|GET|POST|PUT|DELETE|
|:---:|:---:|:---:|:---:|:---:|:---:|
|[sign up](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#1-signup-apisignup)|`/api/signup/`||O|||
|[login](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#2-login--apilogin)|`/api/login/`||O|||
|[logout](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#3-logout--apilogout)|`/api/logout/`||O|||
|[find id](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#4-find-id--apiforgotid)|`/api/forgot/id/`||O|||
|[find password](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#5-find-password--apiforgotpassword)|`/api/forgot/password/`||O|||
|[change password](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#5-find-password--apiforgotpassword)|`/api/change/password/`|||O||
|[my page](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#6-my-page--apimemypage)|`/api/mypage/`|O||||
|[my reports](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#7-my-reports--apimereports)|`/api/my/reports/`|O||||
|[my received reports](https://github.com/swsnu/swpp2021-team3/wiki/API-Document/_edit#15-my-received-reports--apimyreceived_reports)|`/api/my/received_reports/`|O||||
|[report delete](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#8-report-delete--apireportsid)|`/api/reports/:id/`||||O|
|[search](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#9-search-post--apisearchtype-summoners)|`/api/search/?summoners={}`|O||||
|[statistics](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#13-statistics---apistatistics)|`/api/home/`|O||||
|[report match authentication](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#10-report-authentication--apireportsauth)|`/api/reports/auth/`|O|O|||
|[report](https://github.com/swsnu/swpp2021-team3/wiki/API-Document#11-report---apireport)|`/api/reports/`||O|||
|[update summoner name]()|`/api/update/summoner/`|||O||
|[apology](https://github.com/swsnu/swpp2021-team3/wiki/API-Document/_edit#15-apology--apireportsreport_idapology)|`/api/apology/`|O|O|O||

## Backend Dependency
<img width="580" alt="스크린샷 2021-11-26 오후 1 32 48" src="https://user-images.githubusercontent.com/55074514/143527368-1dc621da-1b34-490d-b42b-2f461701bcd1.png">

***
# Frontend 
## UI Requirements
![wireframe-swpp-3](https://user-images.githubusercontent.com/23206392/139385113-ee9189f7-a3c5-4823-ba4f-fa353a48930b.jpg)

## UI Design
![final](https://user-images.githubusercontent.com/23206392/143526671-d04c6b02-563c-4c2e-8ff7-dab2094984fa.png)

## Front Components
### Pages
<img width="1134" alt="Screen Shot 2021-10-29 at 3 32 18 PM" src="https://user-images.githubusercontent.com/23206392/139387153-e9e376c4-1582-4c31-baaa-91f4a97d55fa.png">

### Components
<img width="1181" alt="Screen Shot 2021-10-29 at 3 31 50 PM" src="https://user-images.githubusercontent.com/23206392/139387082-52888625-cc03-41bc-85bb-212af804f145.png">

### Frontend Description
All pages excluding _[Authorization Related]_ pages described below include Header which includes logo image and text of Gaejosim, `My Page` button and `Login` out button by default.

_[Authorization Related]_
1. Login Page
* Let a user login with his/her own account.
* If the user clicks the `Sign up` button, redirect to the Sign Up Page.
* If the user clicks the `Find User Info` button, redirects to the Find User Info Page.
* If the user writes down ‘ID’ and ‘Password’ inputs and then clicks `Login` button, then it checks authentication with user inputs.

2. Sign Up Page
* Let user create new account.
* Only if the user agrees with terms and services of this webpage, user can create new account.
* If the user fills following inputs appropriately and clicks `Sign up` button, redirect to the Login Page.

3. Find User Info Page
* Let user find userID information with his/her own email
* Let user find userPassword with his/her own email and userID
* If the user clicks the `Find ID` button, and inputs his/her email then server sends email to the user with corresponding userID.
* If the user clicks the `Find Password` button, and inputs his/her email and userID then server sends email to the user with corresponding user password.

_[Search Related]_

4. Search Page
* User can search without login.
* Let user search other LOL users by writing down summonerID and clicking `Search` button on the searchBar. \<SearchBar/>

5. Single Search Result Page
* Let user search other LOL users by writing down summonerID and clicking `Search` button on the searchBar. \<SearchBar/>
* Show summoner information that the user searched for. Summoner information contains 'summonerName', 'tier', 'mannerPoint', \<TagView/> and 'recentGameHistory'. \<CommonSearch/>

6. Multi Search Result Page
* Let user search other LOL users by writing down summonerID and clicking `Search` button on the searchBar. \<SearchBar/>
* Show all summoners' information the user searched for. \<MultiSearch/>

_[Report Related]_

7. Report Authentication Page
* Let user write down or select other summoner who want to report.
* If user choose one of the summoners name from the dropdown, then it automatically authenticated.
* If user write down summonerID by himself/herself then user have to click `Authentication` button.
* When authenticated, then user can clicks `Next` Button, redirects to Report Page.

8. Report Page
* Let user evaluate selected summoner's manner point.
* Let user pick tags that describe selected summoner's behavior. \<Tags/>
(tags example - #abusing #dodging #intentionally_ruining_the_game #cursing #throwing)
* Let user write down comments in detail only if user wants.
* If user clicks `Submit` button, save report to server and redirects to My Page.
* If user clicks `Cancel` button, redirects to Search Page.

9. My Page
* Only login user can access My Page.
* Show all user related information such as 'summonerName', 'email', 'userName', 'MannerPoint'. \<UserInfo/>
* Show all reports the user wrote. \<ReportList/>
* Let user delete written reports by clicking `Delete` button.
* If user clicks `Detail` button, redirects to My Reports Page.

10. My Reports Page
* Show all reports that user wrote. \<ReportList/>
* Let user delete written reports by clicking `Delete` button.


### States of Reducer
|Reducer|State|Description|
|:-----:|:-----:|:-----:|
|User|user|Contains user information|
|Report|receivedReports|arrays of all recieved reports @ My Page
||writtingReport|currently writing report @ Report Page
|MannerPoint|initialMannerPoint|MannerPoint not evaluated by anyone @ Single Search Page, Multi Search Page|
||AccumulatedMannerPoint|Manner Point value @Single Search Result Page, Multi Search Page|


### Actions of Reducer
| Reducer | Action | Function |
| :------------- |:-------------:|:-------------:|
| User | login({id, password}) |Send id/password, and receive current user profile|
| | logout() |Logout current user|
||createUser({ id, email, summonerID, password, passwordCheck})|Post information(id, email, summoner, password) of a new registered user to backend DB
||checkPassword({password, passwordCheck})|Check identity of 'password' and 'passwordCheck'
||findUserID(email)|Check if the email of the user exists in backend DB, and if exists, fetch the corresponding user with email
||findUserPassword({email, id})|Check the existence of user matching with given email and id, if exists, fetch the corresponding user
|Report|getReports()|get a report list
||createReport()|Create a report
||deleteReport()|Delete selected report
||cancelReport()|Cancel submission of a report
|MannerPoint|evaluateMannerPoint()|Set a manner point value by clicking some point of a graph

### Axios Design
<img width="680" alt="스크린샷 2021-11-26 오후 1 28 07" src="https://user-images.githubusercontent.com/55074514/143527363-ad3da71d-7c32-44c8-8b1c-93e15d3d82fc.png">

# Implementation Plan
## Feature-task difficulties & sprint
|Page|Feature|Tasks|Priority|Time(days)|Sprint|Assignees|etc|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|User|sign up|`POST` signup|medium|1|3|미승||
|||Render `Signup` Page|medium|1|4|우진||
|||Redirect to `Login` Page|medium|1|4|우진||
||Login|`POST` login|medium|1|3|윤수||
|||Render `Login` Page|medium|1|4|우진||
|||Redirect to `Search` page|medium|1|4|우진||
||Find user info|Find user Id|medium|1|3|미승||
|||Render Find User Info Page|medium|1|4|우진||
|||SMTP setting|hard|1|3|미승||
|||Find user password|medium|1|3|미승||
|||Change user password|medium|1|3|미승||
|||Redirect to `Login` page|medium|1|4|우진||
||MyPage|Get User Info|medium|1|4|미승||
|||Get my reports|medium|1|4|미승||
|||Render `MyPage` Page|medium|1|4|은채||
|Search|Single search result|Get Summoner Info|medium|3|4|미승||
|||Get User Recent Match Logs|hard|3|4|미승||
|||Logs Pagination|hard|3|4|미승||
|||Get Summoner Manner Info|medium|3|4|미승||
|||Render `Single Search` Page|medium|3|4|은채||
||Multi search result|Get Each User's User Info|high|2|4|윤수||
|||Get Each User's match logs|high|2|4|윤수||
|||Get Each User's Manner Info|high|2|4|윤수||
|||Render `Multi Search` Page|high|2|3|은채||
|Report|Make a report|`POST`report|high|2|3|윤수||
|||Update Manner Statistics|high|2|3|윤수||
|||Redirect to `My Report` Page|high|2|4|은채||
|||Render `Report` Page|medium|1|4|은채||
||report match authentication|Get Recent Team players|medium|1|3|미승||
|||Autenticate the report|medium|1|3|미승||
|||Render `Report Authentication` Page|medium|1|3|우진||
|||Redirect to `Report` Page|high|2|3|우진||
||my reports|Get My Report|medium|1|4|윤수||
|||My Report Logs Pagination|medium|1|4|윤수||
|||Render `My Reports` Page|medium|1|4|은채||
|||UX Design and CSS|medium|20|3,4|우진||

## Testing Plan
### Unit Test
We force every commit to pass the unit test and to accomplish over 90% coverage.
- Django: Python unit test
- React: Jest, Enzyme

### Functional Test
All APIs should be tested completely.
- Django: Python unit test
- React: Jest, Enzyme

**Functional Test will be performed at Sprint 4**

### Acceptance & Integrity Testing
- Integrity Test: Travis CI
- Acceptance Test: Cucumber

### Tag info
```
언행 : [과격한 언행] [비속어 사용]
게임 폭파 : [고의성 게임 던짐] [탈주/닷지] 
게임 전 : [대리 게임] [픽 상황 갑질]
게임 중 : [cs 스틸] [팀킬]
기타 : [정치] [라인 거부]
```

**Acceptance & Integrity Test will be performed at Sprint 5**
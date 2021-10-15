# Team 3

## Document Revision History
```
2021-10-16 [v1.0] initial version
```

## Backgrounds
Globally League of Legend(i.e. LOL), one of the multiplayer online battle games, is still popular. In LOL, users split into two teams and destroy the opposite team’s base to win. When a user participates in a match, the LoL system automatically allocates teams. Players have no choice but to team up with strangers, there is always a possibility of forming a team with trolls. Trolls, who post inflammatory and digressive messages or disturb gaming intentionally, not only lead the team to defeat, but also ruin all other team users’ in-game experience badly. To defeat the enemy, all five players should cooperate with each other by taking different champions and roles. Therefore it is very important to find out if there are any trolls, who are not cooperative, in the same team before the game. 

Nowadays, most of the LoL users search their team members on the game log search site like op.gg, fow.kr, while they are waiting for the match to start. These search engines offer statistical data such as continuous winning rate, main champions and main roles, which might be useful sources for user to assume whether teammates are trolls or not. However, Information from these sites are insufficient to figure out troll teammates. Since the sites only contain game logs returned by Riot’s api, they cannot offer any direct factors to judge trolls, such as using violent words, intentionally ruining the game or fleeing the game. 

Moreover, the current report system on LoL cannot satisfy users at all. Report on trolls frequently ignored and punishment on reported users are not enough. 


## Project Abstract
Troll Detector is a search and reporting platform of ill-mannered game players. Troll Detector can solve current situations by authentication-based reporting and user report-based Troll search engine. 

Upon successful sign in, user will be able to report troll teammates. User can only write comments on team members who actually played recently in the same team. By authentication process, comparing to the user's match history of data from Riot api, Troll Detector could prevent intentional abuse and improve reliability of the Troll search result. If authenticated, user can grade teammate’s ‘Manner Point’(i.e. MP) and choose tags that could describe the manner of the teammate. Player with the inappropriate manner could receive lower MP with related tags such as #Cursing #Throwing. If there is more to report, users can write down the optional text field in their real words like “This player cursed my parents with extremely bad words.” This MP and tags data will be shown as the search result and act as a direct source to determine whether the searched player is a troll or not.

Without logging in, any person can use a search engine freely. Troll Detector offers two search modes - Single search and Multi Search. In most cases, LoL players can use our search engine while they meet new team members in game. Multi Search mode will display the search result of all five team members with proper parsing process on a copy-and-pasted game entry message, while single search only shows the result matched with input summoner ID. Similar to other search engines, we will display searched player’s game history data related to assumption of trolls, but in a better visualization way. Unlike other conventional searches, our results also contain MP and tags, which could directly backup user’s decision on troll teammates. By searching teammates on our search engine, users can make a proper decision whether to play a match with current teammates or try to meet other teammates.   
   
Overall, LoL players could avoid trolls by using a search engine on Troll Detector and could report trolls who present them the uncomfortable game experience. By collecting user reports based on the authentication process we can provide qualitative data in the form of MP and tags. Combination of quantitative player’s history game log with other players comments, our user can overcome previous limitations of current trolling prevention actions by our service. Furthermore, once this service is well established a cleaner game culture can be created.  
TODO: reduce about 200 words

## Key Terms
There are some key terms used in LoL and our service.
|En|Ko|Description|
|:---:|:---:|:---|
|summoner|소환사|Real League of Legends user who plays the game.|
|champion|챔피언|Game characters played by summoners.|
|position|포지션|5 parts of each team. Each position takes charge of each part of the map. There are Top Laner, Jungler, Mid Laner, Bot Laner, and Support.|
|tier|티어|The hierarchy of the score of the summoner that fluctuates with each victory/defeat.|
|queue|큐|Waiting until 10 summoners for each position with the similar tier gather.|
|single-search|단일검색|Search for the information of one summoner.|
|multi-search|멀티검색|Search for the information of the 4 summoners who become on the same team.|
|match|매치|Becoming a team with other summoners|
|troll|트롤|Ill-mannered game player who post inflammatory and digressive messages or disturb gaming intentionally|
|report|신고|Report a troll summoner with valid reasons.|
|MP|매너 포인트|The points indicating summoner's manner. It fluctuates with reports and manner points that the summoner receives.|
|tags|태그|Keywords that identify each troll's ill-mannered action.|
|match log|매치 기록|The logs of the history of a summoner's recent matches|
|authentication|인증|Matching process whether user reported summoner actually played game with user in the same team.|

## Customer
* Any LOL players who are curious whether they have trolls as their teammates
* Any LOL players who have suffered from trolls and want to report trolls
* Any LOL players who have witnessed trolls and want to report trolls
* Any LOL players want to examine their own report history for self-check


## Competitive Landsacpe
| |Search results of summoner's game log|MultiSearch|Report trolls|Authentication|Search result of trolls|well-visualized of search data|one-to-one matching summonerID and user|Ad-free| 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|op.gg|O|O|X|X|X|X|X|X|
|poro.gg|O|O|X|X|X|△|X|X|
|fow.kr|O|O|X|X|X|△|X|X|
|uemy.cc|O|O|O|△|O|△|X|X|
|TrollDetector|O|O|O|O|O|O|O|O|

Three Major Strengths of Troll Detector:
(1) Authentication-based reporting
(2) User-report-based search engine
(3) User-friendly Interface 

## User Interface Requirements
![[url=https://ibb.co/q179LYH][img]https://i.ibb.co/w6BCZhn/wireframe.png[/img][/url]](<a href="https://ibb.co/q179LYH"><img src="https://i.ibb.co/w6BCZhn/wireframe.png" alt="wireframe" border="0" /></a>)

## User Story
|No.|Feature|Sprint No.|
|:---:|:---:|:---:|
|1|[Sign Up](https://github.com/swsnu/swpp2021-team3/wiki/Requirements-and-Specifications#user-story-1)|3|
|2|[Login](https://github.com/swsnu/swpp2021-team3/wiki/Requirements-and-Specifications#user-story-2)|3|
|3|[Find User Info](https://github.com/swsnu/swpp2021-team3/wiki/Requirements-and-Specifications#user-story-3)|3|
|4|[My Page](https://github.com/swsnu/swpp2021-team3/wiki/Requirements-and-Specifications#user-story-4--mypage)|5|
|5|[Main Page](https://github.com/swsnu/swpp2021-team3/wiki/Requirements-and-Specifications#user-story-5-search-page-main)|5|
|6|[Single-Search](https://github.com/swsnu/swpp2021-team3/wiki/Requirements-and-Specifications#user-story-6)|3|
|7|[Multi-Search](https://github.com/swsnu/swpp2021-team3/wiki/Requirements-and-Specifications#user-story-7)|4|
|8|[Reporting](https://github.com/swsnu/swpp2021-team3/wiki/Requirements-and-Specifications#user-story-8)|4|

### User Story 1

**Feature:** Sign Up

**Actors:** Those who want to use this service, especially LOL(League of Legend) game users who are suffering from trolls.

**Precondition:** User has not created his or her own account yet and wants to make a report a troller.

**Trigger:** User clicks `Sign Up` Button on the Login page.

**Scenario** 

> 1. At first, user can access the main page without logging in or signing up.
> 2. User clicks on the `Login` Button in the main page.
> 3. User have to make an account with `Sign Up` button on the Login page if user doesn't have his or her own account.
> 4. The Sign Up form appears when user clicks on the `Sign Up` button on the Login page. (There is no redirection for Sign up)
> 5. User should fill in the required user information fields such as username(ID), email, summoner, password, and password confirm.
> 6. Before user clicks `Done` Button, he or she should `Duplicate Check` Button of username.
> 7. User should agree to Terms of Web service.
> 8. After user feeds all required information, he or she can sign up this service by clicking `Done` Button.
> 9. If there is information that has not been filled in, there might be some alert which asks to fill in the blanks.
> 10. If not, the signing up process will be finished and user will be redirected to the login page.
> 11. After signing up, user can make a report for trolls with his account.

**Exceptions** 

> * User does not fill out all the required fields : username(ID), email, summoner, and passwords.
> * User already has his/her own account with the same summoner or email.
> * User does not click the [Duplicate Check] buttons or not follow up password checking process.
> * The summoner entered by user does not exist or already exists.
> * Username entered by user already exists.
> * Password and password confirm field do not match.
> * User does not agree to Terms of Web service.

**Acceptance Test**
> * When the user fills in required information for sign up and clicks on [Done] button successfully, the user should be redirected to main page.

***

### User Story 2

**Feature:** Login

**Actors:** Users who has already signed up this service and wants to report trolls.

**Precondition:** User has already created an account before.

**Trigger:** User clicks `Login` Button in the upper right conner of search page (main page) or `Report` Button in the center of search page (main page).

**Scenario** 
> 1. If user wants to report a troll, he or she needs to login.
> 2. User clicks on the `Login` Button in the upper right conner of any page.
> 3. User fills his or her account information : username(ID) and password.
> 4. User clicks `Login` Button.
> 5. User will be redirected to main page.

**Exceptions** 
> * User does not fill out the required fields : email and password.
> * The entered information is not correct.

**Acceptance Test**
> * When the user fills in required information correctly for login and clicks on [Login] button, the user should be redirected to main page.

***
### User Story 3

**Feature:** Finding User Information

**Actors:** Users who forgot his or her account's username(ID) or password

**Precondition:** User has already created an account before.

**Trigger:** User clicks `Find ID/PW` Button in Login page.

**Scenario** 
> 1. User accesses the Login page.
> 2. If user forgot his or her account's username(ID) or password, he or she needs to clicks `Find ID/PW` button.
> 3. User selects between finding ID and finding password by clicking the tab.
> 4. If user wants to find username(ID), he or she needs to fill out the email, which was entered when signing up. If user wants to find password, he or she needs to fill out username(ID) the email, which was entered when signing up.
> 5. After filling out the required information, user can click `Find` button.
> 6. User can go back to login page by clicking `Login` button.

**Exceptions** 
> * The entered email has never been registered.
> * The username and entered email does not match when finding password.

**Acceptance Test**
> * When the user fills in required information correctly, the mail should be sent with username(ID) or password information as content.

***
### User Story 4 : MyPage

**[4-1. My report logs]**

**Feature:** My report logs

**Actors:** Users who want to see his or her report logs 

**Precondition:** User has already created an account before.

**Trigger:** User clicks `MyPage` button in search page (main page).

**Scenario** 
> 1. User accesses My page by clicking `MyPage` button in main page.
> 2. User can see his or her reporting logs.
> 3. If user clicks specific report which he or she wrote, it redirects to the reported user's Single Search Result page.

**Exceptions** 
> * If there is no reporting log, it shows 'No report' message instead of logs.

**Acceptance Test**
> * When the user clicks specific report, it redirects to the reported user's Single Search Result page.

**[4-2. My Summoner Information]**

**Feature:** My Summoner Information

**Actors:** Users who want to see his or her summoner information.

**Precondition:** User has already created an account before.

**Trigger:** User clicks `MyPage` button in search page (main page).

**Scenario** 
> 1. User accesses My page by clicking `MyPage` button in main page.
> 2. User can click `My Summoner` button, and it redirects to user's Single Search Result page.
> 3. Instead of entering from my page, searching my summoner name on the search page functions the same way.

**Exceptions** 
> * If summoner account (LoL account) does not exist, `My Summoner` button might be deactivated.

**Acceptance Test**
> * When the user clicks `My Summoner` button, it redirects to user's Single Search Result page.

***

### User Story 5: Search Page (Main)

**[5-1. Access Main Page]**

**Feature:** Access to the main features of the service

**Actors:** Users who access the web service

**Precondition:** -

**Trigger:** The user enters the address of the service.

**Scenario** 
> 1. The user accesses the web page by entering the address.
> 2. The user can look over the features of the service.
> 3. The user can check some useful information about the service at the bottom of the page.	
> > * Frequently reported users
> > * Statistics of the troll report history
> > > * The number of reports (today / total)
> > > * The number of troll prevention cases (today / total)

**Exceptions** 
> * If the user enters the address incorrectly, the user is directed to HTTPS error page.

**Acceptance Test**
> * When the user enters the address, the user is directed to the main page.
> * On the main page, all the information appears without any error.

**[5-2. Search at the  Main Page]**

**Feature:** Single-search / Multi-search at the main page

**Actors:** Users who want to use **search** service

**Precondition:** The user knows the names of the summoners that the user wants to search

**Trigger:** The user enters the names of summoners and clicks the `Search`  button.

**Scenario** 
> 1. The user accesses the web page by entering the address.
> 2. The user clicks the toggle bar to select between single-search and multi-search.
> 3. The user enters the names of the summoners in the input field.
> 	* A name for single-search
> 	* A text containing the names of teammates for multi-search
> 4. The user clicks the `Search`  button or hits the Enter key to get the result.

**Exceptions** 
> * If the user enters a name of a summoner who does not exist, the user gets an error message, _such summoner does not exist._
> * If the user enters an imperfect text for multi-search, the user gets an error message, _Please enter the whole text for multi-search._
> * If the user incorrectly sets the toggle bar, the user gets an error message, _Please set the toggle bar correctly._

**Acceptance Test**
> * When the user sets the toggle bar, enters the names of summoners, and clicks the `search`  button or hits the enter key, the user will get the search results.

**[5-3. Access to the Login function at the main page]**

**Feature:** Access to the login feature

**Actors:** Users who want to log in

**Precondition:** The user has an account of the service

**Trigger:** The user clicks the `Login` button on the main page

**Scenario** 
> 1. The user accesses the web page by entering the address.
> 2. User clicks the  `Login` button on the main page

**Exceptions** 
> -

**Acceptance Test**
> * When the user clicks the  `Login` button, the user will be redirected to the Login page.

**[5-4. Access to the report feature at the main page]**

**Feature:** Access to the report feature

**Actors:** Users who want to report a troll

**Precondition:** The user has already created an account before.

**Trigger:** The user clicks the `Report`  button on the main page.

**Scenario** 
> 1. The user accesses the web page by entering the address.
> 2. The user clicks the `Report`  button on the main page.

**Exceptions** 
> * If the user is not logged in, the user will be redirected to the Login page.

**Acceptance Test**
> * When the user clicks the `Report`  button, the user will be directed to the Report page.

***

### User Story 6

**Feature:** Single search result

**Actors:** Users who want to get the information of a summoner

**Precondition:** The user knows the names of a summoner that the user wants to search

**Trigger:** 
* The user selects `single search`, enters a name of the summoner, and clicks the `search` button / hits the enter key
* The user clicks a username at the multi-search result page

**Scenario** 
> 1-1. The user selects `single search` at the toggle bar,  enters the name of a summoner at the search box, and clicks the `search` button, or hits the enter key.
>
> 1-2. The user clicks the name of the summoner at the list of multi-search search results.
> 
> 2. The user can look over the information of the summoner.
> * Tier
> * Manner Tier / Point
> * The number of reports
> * User capabilities summary
> * User game records 
> > * Victory / Defeat
> > * Kill score
> > * K/D/A
> > * Item list
> 3. The user can single-search again at this page.

**Exceptions** 
> * If the user enters the name of the summoner who does not exist, the user gets the error message, _Summoner does not exist._

**Acceptance Test**
> * When the user enters the name of the summoner, the user can view the sound information of the summoner.

***

### User Story 7

**Feature:** Multi-search result

**Actors:** Users who want to get the information of the teammates

**Precondition:** The user knows the names of his/her teammates

**Trigger:** The user selects `multi search`, enters the names of the teammate summoners, and clicks the `search` button / hits the enter key

**Scenario** 
> 1. The user selects `multi search` at the toggle bar,  enters the names of the teammate summoners at the search box, and clicks the `search` button, or hits the enter key.
> 2. The user can look over the information of the summoners.
> * Tier
> * Manner Tier / Point
> * The number of reports
> * User capabilities summary
> * User game records 
> > * Victory / Defeat
> > * Kill score
> > * K/D/A
> > * Item list
> 3. The user can multi-search again on this page.

**Exceptions** 
> * If the user enters a text containing the name of the summoner who does not exist, the user gets the error message, _Summoner does not exist._

**Acceptance Test**
> * When the user enters the names of the summoners, the user can view the sound information of all the summoners.

***

### User Story 8
**Feature:** Report

**Actores:** Those who want to report teammates as a troll

**Precondition:** User should be logged in with his/her own account before. After logging in, the user is currently on the search page.

**Trigger:** User clicks on `Report` Button.

**Scenario:** 
> 1. Clicking on `Report` button, Not logged in users redirect to <Log in> page.
> 2. Clicking on `Report` button, Logged in users redirect to <Report> page. 
> 3. User types summonerID who want to report as trolls.
> While typing summonerID, the user can choose one of the auto-complete summonerID dropdowns or typing all the summoner name by himself/herself.
> 4. If the user chooses summonerID among one of the dropdowns then `Authentication` button status changes to authenticated and being disabled.
> 5. If the user types summonerID without auto-complete then the user should click on `Authentication` button before further reporting.
> 7. By clicking the `Authentication` Button, call the authentication process. 
> 8. After authentication, the user can grade MP of summoner. 
> 9. After grading user can multi select tags that describe attitude of summonerID with toggle buttons.
> 10. After then user can write down text field for further comment(optional).
> 11. User clicks on `Report` button, then all information send to server database.

**Exceptions** 
> * If the user enters a name of a summoner whose name does not match to recently matching teammates, the user gets an error message, _authentication failed._
> * If the user doesn't check any tags, the user gets an error message, _Please check the tags for reporting ._

**Acceptance Test**
> * When the user puts name of summoner, then authenticated, adjust MP range, check appropriate tags, then click `submit`  button, the user will get the submission success message.

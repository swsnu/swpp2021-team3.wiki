# Team 3

## Document Revision History

## Project Abstract

## Customer

## Competitive Landsacpe

## User Interface Requirements

## User Story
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
> 	* Frequently reported users
> 	* Statistics of the troll report history
>     		* The number of reports (today / total)
>     		* The number of troll prevention cases (today / total)
> 	* The information of the League of Legends
>     		* Official information about the game (Official Blog, Youtube, etc.)
>     		* Relative links to the information (Youtube, etc.)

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
> * If the user enters a name of a summoner who does not exist, the user gets an error message, /such summoner does not exist/.
> * If the user enters an imperfect text for multi-search, the user gets an error message, /Please enter the whole text for multi-search/.
> * If the user incorrectly sets the toggle bar, the user gets an error message, /Please set the toggle bar correctly/.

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

User Story 6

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
> 	* Tier
> 	* Manner Tier / Point
> 	* The number of reports
> 	* User capabilities summary
> 	* User game records
> 
> 3. The user can single-search again at this page.

**Exceptions** 
> * If the user enters the name of the summoner who does not exist, the user gets the error message, /Summoner does not exist./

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
> 	* Tier
> 	* Manner Tier / Point
> 	* The number of reports
> 	* User capabilities summary
> 	* User game records
> 	* `Detail` button
> 3. The user can multi-search again on this page.

**Exceptions** 
> * If the user enters a text containing the name of the summoner who does not exist, the user gets the error message, /Summoner does not exist./

**Acceptance Test**
> * When the user enters the names of the summoners, the user can view the sound information of all the summoners.
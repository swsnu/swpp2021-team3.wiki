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




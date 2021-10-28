# Design and Planning

## Document Revision History
- 2021-10-30 v1.0 Initial version

## System Architecture
<img width="617" alt="스크린샷 2021-10-28 오후 7 21 45" src="https://user-images.githubusercontent.com/55074514/139237583-cf3353da-e122-4b61-a25d-bfaba8f85e86.png">


## Model
<img width="522" alt="스크린샷 2021-10-28 오후 4 48 25" src="https://user-images.githubusercontent.com/55074514/139210786-7beddad1-bc6b-4fbf-93d8-01de76356b06.png">

Above image describes a relation schema diagram for Django models of this service. It also shows the fields of each model. Each arrow indicates foreign key constraints and its relationship between two models.

## **[API Document](https://github.com/swsnu/swpp2021-team3/wiki/API-Document)**

## Backend Dependency
<img width="522" alt="스크린샷 2021-10-28 오후 7 18 49" src="https://user-images.githubusercontent.com/55074514/139237077-d44e64ba-584c-4268-bb53-0a4bb5fc684c.png">

## Feature-task difficulties & sprint
|Page|Feature|Tasks|Priority|Time(days)|Sprint|Assignees|etc|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|User|sign up||medium|1|3|미승||
||Login||medium|1|3|미승||
||Find user info||medium|1|3|미승||
||MyPage||medium|1|4|미승||
|Search|Single search result||medium|1|3|미승||
||search||medium|1|4|미승||
||search||medium|1|4|미승||
||Multi search result||high|1|4|미승||
|Report|make a report||medium|1|3|미승||
||report match authentication||medium|1|3|미승||
||my reports||medium|1|4|미승||

***

## Testing Plan
### Unit Test
We force every commit to pass the unit test and to accomplish over 90% coverage.
- Django: Python unit test
- React: Jest, Enzyme

### Functional Test
All APIs should be tested completely.
- Django: Python unit test
- React: Jest, Enzyme

### Acceptance & Integrity Testing
- Integrity Test: Travis CI
- Acceptance Test: Cucumber
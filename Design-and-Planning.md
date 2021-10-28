# Design and Planning

## System Architecture

## Model
<img width="522" alt="스크린샷 2021-10-28 오후 4 48 25" src="https://user-images.githubusercontent.com/55074514/139210786-7beddad1-bc6b-4fbf-93d8-01de76356b06.png">

Above image describes a relation schema diagram for Django models of this service. It also shows the fields of each model. Each arrow indicates foreign key constraints and its relationship between two models.

## **[API Document](https://github.com/swsnu/swpp2021-team3/wiki/API-Document)**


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
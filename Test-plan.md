## For the Borsibaar project, create a test plan. 

## The test plan should include:

### * Testing objectives - Kert

The main objective of this test plan is to ensure that the Börsi baar web application functions according to business requirements, is stable under expected user load, and provides a reliable and secure experience for end users.

The goal of functional testing is to verify that all application features work correctly according to requirements. Functional testing will be performed using both manual testing and automation tools. This phase ensures that the core functionality of the system operates as expected.

Functional Testing Objectives

* User login and logout
* User onboarding
* Organization settings, including dynamic price increase and decrease steps
* POS station management: station CRUD operations and employee assignment
* Inventory management: Category CRUD, Inventory CRUD, Adding and removing inventory, Inventory history tracking
* Dynamic pricing for products
* Client-side functionality: displaying products, correct prices, and price history

The goal for non-functional testing is to check performance, reliability, scalability and other non-functional aspects of the software system. This is performed after functional testing. Testing should be performed mainly using tools and helps assess how well the system performs.

Non-Functional Testing Objectives

* Performance - Pages should load within 3 seconds
* Load - System should support at least 25 concurrent users
* Reliability - No system crashes during normal use
* Usability - Application should be easy to navigate
* Compatibility - Application should work on major browsers and support mobile view.

### * Testing levels (e.g. unit, integration, system) - Kert

Unit testing - focus on testing individual components or modules like price calculations.
For backend use JUnit and for frontend use Jest or React Testing library.

Frontend:
* Verifying correct rendering of user interface components.
* Testing form validation logic
* Testing price calculation and dynamic pricing logic
* Testing user interactions

Backend:
* Testing business logic - dynamic pricing, inventory updates, calculation rules
* Verifying input validation
* Testing service layer logic
* Verifying correct exception handling for invalid scenarios

System intergration testing:
* Test integration between backend and database
* Test integration between frontend and backend
* Test integration with Google login

System testing
* Test end-to-end user flows
* Admin operations
* Non-functional testing (performance, load)

Acceptane testing
* Performed from the client’s and end user’s perspective to evaluate whether the system meets business needs and defined objectives. 
* Includes both functional and non-functional testing. 
* Carried out by any organization or end users.

### * Test scope - Kert
In Scope
* User authentication
* POS station management
* Inventory management
* Dynamic pricing logic for products
* Client-side functionality
* Order-related data processing and updates
* Performance testing
* Load testing
* Reliability testing
* Usability evaluation
* Compatibility testing

Out of scope
* Third-party services
* Hardware or network infrastructure testing
* Deep security testing
* Performance testing under extreme load

### * Test approach - Karl
The testing approach combines automated and manual methodologies to ensure comprehensive coverage.

#### Automated Testing
CI/CD Integration: Automated tests should run on every Pull Request to ensure no regressions are introduced.
Backend: Focus on high-risk areas like dynamic pricing algorithms and inventory transactions.
Frontend: Focus on critical UI components and form validation logic.
#### Manual Testing
Exploratory Testing: Conducted at the end of each sprint to find edge cases not covered by automated tests.
UI/UX Verification: Manual verification of responsiveness and browser compatibility across Chrome, Firefox, and Safari.
#### Tools
Backend: JUnit 5, Mockito, AssertJ.
Frontend: Jest, React Testing Library.
Performance: Apache JMeter or k6 for load testing.
Manual: Postman for API testing, Browser DevTools.
### * Test environment - Karl
#### Local Development Environment
Developers run the full stack using Docker Compose.
Local PostgreSQL instance for data persistence.
Mocked OAuth2 responses where applicable or using a dedicated test Google Client ID.
#### Staging / Test Environment
A production-like environment hosted in a containerized environment.
Used for System Integration Testing and Acceptance Testing.
Populated with anonymized or synthetic data.

### * Entry and exit criteria - Art
#### Entry criteria
- Code for the feature is finished and committed to a feature branch.
- All code compiles successfully, both backend and frontend build without issues.
- Docker environment is functional, `docker compose up` successfully starts PostgreSQL and backend.
- Environment variables are configured correctly.
- Developer has run the application locally and verified basic functionality works.
- PR has been created with a clear description of changes made.
#### Exit Criteria

- All automated unit tests pass, backend tests and frontend tests if applicable.
- Code has been reviewed and approved by at least two team members as per team policy.
- No merge conflicts exist with master.
- CI/CD pipeline passes successfully.
- Manual smoke testing completed - developer has verified everything works locally as expected.
- Code follows project patterns and best practices.
- No critical bugs remain for the changed functionality.

### * Roles and responsibilities
#### Feature Developer
### * Risks and assumptions
### * Test deliverables - Art
#### Unit tests
- JUnit tests for backend covering service layer and controller logic
- Jest/React Testing Library tests for frontend components (if implemented).

#### Test execution reports
- CI/CD pipeline output showing automated test results for each Pull Request.
- Maven Surefire reports generated after running `mvn test` showing pass/fail status.

#### Bug reports
- Issues logged in GitHub issue tracker
- Issues should contain a bug description, expected vs actual behaviour and screenshots/logs where applicable

#### Code coverage reports
- Metrics showing percentage of code covered by unit tests, generated by Maven or coverage tools

#### Manual test results
- Documentation or comments in PRs/Discord confirming what was tested during manual testing and what were the results

#### Performance test results
- Results from load testing tools if performance testing is conducted, showing response times and system behavior under load.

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

### * Roles and responsibilities - Karel
### Roles
- Team Lead (Andreas)
- Full Stack developers (Everyone on team)
- DevOps/CI/CD (Art, Karel)
- Responsibilites for other roles will be fulfilled by either rotations or for whoever it makes the most sense to (worked on an task related to that, familiar with the problem, etc)

### Responsibilities
#### Full Stack developers
#### Development and Unit testing
- Write and maintain unit tests for all new code
- Run tests locally before committing code
- Fix identified bugs during any testing phase

#### Code review
- Review pull requests from other team members
- Verify that automated tests are passing in the pipeline
- Approve pull requests only when all exit criteria are met

#### Manual testing
- Conduct exploratory testing
- Perform manual browser compatibility testing
- Perform UI/UX and responsiveness testing across different resolutions
- Test edge cases not covered by automated tests

#### Documentation
- Log bugs in GitHub issue tracker with clear descriptions

#### DevOps/CI/CD
#### Infrastructure
- Set up and maintain Docker Compose environment for local development
- Configure and maintain staging/test environment
- Manage environment variables and configuration files

#### CI/CD Pipeline
- Configure GitHub actions to run automated tests on every PR to master branch
- Monitor CI/CD pipeline execution and troubleshoot failures

#### Test Data Management
- Prepare and maintain anonymized/synthetic test data for staging environment
- Set up test Google OAuth2 client ID for authentication testing

#### Product Owner (Either team lead or developers in our case)
#### Requirements & Acceptance
- Define acceptance criteria for features
- Participate in acceptance testing
- Provide feedback on usability and business requirements
- Give final approval for release based on test results

#### Business Validation
- Validate that implemented features meet business logic
- Test system from end-user perspective during acceptance testing

#### End Users (developers or possibly mentor in our case)
#### User acceptance testing
- Test the application from an end-user perspective
- Verify that real scenarios work correctly
- Provide feedback on usability and user experience
- Report bugs and unexpected behavior

### * Risks and assumptions - Andreas
#### Organizational Issues
- Limited Time Allocation: As coursework the project competes with every team member's external obligations, with approximately 8 hours of actual hands-on work per week per team member allotted, it is nigh impossible to have the members be as dedicated and immersed with the project. Lack of investment undoubtedly leads to cut corners, unrefined implementations and compromises in functionality.
Chance = 4 (Unavoidable), Impact = 2 (Medium), Risk Score = 8.

#### People Issues
- Limited Spring Boot Expertise: While all team members are capable full-stack developers, the team lacks deep specialization in Java and Spring Boot. Development occurs alongside learning, which may result in slower delivery and/or subpar code. 
Chance = 2 (Medium), Impact = 1 (Low), Risk Score = 2.
- Insufficient Unit Testing Experience: The team has limited practical experience writing comprehensive unit tests. Combined with time constraints, test coverage may remain below optimal levels, potentially allowing defects to reach later stages.
Chance = 2 (Medium), Impact = 2 (Medium), Risk Score = 4.
- Rotating Responsibilities: Without dedicated roles for all positions, context switching between development and testing roles may reduce efficiency and thoroughness.
Chance = 3 (High), Impact = 1 (Low), Risk Score = 3.

#### Technical Issues
- Development environment inconsistencies: Due to the development team running non-standardized (not organization specified) environments for development, the risk for "works on my machine" increases and communication may be less than ideal. Mitigated by docker usage however issues still may arise
Chance = 1 (Low), Impact = 1 (Low), Risk Score = 1.

#### Supplier/Dependency Issues
- CI/CD Reliability: Due to relying on Github for the project's CI/CD we are not in control of potential service outages. Whilst Github is a large corporation and can provide near 100% uptime, having an on-premises CI/CD orchestrator eliminates reliance on Github as a service provider and/or the internet. 
Chance = 1 (Low), Impact = 1 (Low), Risk Score = 1.
- Google OAuth2 Reliability: Authentication depends entirely on Google's OAuth2 service. Any outage or API changes would prevent users from logging in. Fallback method would mitigate total service outage.
Chance = 1 (Low), Impact = 2 (Low), Risk Score = 2.
- Docker Hub Rate Limits: Pulling images from Docker Hub may be throttled if the server runs under a shared load balancer/IP address unauthenticated. Without caching, docker hub authentication or private registry hosting; any and all image building is rendered impossible.
Chance = 2 (Medium), Impact = 3 (High), Risk Score = 6.
- Infrastructure dependency: Whilst the machine is quite powerful, the development team is unable to increase resource allocation on it which may under extreme load cause delay in service downtime resolution.
Chance = 1 (Low), Impact = 3 (High), Risk Score = 3.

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

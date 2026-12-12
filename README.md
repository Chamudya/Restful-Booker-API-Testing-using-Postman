# Restful-Booker-API-Testing-using-Postman
API testing project using Postman, covering REST API CRUD operations, authentication, positive and negative testing, JavaScript assertions, and response validation.
# Restful Booker API Testing using Postman

## Project Overview

This project focuses on testing the Restful Booker REST API using Postman. The objective is to validate API functionality, verify request and response behaviour, perform positive and negative testing, and implement automated API response validations.

The project follows a structured software testing approach, including test planning, test case design, test execution, API validation and test reporting.

## Project Objectives

- Understand REST API testing concepts and HTTP methods.
- Validate API endpoints and response status codes.
- Perform positive and negative API testing.
- Verify request payloads and response data.
- Implement automated assertions using JavaScript in Postman.
- Manage environment variables and dynamic test data.
- Execute API test collections and analyze results.
- Document test execution results and defects.

## Application Under Test

**API:** Restful Booker  
**Base URL:** https://restful-booker.herokuapp.com  
**API Documentation:** https://restful-booker.herokuapp.com/apidoc/index.html

## Tools and Technologies

- Postman
- JavaScript
- REST API
- JSON
- Microsoft Excel
- Git and GitHub

## Testing Scope

| HTTP Method | Testing Activity |
|---|---|
| GET | Retrieve booking IDs and booking details |
| POST | Create bookings and generate authentication tokens |
| PUT | Update complete booking information |
| PATCH | Partially update booking information |
| DELETE | Delete existing bookings |

## Testing Activities

- API requirement analysis
- API test planning
- Test scenario and test case design
- Positive and negative testing
- Request and response validation
- HTTP status code validation
- JSON response validation
- Authentication testing
- Environment variable management
- Automated assertions using JavaScript
- Collection execution using Postman Runner
- Test result documentation
- Defect identification and reporting

## Test Automation

Postman JavaScript test scripts are used to automate response validation, including:

- HTTP status code verification
- Response body validation
- JSON property verification
- Data type validation
- Response time validation
- Dynamic booking ID storage
- Authentication token management

## Repository Structure

```text
Restful-Booker-API-Testing/
│
├── Postman/
│   ├── RestfulBooker_Collection.json
│   └── RestfulBooker_Environment.json
│
├── Test-Documentation/
│   ├── API_Test_Plan.docx
│   ├── API_Test_Scenarios.xlsx
│   └── API_Test_Cases.xlsx
│
├── Test-Reports/
│   ├── Test_Execution_Report.xlsx
│   └── Test_Summary_Report.docx
│
├── Screenshots/
│   ├── GET_Testing.png
│   ├── POST_Testing.png
│   ├── PUT_PATCH_Testing.png
│   ├── DELETE_Testing.png
│   └── Collection_Runner.png
│
└── README.md
```

## How to Execute

1. Clone or download this repository.
2. Open Postman.
3. Import the Postman collection.
4. Import the environment configuration.
5. Select the imported environment.
6. Configure any required variables.
7. Execute individual API requests or run the complete collection.
8. Review the automated test results.

## Test Results

Refer to the Test Execution Report for actual test results, including passed and failed test cases.

## Learning Outcomes

Through this project, I gained practical experience in REST API testing, Postman request management, HTTP methods, JSON validation, JavaScript assertions, authentication, environment variables and API test documentation.

## Author

**Chamudya Nethsarani**

GitHub: https://github.com/Chamudya

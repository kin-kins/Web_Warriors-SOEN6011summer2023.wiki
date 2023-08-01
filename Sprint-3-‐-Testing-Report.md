# Sprint 3 Testing

## Testing Plan for Career Services Platform

A well-structured testing plan is crucial to ensure the reliability, functionality, and security of the Career Services Platform. The plan should cover various types of testing, including unit testing, integration testing, and end-to-end testing, to validate the system at different levels. Here's a comprehensive testing plan for the Career Services Platform:

### **1. Unit Testing:**

_**Objective:**_ Verify the correctness of individual components and functions in isolation.

Test user registration and login functionalities separately.
Test profile creation and modification functions for both candidates and employers.
Test job posting and application functionalities individually.
Test validation and security features for user inputs and passwords.

### **2. Integration Testing:**

_**Objective:**_ Validate the interactions between different modules and ensure they work together as expected.

Test the integration between user registration and login functionalities.
Test integration between profile management and job posting functionalities.
Test integration of the user interface with the back-end functionalities.

### **3. Acceptance Testing:**

_**Objective:**_ Ensure that the application meets the specified requirements and user expectations.

Test the user registration process for both candidates and employers.
Verify that registered users can log in and access their respective dashboards.
Test the job posting and application process to ensure proper workflow.
Test profile management features for candidates and employers.

### **4. Usability and User Experience Testing:**

_**Objective:**_ Evaluate the overall user experience and ease of use.

Conduct usability testing with real users to gather feedback on the user interface and navigation.
Analyze user feedback to make necessary improvements to the design and flow.

### **5. Error Handling and Recovery Testing:**

_**Objective:**_ Verify that the application gracefully handles errors and recovers from failures.

Test for various error scenarios, such as invalid inputs or database failures.
Ensure that appropriate error messages are displayed to users, helping them understand the issue.

### **6. Continuous Integration and Deployment Testing:**

_**Objective:**_ Automate testing and validation as part of the continuous integration and deployment process.

Set up automated test suites to run on every code commit.
Ensure that tests are executed in a staging environment before deploying to production.

### **7. User Acceptance Testing (UAT):**

_**Objective:**_ Validate the application from the user's perspective.

Involve real users to perform UAT and gather their feedback on the platform's usability and functionality.
By implementing this comprehensive testing plan, the Career Services Platform can be thoroughly validated, ensuring a high-quality, secure, and user-friendly experience for both job seekers and employers. Regularly updating and improving the test suite based on feedback and changing requirements will help maintain the platform's reliability over time.

## Introduction to Pytest

Pytest is a popular testing framework in the Python ecosystem that allows developers to write simple and scalable tests for their applications. It offers an easy-to-use syntax and powerful features for test discovery, fixture management, and reporting. 

## Acceptance Test Suites

### **Testing Index Page:**

**1. Test Case 1:** Verify if the index page is accessible.‎<br/>
**2. Test Case 2:** Check if the index page contains essential elements like navigation links, headings, and call-to-action buttons.‎<br/>
**3. Test Case 3:** Ensure that clicking on the login/register button redirects the user to the login page.‎<br/>
**4. Test Case 4:** Test for any errors or exceptions raised while loading the index page.‎<br/>

**Results:**

**_ALL TEST CASES PASSED._**

![Screenshot 2023-07-30 at 5 11 09 PM](https://github.com/kin-kins/Web_Warriors-SOEN6011summer2023/assets/46474296/77c0a189-69e6-451c-b645-4ae7c4be5496)

### **Testing Login Page:**

**1. Test Case 1:** Verify if the login page is accessible.‎<br/>
**2. Test Case 2:** Test the login functionality with valid credentials and ensure the user is redirected to the appropriate dashboard.‎<br/>
**3. Test Case 3:** Test login with invalid credentials and verify appropriate error messages are displayed.‎<br/>

**Results:**

_**ALL TEST CASES PASSED.**_

![Screenshot 2023-07-30 at 5 11 35 PM](https://github.com/kin-kins/Web_Warriors-SOEN6011summer2023/assets/46474296/d63f65e9-75be-429d-b241-a170ca3cdb6c)

### **Testing Invalid URL:**

**1. Test Case 1:** Verify the system's behavior when accessing a URL that does not exist.‎<br/>
**2. Test Case 2:** Test for handling of incorrect or malformed URLs.‎<br/>
**3. Test Case 3:** Ensure the system displays an appropriate error message for invalid URLs.‎<br/>

**Results:**

_**ALL TEST CASES PASSED.**_

![Screenshot 2023-07-30 at 5 11 43 PM](https://github.com/kin-kins/Web_Warriors-SOEN6011summer2023/assets/46474296/d944f1c2-b7c9-4551-9fb3-16d576efee50)

<br/>
By implementing and running these acceptance test suites using Pytest, we ensure that the Career Services Platform functions correctly and adheres to the specified requirements. Additionally, the Pytest framework enables us to handle assertions, fixtures, and test parametrization efficiently, resulting in comprehensive and maintainable test suites. The testing process, combined with continuous integration, helps identify and address any issues early in the development lifecycle, leading to a more robust and reliable platform for both job seekers and employers.




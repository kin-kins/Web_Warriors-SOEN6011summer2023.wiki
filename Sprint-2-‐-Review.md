## Review of Sprint Goals

During Sprint 2, as planned, the main objective was setting the requirements for the project using user stories and completing the implementation of epics 1 and partially completing the implementation of epic 2,5 and 6. The user stories created are tabulated in Table 1 as shown below. They have been rated for priority and difficulty on a 3-point basis (Low/Moderate/High).

### Epic 1: User Registration and Login
<table>
    <tr>
        <td>S.No</td>
        <td>User Stories</td>
        <td>Priority</td>
        <td>Difficulty</td>
    </tr>
    <tr>
        <td>1</td>
        <td>As a user, I want to be able to create an account/register so that I can access the career services platform.</td>
        <td>High</td>
        <td>Moderate</td>
    </tr>
    <tr>
        <td>2</td>
        <td>As a user, I want to be able to log in using my email and password so that I can securely access my account.</td>
        <td>High</td>
        <td>Moderate</td>
    </tr>
</table>

### Epic 2: Candidate Profile Management

<table>
    <tr>
        <td>S.No</td>
        <td>User Stories</td>
        <td>Priority</td>
        <td>Difficulty</td>
    </tr>
    <tr>
        <td>1</td>
        <td>As a candidate, I want to be able to create and modify my profile so that I can showcase my skills and experience to potential employers.</td>
        <td>High</td>
        <td>Moderate</td>
    </tr>
    <tr>
        <td>2</td>
        <td>As a candidate, I want to be able to upload and update my resume so that employers can quickly review my qualifications.</td>
        <td>High</td>
        <td>Moderate</td>
    </tr>
</table>

### Epic 5: Job Search and Application for Candidates

<table>
    <tr>
        <td>S.No</td>
        <td>User Stories</td>
        <td>Priority</td>
        <td>Difficulty</td>
    </tr>
    <tr>
        <td>1</td>
        <td>As a candidate, I want to be able to browse job offers so that I can find relevant job opportunities.</td>
        <td>High</td>
        <td>Moderate</td>
    </tr>
    <tr>
        <td>2</td>
        <td>As a candidate, I want to be able to apply for job offers, so that I can be considered for employment opportunities.</td>
        <td>Moderate</td>
        <td>Low</td>
    </tr>
    <tr>
        <td>3</td>
        <td>As a candidate, I want to be able to track the status of my job applications, so that I can stay informed about the progress of my potential employment opportunities.</td>
        <td>Moderate</td>
        <td>High</td>
    </tr>
</table>

### Epic 6: Admin Management

<table>
    <tr>
        <td>S.No</td>
        <td>User Stories</td>
        <td>Priority</td>
        <td>Difficulty</td>
    </tr>
    <tr>
        <td>1</td>
        <td>As an admin, I want to be able to manage user profiles, including creating, modifying, and deleting accounts, so that I can ensure the accuracy and integrity of user information and provide seamless user management.</td>
        <td>Moderate</td>
        <td>High</td>
    </tr>
    <tr>
        <td>2</td>
        <td>As an admin, I want to be able to monitor and track all job postings and user activities on the platform, so that I can have visibility into the overall platform usage.</td>
        <td>Moderate</td>
        <td>High</td>
    </tr>
</table>


## Review of Task Completed

Out of the six epics, it was decided that epics 1,2,5 and 6 will be implemented in Sprint 2. During the review meeting, it was concluded that all the user stories of Epic 1 is implemented fully and Epic 2,5,6 will be partially implemented. Therefore, the status of the tasks based on selected user stories to be implemented is as shown in the table below

<table>
    <tr>
        <td>Item Id</td>
        <td>Story</td>
        <td>Task</td>
        <td>Implementation Status</td>
    </tr>
    <tr>
        <td>1</td>
        <td>As a user, I want to be able to create an account/register so that I can access the career services platform.</td>
        <td>Design and implement a user registration form with fields for username, email, and password.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Develop backend logic to validate user input, check for existing accounts, and securely store user registration information.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement error handling and provide appropriate error messages for registration failures.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Design and develop a success page to inform the user about the successful registration process.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td>2</td>
        <td>As a user, I want to be able to log in using my email and password so that I can securely access my account.</td>
        <td>Implement authentication logic to verify the entered credentials against the stored user information.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Set up session management to keep the user logged in across different pages.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Develop error handling and display relevant error messages for login failures.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td>3</td>
        <td>As a candidate, I want to be able to create and modify my profile so that I can showcase my skills and experience to potential employers.</td>
        <td>Design and develop a candidate profile page with fields for personal information, education, skills, and experience.</td>
        <td>Partially Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement form validation to ensure the required fields are filled out and validate the input format.</td>
        <td>Partially Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable profile editing functionality to allow candidates to update their information as needed.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement an upload mechanism to allow candidates to add a profile picture.</td>
        <td>Future scope (moved to Sprint 4) </td>
    </tr>
    <tr>
        <td>4</td>
        <td>As a candidate, I want to be able to upload and update my resume so that employers can quickly review my qualifications.</td>
        <td>Create a resume upload feature that allows candidates to select and upload their resume files.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Develop a mechanism to store and associate the uploaded resume with the candidate&#39;s profile.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable the option for candidates to update their uploaded resume if necessary.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement a resume download feature for employers to access and review the candidate&#39;s qualifications.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td>5</td>
        <td>As a candidate, I want to be able to browse job offers so that I can find relevant job opportunities.</td>
        <td>Implement a job search feature that allows candidates to search for job offers based on criteria such as keywords, location, or industry.</td>
        <td>Partially Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Design and develop a job listing page to display relevant job offers with key details such as job title, company name, and location.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement pagination or infinite scrolling to handle a large number of job offers efficiently.</td>
        <td>Future scope (moved to Sprint 4) </td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Include sorting options to enable candidates to sort job offers based on criteria such as relevance or application deadline.</td>
        <td>Partially Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement filters to allow candidates to refine their job search based on criteria such as job type, experience level, or salary range.</td>
        <td>Partially Completed</td>
    </tr>
    <tr>
        <td>6</td>
        <td>As a candidate, I want to be able to apply for job offers, so that I can be considered for employment opportunities.</td>
        <td>Develop an application submission feature that allows candidates to apply for job offers by submitting their profile or resume.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement validation to ensure that all required fields are filled out before submitting the application.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable candidates to include a personalized cover letter or additional documents with their application, if applicable.</td>
        <td>Future scope (moved to Sprint 4) </td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement an application confirmation mechanism to provide candidates with a confirmation message or email.</td>
        <td>Partially Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Store and associate the submitted application with the candidate&#39;s profile and the corresponding job offer.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td>7</td>
        <td>As a candidate, I want to be able to track the status of my job applications, so that I can stay informed about the progress of my potential employment opportunities.</td>
        <td>Implement a job application management interface for candidates to view and track the status of their job applications.</td>
        <td>Partially Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Display relevant details about each application, including job title, company name, and application status.</td>
        <td>Partially Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable candidates to view updates or notifications related to their applications, such as interview invitations or application rejections.</td>
        <td>Partially Completed</td>
    </tr>
    <tr>
        <td>8</td>
        <td>As an admin, I want to be able to manage user profiles, including creating, modifying, and deleting accounts, so that I can ensure the accuracy and integrity of user information and provide seamless user management.</td>
        <td>Develop an admin dashboard or interface that allows admins to view and manage user profiles.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement user creation functionality, including capturing required information such as username, email, and password.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable admins to modify user profiles, including updating user information and changing user roles if applicable.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement a user deletion feature with appropriate confirmation prompts and safeguards.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td>9</td>
        <td>As an admin, I want to be able to monitor and track all job postings and user activities on the platform, so that I can have visibility into the overall platform usage.</td>
        <td>Implement logging and tracking mechanisms to record job posting activities, such as job creation, modification, and deletion.</td>
        <td>Completed</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Develop analytics or reporting features to provide insights into job posting trends, user engagement, and platform usage.</td>
        <td>Future scope (moved to Sprint 4) </td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable admins to view and filter job posting data based on criteria such as date range, job category, or employer.</td>
        <td>Partially Completed</td>
    </tr>
</table>


## Discussion of Action Items for next Sprint

Based on the discussion conducted during the sprint review meeting, it was decided that the following items need to be tackled in the next sprint:
* Evaluating the requirements and re-thinking the strategy used in Sprint 2
* Modifying different aspects of the application that seem more appropriate
* Fixing bugs consistently
* Epics 3,4 will be considered for implementation in Sprint 2
* A detailed list of the goals for Sprint 3 along with a task-wise breakdown and assignment to the team members will be done in the Sprint 3 planning meeting

## Time Taken

The estimated time during the sprint 2 planning meeting versus the actual time taken to complete each task as recorded by the responsible member is shown in the table below.

<table>
    <tr>
        <td>Item Id</td>
        <td>Story</td>
        <td>Task</td>
        <td>Estimated Time to Complete(in hrs)</td>
        <td>Actual Time taken to complete(in hrs)</td>
    </tr>
    <tr>
        <td>1</td>
        <td>As a user, I want to be able to create an account/register so that I can access the career services platform.</td>
        <td>Design and implement a user registration form with fields for username, email, and password.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Develop backend logic to validate user input, check for existing accounts, and securely store user registration information.</td>
        <td>2</td>
        <td>2.5</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement error handling and provide appropriate error messages for registration failures.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Design and develop a success page to inform the user about the successful registration process.</td>
        <td>1</td>
        <td>1.5</td>
    </tr>
    <tr>
        <td>2</td>
        <td>As a user, I want to be able to log in using my email and password so that I can securely access my account.</td>
        <td>Implement authentication logic to verify the entered credentials against the stored user information.</td>
        <td>2</td>
        <td>2</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Set up session management to keep the user logged in across different pages.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Develop error handling and display relevant error messages for login failures.</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>3</td>
        <td>As a candidate, I want to be able to create and modify my profile so that I can showcase my skills and experience to potential employers.</td>
        <td>Design and develop a candidate profile page with fields for personal information, education, skills, and experience.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement form validation to ensure the required fields are filled out and validate the input format.</td>
        <td>1</td>
        <td>2</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable profile editing functionality to allow candidates to update their information as needed.</td>
        <td>3</td>
        <td>4</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement an upload mechanism to allow candidates to add a profile picture.</td>
        <td>3</td>
        <td>4</td>
    </tr>
    <tr>
        <td>4</td>
        <td>As a candidate, I want to be able to upload and update my resume so that employers can quickly review my qualifications.</td>
        <td>Create a resume upload feature that allows candidates to select and upload their resume files.</td>
        <td>2</td>
        <td>2</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Develop a mechanism to store and associate the uploaded resume with the candidate&#39;s profile.</td>
        <td>2</td>
        <td>2</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable the option for candidates to update their uploaded resume if necessary.</td>
        <td>3</td>
        <td>3</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement a resume download feature for employers to access and review the candidate&#39;s qualifications.</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>5</td>
        <td>As a candidate, I want to be able to browse job offers so that I can find relevant job opportunities.</td>
        <td>Implement a job search feature that allows candidates to search for job offers based on criteria such as keywords, location, or industry.</td>
        <td>2</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Design and develop a job listing page to display relevant job offers with key details such as job title, company name, and location.</td>
        <td>2</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement pagination or infinite scrolling to handle a large number of job offers efficiently.</td>
        <td>1</td>
        <td>2</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Include sorting options to enable candidates to sort job offers based on criteria such as relevance or application deadline.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement filters to allow candidates to refine their job search based on criteria such as job type, experience level, or salary range.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td>6</td>
        <td>As a candidate, I want to be able to apply for job offers, so that I can be considered for employment opportunities</td>
        <td>Develop an application submission feature that allows candidates to apply for job offers by submitting their profile or resume.</td>
        <td>2</td>
        <td>2</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement validation to ensure that all required fields are filled out before submitting the application.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable candidates to include a personalized cover letter or additional documents with their application, if applicable.</td>
        <td>2</td>
        <td>2</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement an application confirmation mechanism to provide candidates with a confirmation message or email.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Store and associate the submitted application with the candidate&#39;s profile and the corresponding job offer.</td>
        <td>2</td>
        <td>2</td>
    </tr>
    <tr>
        <td>7</td>
        <td>As a candidate, I want to be able to track the status of my job applications, so that I can stay informed about the progress of my potential employment opportunities.</td>
        <td>Implement a job application management interface for candidates to view and track the status of their job applications.</td>
        <td>2</td>
        <td>2</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Display relevant details about each application, including job title, company name, and application status.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable candidates to view updates or notifications related to their applications, such as interview invitations or application rejections.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td>8</td>
        <td>As an admin, I want to be able to manage user profiles, including creating, modifying, and deleting accounts, so that I can ensure the accuracy and integrity of user information and provide seamless user management.</td>
        <td>Develop an admin dashboard or interface that allows admins to view and manage user profiles.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement user creation functionality, including capturing required information such as username, email, and password.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable admins to modify user profiles, including updating user information and changing user roles if applicable.</td>
        <td>2</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Implement a user deletion feature with appropriate confirmation prompts and safeguards.</td>
        <td>2</td>
        <td>2</td>
    </tr>
    <tr>
        <td>9</td>
        <td>As an admin, I want to be able to monitor and track all job postings and user activities on the platform, so that I can have visibility into the overall platform usage.</td>
        <td>Implement logging and tracking mechanisms to record job posting activities, such as job creation, modification, and deletion.</td>
        <td>1</td>
        <td>1</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Develop analytics or reporting features to provide insights into job posting trends, user engagement, and platform usage.</td>
        <td>5</td>
        <td>6</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Enable admins to view and filter job posting data based on criteria such as date range, job category, or employer.</td>
        <td>2</td>
        <td>3</td>
    </tr>
</table>

## A Gantt chart of the timeline is also presented 

<img width="1101" alt="Screenshot 2023-07-17 at 5 23 12 PM" src="https://github.com/kin-kins/Web_Warriors-SOEN6011summer2023/assets/45181379/18a0acde-4d8a-48c7-a354-2179f271734f">


[EWet Project - SDD](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-EWeT-Online-Intelligent-Email-and-Web-Template-Designer/files/10384642/EWet.Project.-.SDD.pdf)

# 1. Introduction

## 1.1 Purpose of the document
The purpose of this document is to provide an outline and instructions for
creating an email template project. It will cover the process of creating an
email template from scratch, including designing the template, and testing the
template. Additionally, this document will provide a checklist to ensure the
template is optimized for email clients.

## 1.2 Scope of the software
The scope of this project is to develop a software that will allow users to easily
create and manage custom email templates. The software will include
features such as drag-and-drop design tools, pre-made template libraries, and
customization options. It will also include a database to store and manage
user-created templates. The software will be designed to be integrated with
existing email services and will support a variety of different email clients.
Additionally, the software will have a user-friendly interface and be accessible
on a variety of devices.

## 1.3 Overview of the software architecture
The software architecture for the project typically includes a server-side
component and a client-side component. The server-side component is
responsible for providing the user interface and sending the appropriate email
templates to the user. The client-side component is responsible for
rendering(act of submitting) the email template to the user’s browser and also
for providing the user with any necessary functionality. The server-side
component typically includes a web server and a database. The web server is
responsible for providing the user interface and handling requests from the
user. The database is used to store the email templates and other data
associated with the project. The client-side component typically includes
HTML, CSS, and JavaScript. HTML is used to create a structure for the email
template, as well as to define the content. CSS is used to define the style of
the email template. JavaScript is used to provide additional functionality such
as data validation, user authentication, and email template customization. The
software architecture for the project is designed to provide the user with a
seamless experience when sending emails. It is also designed to be
extensible and customizable so that users can create their own unique email
templates.

# 2. Requirements

## 2.1 Functional requirements
● Provide the ability to create custom email templates with a variety of text
styles, sizes, colors, and images.
● Allow users to save email templates for future use and edit them as needed.
● Provide the ability to preview email templates before sending.
● Ensure that email templates are optimized for web, mobile, and tablet
devices.
● Allow users to insert dynamic content into email templates for personalization.
● Implement security features to protect user data and prevent unauthorized
access.

## 2.2 Non-functional requirements
● Security requirements: All emails will be secure and encrypt data when
transmitting.

● Usability requirements: Emails will be user-friendly and easy to understand.

● Performance requirements: Emails will be sent and received quickly.

● Scalability requirements: The system will be able to handle large volumes of
emails.

● Reliability requirements: Emails will be sending and receiving reliably.

● Compatibility requirements: The system will be compatible with multiple
platforms and devices.

● Maintenance requirements: The system will be maintainable and updatable.

● Documentation requirements: All instructions and guidelines will be
documented.

## 2.3 Constraints and assumptions

### 2.3.1 Constraints
● The system will be mobile-responsive.

● The design will comply with current branding guidelines.

● The template will be compatible with major email clients.

● The system will be optimized for both desktop and mobile devices.

### 2.3.2 Assumptions
● The project will be created in C#,Javascript,HTML and CSS.

● The template will be tested for compatibility with major email clients.

● The system will be tested for responsiveness on various devices.

● The template will be able to support dynamic content.

# 3. Architecture

## 3.1 High-level overview of the software architecture
![image](https://user-images.githubusercontent.com/116385624/210111152-ff2d1475-d7c8-4901-8694-b5b11481db55.png)
(Figure 1 - Architecture Design)

## 3.2 Detailed description of the components and their

### interactions

Through the project website, our customer logs in and accesses various
functionalities. The user enters the template management part from the user
management section and engages in background communication with the online
services. The web services now circumvent the firewall in order to access the web
server. The client conducts email designs by granting access to the system, and then
sends the picture he has created with the aid of apis. The web server executes the
services in the background and connects to the database, allowing it to return to
template management again. This is how the software architecture that we created
functions.

We are going to implement our project as a Monolithic architecture. There are some
advantages and disadvantages of this model instead of choosing a more separate
approach. First of all, this approach presents us with an easy development process.
Also, our system should work with all of the sub-services and if any of them is
working our system should not respond to users at all by giving an error message.
The disadvantage of this system is if at any given time we want to change how the
email should be sent we should update the whole application and not just the email
sender service. However, if we create a bug or error while trying to update the email
sender service we should not be able to deploy the update. We are going to use an
external database service which is PostgreSQL. Also, the UI part should be
separated from the main system. If something terrible goes to the web service part,
we should somehow notify the users without letting them redirect any of the http
protocol error pages.

## 3.3 Diagrams or sketches of the architecture
![image](https://user-images.githubusercontent.com/116385624/211025001-765827cc-67c5-4e28-9cf6-504c0ed55e66.png)


(Figure 2 - Architecture Diagram)



# 4. Detailed Design

## 4.1 Detailed design of each component

### Component 1:

Header Detailed Design:

● The header should be a top bar that is visible at the top of the email
template.

● The header should contain a logo of the company in the left and the
company name in the center.

● The header should also contain a navigation bar with links to the
company website, contact information, and other important information.

● The header should also include a search bar and a "Sign Up" button.

### Component 2:

Main Content Detailed Design:

● The main content should be the primary focus of the email template
and should be clearly visible and prominent.

● The main content should include a headline and a brief summary of
the message the email is communicating.

● The main content should also include images, buttons, and other
interactive elements to encourage users to take action.

### Component 3:

Footer Detailed Design:

● The footer should be visible at the bottom of the email template and
should contain links to the company website, contact information, and
other important information.

● The footer should also include a link to the company’s social media
profiles and a link to the company’s blog.
![image](https://user-images.githubusercontent.com/116385624/210111423-6b92165c-f5ff-4a66-9bef-3e41c9950429.png)

(Figure 3 - Use Case Diagram)

### Use Case of  Sign Up 
![image](https://user-images.githubusercontent.com/116385624/211050174-538cd949-0537-4f78-9d2c-2065000f6ad6.png)

(Figure 4 - Use Case Diagram of Sign Up)

### Use Case of  Login

![image](https://user-images.githubusercontent.com/116385624/211050280-b19f1042-4202-4b64-8b0d-5a70ee76fbf4.png)

(Figure 5 - Use Case Diagram of Login)

### Use Case of Forget Password

![image](https://user-images.githubusercontent.com/116385624/211050499-0613594c-98ac-49e5-b6d9-fb0e8dfd49b8.png)

(Figure 6 - Use Case Diagram of Forget Password)

### Use Case of Send Authentication Code

![image](https://user-images.githubusercontent.com/116385624/211050707-c1a022df-6729-4f65-89bc-404b30928ff4.png)

(Figure 7 - Use Case Diagram of Send Authentication Code)

### Use Case of Save Template

![image](https://user-images.githubusercontent.com/116385624/211050832-18f0b0be-1d61-4c1d-bbb3-49ee9edc2b31.png)

(Figure 8 - Use Case Diagram of Save Template)

### Use Case of Drag & Drop

![image](https://user-images.githubusercontent.com/116385624/211051175-a809500d-a972-46dd-9483-bddfa30118fb.png)

(Figure 9 - Use Case Diagram of Drag & Drop)

### Use Case of Edit Existing Template

![image](https://user-images.githubusercontent.com/116385624/211051288-26ef8147-3029-4913-848c-383203481131.png)

(Figure 10 - Use Case Diagram of Edit Existing Template)

### Use Case of Send E-mail

![image](https://user-images.githubusercontent.com/116385624/211051380-8fc8c3c1-13ef-41c6-93fb-7b8fba45ac7d.png)

(Figure 11 - Use Case Diagram of Send E-mail)

### Use Case of Create Template

![image](https://user-images.githubusercontent.com/116385624/211051476-f0be6802-51b1-4ab2-84e0-4fc8ee610f2a.png)

(Figure 12 - Use Case Diagram of Create Template)

### Use Case of View Template

![image](https://user-images.githubusercontent.com/116385624/211051577-85f21378-bd94-45b3-b6a1-b6f0b8cd1dc7.png)

(Figure 13 - Use Case Diagram of View Template)

### Use Case of Select Template

![image](https://user-images.githubusercontent.com/116385624/211051644-b3bce1cd-7543-4ffa-83bb-9d164acf90d7.png)

(Figure 14 - Use Case Diagram of Select Template)

### Activity Diagram of Before Login

![activity diagram önce](https://user-images.githubusercontent.com/116385624/211603218-d9ba0454-51fa-4bd8-83f6-99634e0597ab.jpeg)

(Figure 15 - Activity Diagram of Before Login)

### Activity Diagram of AfterLogin

![activity diagram sonra](https://user-images.githubusercontent.com/116385624/211603674-62983f0c-37c7-4785-94e6-982ffe267fe8.jpeg)

(Figure 16 - Activity Diagram of AfterLogin)


## # 4.2 Interfaces between the components
Interface 1: The Project Management System (PMS) will be used to manage
the entire Email Template project. The PMS should have features to track the
progress of the project, assign tasks to team members and monitor their
performance, manage the budget and resources allocated to the project, and
generate reports on the project's progress. Interface 2: The Email Template
Designer will be used to design the Email Template. The Designer should
provide features to create and customize the design of the Email Template,
integrate with the PMS to track progress and assign tasks to team members,
and collaborate with them to discuss and review the design elements.
Interface 3: The Email Template Testing Tool will be used to test the Email
Template. The Testing Tool should provide features to test the Email Template
across different browsers and devices, and generate reports on any bugs or
errors found during the testing process. Interface 4: The Email Template
Deployment Tool will be used to deploy the Email Template. The Deployment
Tool should provide features to deploy the Email Template to the target
platform, and generate reports on the performance and usage of the Email
Template after deployment.

## 4.3 Data structures and algorithms used
Data Structures:
- Arrays
- Hash Tables
- Linked Lists
- Trees
- Graphs

Algorithms:

- Searching algorithms (Binary search, linear search, etc.)
- Sorting algorithms (Insertion sort, bubble sort, etc.)
- Pattern matching algorithms (KMP algorithm, Rabin-Karp algorithm, etc.)
- Dynamic programming algorithms (Longest common subsequence, etc.)
- Graph algorithms (Dijkstra’s algorithm, A* algorithm, etc.)
- Greedy algorithms
- Divide and Conquer algorithms

# 5. User Interface Design

## 5.1 Description of the user interface

The user interface language of the platform will be English, it includes Home, About, Contact
Us, Sign In and Sign up page navigation buttons (see Figure 1). The Home page includes
the main Pre-introduction about the project, why choose us etc. The About page covers the
information about the team project and their backgrounds with experiences. Sign up first and
create a profile which contains username and password. We need users' personal
information (Name, Surname, industry etc.) and do not need this step if already registered.
There is a database behind the project which saves the username information in order not to
have the same username. In sign in page the user needs to fill his/her username or email
and the password in order to login, if the user has forgotten the password there is forgot
password button, when clicking to that button, the system sends code to the user’s email in
order to recover and set a new password again, after signing in the user will see his/her
profile. There will be a section on our platform where we can access sample designs, also
the project has artificial intelligence that gives a hint about the design.The email newsletter
builder will be web-based and accessible from any modern web browser. Users will be able
to create a new newsletter by selecting a template and dragging and dropping blocks into
the template. Users will be able to customize the appearance of each block by changing the
font size, font color, and background color. Users will be able to reorder the blocks by
dragging and dropping them into the desired position. Users will be able to delete blocks by
clicking a delete button. Users will be able to preview the newsletter as they build it. Users
will be able to save their newsletter for later editing by clicking a save button. Users will be
able to load a saved newsletter by selecting it from a list of saved newsletters.

## 5.2 Mockups or sketches of the user interface
![image](https://user-images.githubusercontent.com/116385624/210111305-fdb512fd-e7ab-4001-8387-6107a73fd20d.png)

(Figure 17 - Sample Sign up Page)

![image](https://user-images.githubusercontent.com/116385624/210111322-5145f8d3-f2b1-4c9b-9691-1a7ea2306ec6.png)

(Figure 18 - Sample Sign in Page)

![image](https://user-images.githubusercontent.com/116385624/210111367-ff2e28db-1325-4f99-80d9-0eade28fc8c8.png)

(Figure 19 - Sample Drag & Drop Basic Page)

![image](https://user-images.githubusercontent.com/116385624/210111390-00d083dd-4075-49cb-8ae3-f1ceeccfac3d.png)

(Figure 20 - Sample Drag & Drop Structre Page)

![image](https://user-images.githubusercontent.com/116385624/210111414-10471d71-1a9b-4c9a-a6c7-10871ea0d800.png)

(Figure 21 - Sample Drag & Drop Settings Page)



# 6. Implementation

## 6.1 High-level description of the implementation plan

As a goal, we want users to make easy, simple, dynamic and innovative designs in
this project. While doing these things, we want users to use our very simple and convenient
application and experience the convenience of the application. Since this project is a
comprehensive and complex one, teamwork is important. We should do our necessary
studies and research as a team. While developing the project, we must also improve
ourselves. Timing and planning are very important in this process. Team members master
their responsibilities.

1- Determining the purpose of the project and acting in this direction.
2- Determining the scope of the project and not going beyond this scope.
3- Scheduling of the project and process control.
4- To be aware of the competence and responsibility of the team members.

## 6.2 Dependencies and external libraries

Various frameworks and libraries will be used in this project. The .NET framework
comes at the beginning of these libraries. The .NET framework is a very useful and familiar
framework for software developers. It is also ideal for the requirements of this project.
Besides that, JavaScript etc. it will be used on platforms. There will also be database
requirement and hosting requirement.

## 6.3 Development and testing environment

Our development and testing environment will be on the web environment. In this
context, our development environment will be visual studio, which most engineers use. In
this environment, we can already make the necessary improvements and we will also carry
out the necessary tests. In addition, since it is a Web-based project, the necessary database
tests, web tests can also be easily developed and tested.

# 7. Testing



The goal of this strategy is to ensure that the email template is correctly formatted and
displays correctly on various devices and email clients.

● Automated Testing: Automated testing will be used to check the syntax of the HTML,
CSS and other code used in the template. Automated testing will also be used to
check the template against various devices and email clients to make sure that it is
correctly formatted and displays correctly.

● Manual Testing: Manual testing will be used to thoroughly test the email template.
This will include testing the template on different devices and email clients to make
sure that it displays correctly and is correctly formatted. It will also include testing for
any potential bugs or errors.

● User Acceptance Testing: User acceptance testing will be used to get feedback from
the users on the usability of the template. This will include testing for any potential
issues that could arise from using the template.

● Performance Testing: Performance testing will be used to make sure that the
template performs as expected in various email clients and devices. This will include
testing for loading times, functionality, and any potential issues that could arise from
using the template.

## 7.2 Description of the different types of tests

test methodologies

End-to-end (E2E) testing and unit testing are two popular methods for testing Razor
components:

Unit testing: are written using a unit testing library that offers the following:

● Depiction of components.

● Checking the output and condition of a component.

● Triggering of life cycle procedures and event handlers

● Declarations that the behavior of a component is correct.

E2E testing: A test runner automates a browser instance while running a Blazor program
that contains the CUT. Through the browser, the testing tool examines and engages with the
CUT.

Only the Razor/C# component is used during unit testing. Services and Jsinterp are
examples of external dependencies that need to be mimicked. In E2E testing, the Razor
component and all of its supporting infrastructure, like as CSS, JS, the DOM, and browser
APIs, are all included in the test. The size of the test is described by their scope. The speed
of the tests is often influenced by test scope. Unit tests often execute in milliseconds and run
on a portion of the app's subsystems. E2E tests, which examine several of the app's
subsystems, can take a while to finish. Additionally, unit testing grants access to the CUT
instance, enabling inspection and confirmation of the internal state of the component.

![image](https://user-images.githubusercontent.com/116385624/210111495-36a2342f-a422-4978-a1ac-a53936d24574.png)

Figure 22 - the difference between the two testing approaches)

![image](https://user-images.githubusercontent.com/116385624/210111523-9398db0d-4f65-4910-bf17-b03ed301daae.png)

(Figure 23 - Choose the most appropriate test approach)

## 7.3 Test plan and test cases

### 1. Objective:

The objective of this test plan is to evaluate the functionality of the email template project.

### 2. Scope:
 
This test plan will cover the functional and non-functional aspects of the email template project.

### 3. Assumptions:

It is assumed that the project is developed in accordance with the requirements and specifications.

### 4. Test Environment:

The test environment will include the following:

• Operating System: Windows 10 

• Browser: Chrome 

• Database: MySQL 

• Programming Language: HTML, CSS, JavaScript

### 5. Test Strategy:

The test strategy will include the following:

• Functional Testing: This will include testing the functionality of the project.

• System Testing: This will include testing the performance and scalability of the project.

• User Acceptance Testing: This will include testing the user experience of the project.

• Regression Testing: This will include testing the changes made to the project.

### Test Cases

### 1. Functionality Testing:

• Verify that the email template is able to send and receive emails.

• Verify that the email template is able to create and edit emails.

• Verify that the email template is able to manage contacts.

• Verify that the email template is able to create and manage folders.

### 2. System Testing:

• Verify that the email template is able to handle large volumes of emails.

• Verify that the email template is able to handle multiple users and accounts.

• Verify that the email template is able to handle large attachments.

• Verify that the email template is able to handle multiple languages.

### 3. User Acceptance Testing:

• Verify that the user interface is easy to use and intuitive.

• Verify that the user is able to navigate the email template easily.

• Verify that the user is able to customize the email template according to their needs.

• Verify that the user is able to search for emails quickly and easily.

### 4. Regression Testing:

• Verify that the changes made to the email template are functioning as expected.

• Verify that the changes made to the email template do not affect the existing functionality.

• Verify that the changes made to the email template do not cause any errors or glitches.

• Verify that the changes made to the email template do not impact the performance of the project.


# 8. Maintenance

## 8.1 Description of the plan for maintaining and updating the software

Feedback will be received from users after this project is started to be used. Thanks to
these feedback, there may be changes that we will make. Updates will be made according to
the request of the users. We will also follow the conditions and technological developments
at that time and make the necessary updates to keep up with the demands and technology.
We think that we should do it in a way that users experience the least victimization in
updates. In this direction, updates will be made in accordance with technological
developments and user demand.

## 8.2 Description of the process for tracking and fixing bugs

As we have already mentioned in this regard, we will have tests. After the errors
encountered in the testing process are corrected, it will be made available for use. After the
program is started to be used, templates will be used for users to make feedback. After the
user sends the error that encountered directly to us, an error correction will be made later. In
the case of errors not specified by the user, we will have the opportunity to correct the errors
thanks to our regular testing stages. We will increase our error resolution quality by
recording and prioritizing errors.

# 9. Conclusion

## 9.1 Summary of the design

The project's aim is to create an email template that is easy to customize and use for a variety of purposes. The template will include an attractive design, a logical layout, and a clear structure. It will also be device-responsive and accessible, allowing it to be used on both desktop and mobile devices. The template will include features such as a customizable header, footer, and body; a variety of fonts and colors; and a content management system. The end goal is to create an email template that is easy to customize, use, and maintain, while also being visually appealing and effective.

## 9.2 Open issues and future work

### Open Issues:

1. Improving the design of the email template to make it more visually appealing.

2. Optimizing the code to make sure the email template is responsive across different devices.

3. Adding more features to the email template, such as social media icons, clickable links, images, etc.

### Future Work:

1. Integrating the email template with an email marketing platform to allow users to easily send out emails.

2. Creating additional templates to cater to different audiences.

3. Developing a feature that would allow users to customize the template with their own colors, fonts, and images.






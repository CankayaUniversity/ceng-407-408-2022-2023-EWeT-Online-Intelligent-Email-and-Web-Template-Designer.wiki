

[EWET PROJECT - SRS](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-EWeT-Online-Intelligent-Email-and-Web-Template-Designer/files/10384768/EWET.PROJECT.-.SRS.pdf)


# 1. Introduction 
## 1.1 Purpose
Today, technological products are designed to meet many needs of people. With the advent of these technological products, desktop or mobile applications have also been developed to control them. Design and display are important and valuable for companies and users. For many companies and users, making email templates is difficult and expensive. The goal of this project is to save companies and users from expensive transactions and to make it easy to make designs that are made with difficulty. That's why companies and users need an online email template designer. This project includes the drag-and-drop method, making different and practical designs easier. It also makes suggestions about the template that should be made with the help of artificial intelligence.

## 1.2 Scope
In this project, it aims to make the mail platform, which is used by companies and many people in daily life and to provide this dynamically, with templates. Our project will stand out not only with the templates but also with the drag-and-drop method. It allows users to quickly and beautifully design a template with drag and drop. In addition, it makes suggestions about mail templates created with the help of artificial intelligence and helps users with these features.

## 1.3 Definitions, acronyms, and abbreviations
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-95c0b74f-7fff-22c6-deda-3bbfffacb815"><div dir="ltr" style="margin-left:0pt;" align="left">

Term | Definition
-- | --
Actor | An actor can be a user, or hardware that interacts with the system.
Microsoft | Windows is an operating system designed by Microsoft. The operating system is what allows the user to use a computer.
C# | C# (pronounced see sharp) is a general-purpose, high-level multi-paradigm programming language.
Microsoft SQL | Microsoft SQL Server™ is an enterprise-wide relational database management system that allows data to be stored safely and in integrity and accessed by multiple users at the same time.
JavaScript | Java is both a programming language, a computing platform, and an application execution software.
Python | Python is a computer programming language often used to build websites and software, automate tasks, and conduct data analysis.

</div></b><!--EndFragment-->
</body>
</html>

# 2. Overall description
## 2.1 Product perspective 
The Email Template project is a great way to easily create and send emails that look professional, modern, and brand-driven. With this project, users can quickly and easily create email templates that are visually appealing and tailored to their specific needs. Plus, users can customize their emails with dynamic content, images, and branding elements. The comprehensive drag-and-drop editor makes it easy to customize emails with minimal effort. With this project, users can leverage existing templates or create their own to quickly create emails that look great and are tailored to their brand.

## 2.2 Product functions
Create Email Template: This function should allow users to create and design an email template for their specific project. The template is able to incorporate custom HTML and CSS code, as well as any graphics or images that the user wishes to include.
Test Email Template: This function will allow users to test their email template before they send it out. This will include sending a test email to the user’s own email address and ensuring that the template renders correctly in different email clients.
Personalize Email Templates: This function will allow users to personalize their email template with customer data. This includes the ability to automatically fill in fields such as the customer’s name, company name, and other relevant data.
Automate Sending of Email Templates: This function will allow users to automate the sending of their email templates. This would include the ability to schedule emails to be sent out at certain times, as well as the ability to set up triggers that send out emails based on certain conditions.
Analyze Email Template Data: This function will allow users to track and analyze data related to their email templates. This would include the ability to track open rates, click-through rates, and other metrics.

## 2.3 User characteristics 
User Characteristic: This project is user-friendly, it has a convenient and straightforward interface that does not require much information. The user should have at least a little knowledge of the email template project, including how to create and customize templates, as well as how to test and distribute templates. They should be able to quickly and accurately identify possible problems with the template design and fix them. Artificial intelligence will be used in the project, the user must learn to operate it. The user needs to learn how to create a template with drag-and-drop logic in the project. Although the project is suitable for the use of children, it is developed for adults. As a result, the project needs to be discovered, but there is no need for extra training.

## 2.4 Constraints
The email template is designed to be mobile-friendly and optimized for all major email clients. The template is designed with accessibility in mind, ensuring that all users can access and use the template.The template is designed to be easily customizable with the ability to add images, videos, and other content.
The template with a focus on user experience, ensuring that the template is easy to use and navigate. The template is designed to be easily integrated with email marketing software. The template is designed with a clear and concise call-to-action. The template is designed to be compatible with all major email clients. The template is designed to be optimized for search engines. At the point of security; The project will be a secure site in HTTPS protocol standards. The POSTGRESQL DBMS Database that we will use in the background will minimize the security vulnerabilities of the project. Thanks to the virtual server where daily backups are taken, user data will always be safe.

## 2.5 Assumptions and dependencies
Assumptions:
The email template project will be developed using C#, HTML, CSS,        and JavaScript.
The email template is compatible with all major email clients.
The email template is responsive and mobile-friendly.

Dependencies:
Access to an email client testing tool. 
Access to a web development environment.
Knowledge of HTML, CSS, and JavaScript.
Access to email client documentation.
POSTGRESQL DBMS will be used

# 3. Specific requirements
## 3.1  Functional requirements

### 3.1.1 User Interface
The user interface language of the platform will be English, it includes Home, About, Contact Us, Sign In and Sign up page navigation buttons (see Figure 1). The Home page includes the main Pre-introduction about the project, why choose us etc. The About page covers the information about the team project and their backgrounds with experiences. Sign up first and create a profile which contains username and password. We need users' personal information (Name, Surname, industry etc.) and do not need this step if already registered. There is a database behind the project which saves the username information in order not to have the same username. In sign in page the user needs to fill his/her username or email and the password in order to login, if the user has forgotten the password there is forgot password button, when clicking to that button, the system sends code to the user’s email in order to recover and set a new password again, after signing in the user will see his/her profile. There will be a section on our platform where we can access sample designs, also the project has artificial intelligence that gives a hint about the design.The email newsletter builder will be web-based and accessible from any modern web browser.
Users will be able to create a new newsletter by selecting a template and dragging and dropping blocks into the template.
Users will be able to customize the appearance of each block by changing the font size, font color, and background color.
Users will be able to reorder the blocks by dragging and dropping them into the desired position.
Users will be able to delete blocks by clicking a delete button.
Users will be able to preview the newsletter as they build it.
Users will be able to save their newsletter for later editing by clicking a save button.
Users will be able to load a saved newsletter by selecting it from a list of saved newsletters. 

![UID](https://user-images.githubusercontent.com/105982550/208035718-7cfcd98a-87cd-4b8f-b807-e448455d30ea.png)

### 3.1.2 Hardware Interfaces
The hardware interface for the project will include all of the necessary equipment needed to construct and deploy the template. This would include a computer, keyboard, mouse, monitor, printer, and any other peripheral devices. Additionally, any necessary software such as an email server, HTML editor, or graphics software would need to be acquired. It also includes the necessary connections to link the template to the email server and any other web servers that are necessary for the project. This would include a network cable, modem, router, and any other related components. Finally, the hardware interface should be set up to allow for any necessary maintenance or updates to be performed on the template. This would include establishing a secure connection to the email server or web server to allow for any modifications or updates to be made. It should also include any necessary backups or backups of the template so that it can be restored if necessary.


### 3.1.3 Functional Interface

Software Interface

This software interface will allow you to create and manage email templates for your organization.
To get started, you will need to create a new template. You can do this by clicking the "Create Template" or "Explore Templates" button. This will open a new window where you can enter the details of your template or will give you access to existing templates.
Once you have created your template, you can preview it by clicking the "Preview" button. This will open a new window where you can see what your template will look like when it is sent out or using the "send" button, which you can send directly without previewing your template, is among the options of the project.
You can also edit your old or ready-made templates by clicking the "Edit" button. This will open a new window where you can make changes to your template.
When you are finished editing your template, you can save it by clicking the "Save" button. This will save your template to the database and back it up.
Finally, you can send out your template by clicking the "Send" button. This will open a new window where you can enter the details of who or to whom you want to send the template to.

## 3.2  Performance requirements
The performance requirements of this project must be joined in order to ensure that the email template is successful. Specifically, the server would have a response time of less than one second, the email will be able to be sent and read in all major email clients, the email will be optimized for both mobile and desktop devices, the template supports HTML, CSS, and JavaScript, and the template passes all spam filter tests. Additionally, the code is optimized for speed, and the template will be tested to verify its compatibility with various browsers. Lastly, the email template will be optimized to reduce load times and should be tested to ensure that all images, videos, and other media are loading properly.

## 3.3  Design constraints
The project is designed to be responsive and display correctly across all devices and email clients. The design will be optimized for mobile devices, ensuring that all content is easily readable and interactive on small screens. All text content will be concise and easy to read, avoiding long paragraphs and using bullet points where appropriate. It includes an unsubscribe link at the bottom of the message for users who wish to opt-out of receiving future emails.

## 3.4  Software system attributes
Customizable: Ability to customize email templates to match the branding of the organization.
Responsive: Ability to create responsive email templates that will render correctly across multiple devices and email clients.
Automation: Ability to automate the sending of emails using drag and drop.
Analytics: Ability to track email performance metrics such as open rates, click-through rates, and unsubscribe rates.
Personalization: Ability to personalize emails with dynamic content based on user data or preferences.
Testing: Ability to test email templates for accuracy and compatibility across multiple email clients and devices before sending them out.

# 4. Conclusion
This study aims to create a template for the mail platform. This is to ensure that creating templates is easy and convenient. Thanks to its easy interface, even those who do not know the software will be able to create templates easily.

# 5. References
https://www.cuit.columbia.edu/sites/default/files/content/Web%20Application%20Security%20Standards%20and%20Practices.pdf

https://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/12/SRS-ieee-830-1998.pdf





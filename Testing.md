# Testing
## User Acceptance Test Scenarios
###Administrator: 
1. Admin is able to view and edit all accounts and their personal information.
2. Admin is able to view all the chat history.
3. Admin can see connections between other users.  




###User: 
1. User will be able to View and Edit their own personal information.
2. User will be able to send messages to other users.
3. User will be able to add connections to their network.
4. User will be able to view a list of people they know.
5. The user will be able to receive emails with updates to their profile.
6. The user will be able to add skills they have and recommend other’s skills.
## Unit Test Scenarios
Edit/View Personal Information Checklist:
Value
Name
Age
Location
Photo
Contact Information
Attempt to change name










Leave the page and verify that name change was instantiated










Email was sent to user with change notification?










Other users can see the name change?










Other users are still connected to the changed user if they were before?










Changing name to the name of another person doesn’t cause problems?










User can see history of all past values?











Continued.
Value
Languages
Additional Information
Current Position
Education/Job/ Project/Award/ Course History
Skills
Attempt to change name










Leave the page and verify that name change was instantiated










Email was sent to user with change notification?










Other users can see the name change?










Other users are still connected to the changed user if they were before?










Changing name to the name of another person doesn’t cause problems?










User can see history of all past values?





















Connection System Checklist:
User can view their connections?


User can remove connections?


User can add connections?


Changes to connections are reflected in database?


Changes in connections are kept permanent?


If one user removed the other as a connection, both are not connected to eachother anymore?


Users get suggested connections by connections-of-connections?


Users get suggested connections by company connections?


Users can view additional information of people they are connected to?


Users cannot view additional information of people they are not connected to?


User can search for other users by all profile information fields?


User can block connection requests from others?


User can accept connection requests from others?


Upon receiving a connection request, an email is sent to the user?


Upon accepting a connection request, an email is sent to the original requester?



Admin Unit Test Checklist:
Admin can view information of all accounts?


Admin can edit information of all accounts?


Admin can see connections of all users?






Non-functional requirement Test Checklist:
No action takes longer than 5 seconds to show a response from the system?


All pages are HTTPS secure?


All passwords are salted and hashed?


You cannot view any data without first making an account?


System can be restored from backup within 24 hours of crash?


System can maintain 1000 connections?


No system maintenance task takes more than one hour?


User is only shown <= 6 recommended people at a time?





Regression testing plan:
In order to ensure that all changes to the code do not adversely affect any other part of the system, after each major fix we will go through the unit testing checklist and ensure that everything is still working as it should. 
Integration testing plan:
When we integrate the database into the web framework, we will have to ensure that all changes done on the web framework are mirrored in the database.  This will be done by going through the unit testing checklist after each change to the database or after changes to the integration of the database.
Due to the nature of the program, the integration of the web framework and the database will be done almost immediately.  Therefore, we will ensure that it works initially and keep checking it periodically with the unit test checklist.
Verification vs. Validation:
Verification:
Performing the unit test checklists will ensure that all functional requirements and non-functional requirements are met.
Validation:
Allowing the PLA/TA/Instructor/Class mates to use the site and receiving positive feedback will validate the site.

# CO550 LogBook 4 (20%)
## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

Scaffolding is a code generation framework for ASP.NET web applications. It is useful because it helps reduce the time it takes to develop standard data operations in projects by adding code that can interact with data models. It can quickly generate views and controllers based on the model present in the application.

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[[https://github.com/MaartenV94/CO550-WebApplications/tree/main/RazorCurrencyConverter/ContosoUniversityRazor/ContosoUniversityRazor]] 
[[https://github.com/MaartenV94/CO550-WebApplications/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Images/LB4%201.png]]
[[https://github.com/MaartenV94/CO550-WebApplications/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Images/LB4%202.png]]
[[https://github.com/MaartenV94/CO550-WebApplications/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Images/LB4%203.png]]

## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Overposting is an attack used on websites that use model-binding to a request. It is used to set values on the server that a developer did not expect to be set. To protect against it there are 3 options: 1) store ID in state on the server side. 2) Encrypt the ID and echo it back in the request. 3) Verify a user is authorised to edit the name.

## Task 4 (20 marks) – Sort and Filter

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[[https://github.com/MaartenV94/CO550-WebApplications/tree/main/RazorCurrencyConverter/ContosoUniversityRazor/ContosoUniversityRazor]]
 
Sorting by Enrolment date.
[[https://github.com/MaartenV94/CO550-WebApplications/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Images/LB4%204.png]]

Sorting by Last name.
[[https://github.com/MaartenV94/CO550-WebApplications/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Images/LB4%205.png]]

Filtering by name.
[[https://github.com/MaartenV94/CO550-WebApplications/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Images/LB4%206.png]]

Student Statistics.
[[https://github.com/MaartenV94/CO550-WebApplications/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Images/LB4%208.png]]

Creating a new student.
[[https://github.com/MaartenV94/CO550-WebApplications/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Images/LB4%207.png]]

## Task 5 (20 marks) – Tutorial Work

[Complete the steps outlined on the ASP.NET Razor Pages tutorial – Part 4:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/migrations?view=aspnetcore-6.0&tabs=visual-studio)

•	Migrations
•	Create a complex data model

Provide evidence of the following in the form of screenshots:

Migrations:
-	Database successfully dropped
-	Initial migration successfully created

[Complex Data Models Part 5:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/complex-data-model?view=aspnetcore-6.0&tabs=visual-studio)      
-	Demonstrate the addition of data annotations on the model
-	Show that times are no longer visible on the Student listings for “Enrollment date”
-	Show client-side validation working on the Create New Student page
-	Successfully create and apply a new database migration
-	Update existing entities and create all new entities specified in tutorial
-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach


Creating a new student.
[[https://github.com/MaartenV94/CO550-WebApplications/blob/main/RazorCurrencyConverter/RazorCurrencyConverter/Images/LB4%207.png]]

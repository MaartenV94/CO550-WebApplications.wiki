# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

1 - Git is a free open-source distributed version control system that tracks changes in the source code to help all developers to work on projects together.

2 - Commit takes a snapshot of the code during a particular time and is used to save changes to the local repository. Push is a command used to upload local repository content to a remote repository. Pull is used to fetch and download content from a remote repository and is also immediately updated in the local repository to match the content. 

3 - Clone is a command that is used to make a copy of a specific repository or branch at another location.

4 - Branching uses different versions of the same repository known as branches, which can be serve as independent lies of development.

5 - Pull requests allows one person to tell others the changes that they have pushed to a branch in a repository.

6 - An Issue is used to track their work on the repository. 


## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is the process of removing unnecessary data/characters from the source code and markup in the web pages and script files. This is used to help reduce loading times and increase bandwidth usage.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is a free open source, front-end development framework used for the creation of websites and web apps. It is extremely useful for building web interface layouts as it provides consistency throughout each project making it a very flexible tool for developers. It is built using the 'mobile-first' idea, the responsive grid system divides the screen into 12 equal columns and accommodates elements according the the screen size. It also works across every browser so is a great tool for developers to create mobile-friendly front-end interfaces. The bootstrap framework is a collection of CSS and JavaScript files, and features layout creation tools, classes for styling content, ready-made components and utility classes.

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

Building a user registration and login from scratch is very time consuming, prone to errors and has the potential of the security of the web project and data being compromised. The identity framework already exists for user registration and login purposes and can support external login providers like Google and Facebook. 

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

The question mark means that the attribute is a nullable value, meaning that specific attribute is not essential for the method to function.

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers. 
2. Razor syntax, Using C# mixed with html in your Views/Pages?
3. The MVVM design pattern used by Razor Pages
4. Explain Dependancy Injection

1 - MVC is a design pattern that specifies that an application consists of a data model, presentation information and control information. Model - The model code reflects real world things and can hold raw data or define essential components of your app. View - View code is made up up of all functions that directly interact with the user. Controller - The controller code acts as a connection between the model and the view, receiving user input and deciding what to do with it.

2 - Razor is a markup syntax that lets users embed server-based code into webpages, the razor syntax consists of Razor markup, C# and HTML. Razor supports C# and uses the @ symbol to transition from HTML to C#. Razor also evaluates C# expressions and renders them in the HTML output. 

3 - The MVVM (Model, View, ViewModel) pattern is applied to applications where the presentation and model share the same layer. One of the main features of MVVM is that the view is updated automatically to reflect changes to the underlying model.

4 - Dependency injection is a design pattern in which an object or function receives other object or functions that it depends on.
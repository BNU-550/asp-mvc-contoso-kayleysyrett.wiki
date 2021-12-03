## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

ASP.NET Core 5.0 MVC Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-mvc-contoso-kayleysyrett.git

![SS](https://user-images.githubusercontent.com/73078305/139502499-4a07d27f-0afe-4c12-b3dd-33483b870c99.JPG)
![SS2](https://user-images.githubusercontent.com/73078305/139502503-20b53dc7-63e4-4476-8eb5-c49a62fd9af2.JPG)
![SS3](https://user-images.githubusercontent.com/73078305/139502505-45f3a420-ec75-4823-8c44-bce84458ecf5.JPG)
![SS5](https://user-images.githubusercontent.com/73078305/139502507-6a714deb-300c-40a3-ae11-76cc91acb5a1.JPG)
![SS34](https://user-images.githubusercontent.com/73078305/139502508-2e440db5-e9e6-4a7a-b8da-f8cbab82b623.JPG)

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

Partech.nl. 2021. Introduction to Entity Framework. [online] Available at: <https://www.partech.nl/en/publications/2020/11/introduction-to-entity-framework#> [Accessed 20 November 2021].

Main benefits of EF: 

- Less development time and cost 
- Provides auto-generated code and allows developers to visually design models and mapping of databases.
- It allows easy mapping of Business Objects.
- It helps to perform fast CRUD operations in .NET Applications.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First
- Code First

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

- Database First - is where the model is created from an existing database. It is stored as an .edmx file where the classes are generated. The model is able to be viewed and also changed in the entity framework designer. This process is an alternative to model and code first, the model codes are created via the database and is a direct link between the database and the controller. 

- Model First - is where the model is created via the entity framework designer and after that a database schema is generated. The entities, relationships and inheritances are created and after that the database is generated from the model. 

- Code First - This is where the database is not created first and the database design is able to happen after the writing of entity classes and their properties. 


## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

Code first - generating the DB from our code. 
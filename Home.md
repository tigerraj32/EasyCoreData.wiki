It is often consider Core Data as difficult choice  while we need persistence storage for iOS application because the learning curve involve in core data is large. But, Core Data is the best one to use for non-trivial data storage. It can reduce the memory overhead of your app, increase responsiveness, and save you from writing a lot of boilerplate code. One thing developers need to know about the Core Data is "Core Data is not Database" meaning  Core Data uses  SQLite database as the  default persistent store on iPhone, Core Data is not a relational database. It is actually a framework that lets developers store (or retrieve) data in database in an object-oriented way.



Ok that's it about the theory. As the title suggest I want to make this tutorial very easy to use Core Data into the application without understanding the deep detail on the subjective part of Core data.  If some one would like to learn more about Core Data , then you can follow What is Core Data .



In this tutorial I will cover CRUD (Create, Read, Update and Delete) operation and search  through Core Data  as every developer wish to implement when using data persistency.  For this I am going to take you with a sample iOS application which will uses all CRUD operation and Search. This application allows user  to

Create Student name and student ID
List or Read Students from persistence storage
Update Student name and Student ID
Delete one Students or all student
Search for particular student.




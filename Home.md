### Welcome to the Supermarket wiki!
Hi All,

Supermarket is a simple **CRUD **annotation base web application developed using Maven, Spring MVC and Hibernate 


This project use Maven to create a simple Java project structure, and demonstrate how to use Hibernate in Spring framework to do the data manipulation works(insert, select, update and delete) in MySQL database.

### Following technologies being used
* Spring 4.2.1.RELEASE
* Hibernate 4.3.7.Final
* MySQL Server5.1.10
* Maven 3
* JDK 1.8
* Eclipse Mass 

First of all you need to have a good understanding on the project structure.If you wish to create the project in your own by referring the information in this wiki you can use two approaches to create it 
* Directly create Maven web Project 
* Create Dynamic web project and update it into Maven project 

### Project Structure 

![](https://raw.githubusercontent.com/RigorProject/Supermarket/master/UIs/ProjectStructure.PNG)

Here we have to add Spring, Hibernate and MySQL into the project as dependencies (Our build automation tool Maven will handle the dependencies .If you need to read more on Build tool view this [article](http://thaalakaz.blogspot.com/) )

Now it's the right time to read our POM file (_A **Project Object Model** or POM is the fundamental unit of work in Maven. It is an XML file that contains information about the project and configuration details used by Maven to build the project_.)

![POM](https://github.com/RigorProject/Supermarket/blob/master/UIs/POM1.PNG)
![POM](https://github.com/RigorProject/Supermarket/blob/master/UIs/POM2.PNG)
![POM](https://github.com/RigorProject/Supermarket/blob/master/UIs/POM3.PNG)

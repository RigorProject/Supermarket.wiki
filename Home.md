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

### Prerequisites for this course

This is not a beginner level implementation so before working with this project you must have some basic understanding about 
* Java
* Spring MVC 
* Hibernate 
* Maven 
* MySQL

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

As some configurations of our project  based on annotations here we have no web.xml and dispatcher-servlet.xml (front controller) inside the project.All the configurations simply happening through the java classes(Configuration Package).

![](https://github.com/RigorProject/Supermarket/blob/master/UIs/Process.PNG)


**Spring’s dispatcher servlet**: acts as a front controller between the Spring application and its clients. The dispatcher servlet intercepts all requests coming to the application and consults the Handler Mapping for which controller to be invoked to handle the requests.

**Handler Mapping**: is responsible to find appropriate controllers that handle specific requests. The mapping between request URLs and controller classes is done via XML configuration or annotations.

**Controller**: is responsible to process the requests by calling other business/service classes. The output can be attached to model objects which will be sent to the view. To know which view will be rendered, the controller consults the View Resolver.

**View Resolver**: finds the physical view files from the logical names.

**View**: physical view files which can be JSP, HTML, XML, Velocity template, etc.

(For more information read this [article](http://www.codejava.net/frameworks/spring/spring-mvc-beginner-tutorial-with-spring-tool-suite-ide))

### Configuring Hibernate 
As the first step create empty schema called **supermarket_db**

Now we must look at our hibernate configuration xml file which is located inside the resources folder 
(**hibernate.cfg.xml**)

![Hibernate Configuration](https://github.com/RigorProject/Supermarket/blob/master/UIs/hibernateconfiguration.PNG)

Let's see some important properties we have to configure

* **hibernate.dialect**  : This property makes Hibernate generate the appropriate SQL for the chosen database.
* **hibernate.connection.driver_class** : The JDBC driver class.
* **hibernate.connection.url** : The JDBC URL to the database instance.
* **hibernate.connection.username** : The database username.
* **hibernate.connection.password** : The database password.
* **hibernate.connection.pool_size** : Limits the number of connections waiting in the Hibernate database connection pool.
* **hibernate.connection.autocommit** : Allows autocommit mode to be used for the JDBC connection.

For more information read this [tutorial](http://www.tutorialspoint.com/hibernate/hibernate_configuration.htm)

Please make sure that you have cahange **hibernate.connection.username, hibernate.connection.password** into your databse username and password (if you forget to do this your application won't work :+1: )

I think it's a right time to look at what **hbm2ddl.auto**  property does 

hibernate.hbm2ddl.auto Automatically validates or exports schema DDL to the database when the SessionFactory is created. With create-drop, the database schema will be dropped when the SessionFactory is closed explicitly.

e.g. validate | update | create | create-drop
So the list of possible options are,

* **validate**: validate the schema, makes no changes to the database.
* **update**: update the schema.
* **create**: creates the schema, destroying previous data.
* **create-drop**: drop the schema at the end of the session.
These options seem intended to be developers tools and not to facilitate any production level databases, you may want to have a look at the following question;

If you wish to have some more information about the hibenate.hbm2ddl.auto property you can read these stackoverflow questions [Q1](http://stackoverflow.com/questions/221379/hibernate-hbm2ddl-auto-update-in-production) and [Q2](http://stackoverflow.com/questions/438146/hibernate-hbm2ddl-auto-possible-values-and-what-they-do)

You may wonder :-0 why I am talking about this property this much, , reason is that if you set this property value into _create _when the we run the application it will destroy the existing data every time and creates new schema and if we set it to _update_ it'll only update the existing schema.
So my suggestion is when you run this application for the first time set this property value to **create** and afterward you can change the value into **update**

Below the property tags you can see set of tags called **mapping**. inside our mapping tag there is an attribute called "class" but in older way this mapping tag contains  (_mapping resource="product.hbm.xml"_) ,resource attribute which contains the name to [XML mapping file](http://www.tutorialspoint.com/hibernate/hibernate_configuration.htm) of the class ,in older way an Object/relational mappings are usually defined in an XML document. This mapping file instructs Hibernate how to map the defined class or classes to the database tables

Instead of using Hibernate XML mapping for model class , we embed JPA annotations directly into the model class as follows
This is the entity class for product

![Product Entity Class](https://github.com/RigorProject/Supermarket/blob/master/UIs/P1.PNG)
![Product Entity Class](https://github.com/RigorProject/Supermarket/blob/master/UIs/P2.PNG)
![Product Entity Class](https://github.com/RigorProject/Supermarket/blob/master/UIs/P3.PNG)

Here you can see 4 major annotations that we have used

* **@Entity** : which marks this class as an entity bean
* **@Table**  : Here we can give a unique name for our table 
* **@Column**: This annotation is used to specify the details of the column to which a field or property will be mapped
* **@Id**     : By default, this annotation will automatically determine the most appropriate primary key generation strategy to be used  
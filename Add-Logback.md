Hi All,

Here I'm simply going to explain how to add logback into your project.Follow the steps given below 

Go to you POM.xml file and add below codes into it### 

![](https://raw.githubusercontent.com/RigorProject/Supermarket/master/UIs/POM4.PNG)
![](https://raw.githubusercontent.com/RigorProject/Supermarket/master/UIs/POM5.PNG)

These are the dependencies that you need to add before using logback in your system 

### Now you need to add logback.xml file
Simply go to your resources folder where your hibernate.cfg.xml located and create a new xml file called logback.xml.Content of the file should be like below 
![Logback.xml](https://github.com/RigorProject/Supermarket/blob/master/UIs/logback.PNG)

I will explain the need and utilization of each later and don't forget to do MAVEN UPDATE before further proceed 

Refer this article to understand about the Architecture of Logback
http://logback.qos.ch/manual/architecture.html




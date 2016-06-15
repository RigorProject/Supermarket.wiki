Hi All,

When you deal with our code (until FINAL C) you may find ,for product entity there is a productDTO .I think it will be better to discuss more on DTO.Now I am going to share one answer that I preferred most in Stackoverflow 


DTO is a pattern and it is implementation (POJO/POCO) independent. DTO says, since each call to any remote interface is expensive, response to each call should bring as much data as possible. So, if multiple requests are required to bring data for a particular task, data to be brought can be combined in a DTO so that only one request can bring all the required data. Catalog of Patterns of Enterprise Application Architecture has more details.

Are Data Transfer Objects an out dated concept?
No, since DTO is a fundamental concept.

Here are some articles that you can refer more on it
http://stackoverflow.com/questions/30746894/dtos-with-different-granularity
http://stackoverflow.com/questions/2680071/dto-or-domain-model-object-in-the-view-layer
http://stackoverflow.com/questions/5722036/how-to-use-dto-in-jsf-spring-hibernate/5722956#5722956


When we read the best practices in Hibernate 
In this article https://docs.jboss.org/hibernate/orm/3.5/reference/en/html/best-practices.html it mention below information there 


Use the open session in view pattern, or a disciplined assembly phase to avoid problems with unfetched data:
Hibernate frees the developer from writing tedious **Data Transfer Objects (DTO)**. In a traditional EJB architecture, **DTOs** serve dual purposes: 

* 1. first, they work around the problem that entity beans are not serializable.
* 1. second, they implicitly define an assembly phase where all data to be used by the view is fetched and marshalled into the **DTOs** before returning control to the presentation tier.

 Hibernate eliminates the first purpose. Unless you are prepared to hold the persistence context (the session) open across the view rendering process, you will still need an assembly phase. Think of your business methods as having a strict contract with the presentation tier about what data is available in the detached objects. This is not a limitation of Hibernate. It is a fundamental requirement of safe transactional data access.
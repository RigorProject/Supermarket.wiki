Hi All,

When you deal with our code (until FINAL C) you may find ,for product entity there is a productDTO .I think it will be better to discuss more on DTO.Now I am going to share one answer that I preferred most in Stackoverflow 


DTO is a pattern and it is implementation (POJO/POCO) independent. DTO says, since each call to any remote interface is expensive, response to each call should bring as much data as possible. So, if multiple requests are required to bring data for a particular task, data to be brought can be combined in a DTO so that only one request can bring all the required data. Catalog of Patterns of Enterprise Application Architecture has more details.

Are Data Transfer Objects an out dated concept?
No, since DTO is a fundamental concept.

Here are some articles that you can refer more on it
http://stackoverflow.com/questions/30746894/dtos-with-different-granularity
http://stackoverflow.com/questions/2680071/dto-or-domain-model-object-in-the-view-layer
http://stackoverflow.com/questions/5722036/how-to-use-dto-in-jsf-spring-hibernate/5722956#5722956
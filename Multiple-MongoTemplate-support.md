**Starting from RelMongo 3.4.X, the possibility to target a specific MongoTemplate has been added, you have to simply specify the targeted instance in the mongoTemplateRef attribute of the @EnableRelMongo annotation, see code below**


```java

  @EnableRelMongo(mongoTemplateRef = "myMongoTemplate")
  public class AppConfig

```


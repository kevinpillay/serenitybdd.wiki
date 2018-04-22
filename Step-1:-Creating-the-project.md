**Run the following from maven to show all available serenity archetypes in the repository:**

```java
mvn archetype:generate -Dfilter=serenity

```

**Choose which template to use.**
For this example, I've chosen option 1, which is:

```
 remote -> net.serenity-bdd:serenity-cucumber-archetype (Serenity automated acceptance testing project using Selenium
```


**Choose which version of the selected template to use (most likely the latest)**
I've chosen:
```
15: 1.8.4
```

**Choose groupID, artifactID and package names**
I used:
```
groupID: com.sqs
artifactID: serenitybdd
package name: com.sqs


```

**Project should be built**
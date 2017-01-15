## Was ist jpapi?

jpapi ist eine intuitiv bedienbare Java-Schnittstelle für die [[Pewn API]]. 

**Informationen zu den ersten Schritten kannst Du [hier](https://github.com/crykn/jpapi/wiki/Erste-Schritte) finden.**


## Beispiel
Hier ist ein kleines Beispiel um die grundlegende Funktionsweise des Wrappers zu demonstrieren:
```java
Api.init();

Project project = Project.get(8568);

User author = project.getAuthor();
System.out.println(author.getName());

Hashtag[] hashtags = project.getHashtags();
for (Hashtag h : hashtags) {
	System.out.println(h.getName());
}

System.out.println(Project.getRandom().getImages()[0].getFileName());
```

## Lizenz
jpapi steht unter der [MIT License](https://github.com/crykn/jpapi/blob/master/LICENSE)
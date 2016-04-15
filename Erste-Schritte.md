Diese Seite liefert eine kurze Einführung in jpapi.

**Was dabei herauskommen soll**

Ein Programm, dass das am besten bewertete Spiel auswählt und den Titel zusammen mit der durchschnittlichen Bewertung ausgibt.

**Was du brauchst**

* Maximal 10 Minuten Zeit
* Einen Texteditor oder eine IDE
* JDK 1.8 oder neuer

**Setup**

Um zu starten benötigst du die neuste Version von jpapi, die [hier](https://github.com/crykn/jpapi/releases) zum Download steht, und die für jpapi erforderliche Version von gson. Den Link zum Download von gson findest du auf der [Startseite](https://github.com/crykn/jpapi/blob/master/README.md) des Repositories.

Nachdem du beide Dateien heruntergeladen hast, musst du sie zum Classpath deines Projekts hinzufügen. Ein Tutorial für den Prozess bei Eclipse findest du [hier](https://wiki.eclipse.org/FAQ_How_do_I_add_an_extra_library_to_my_project's_classpath%3F).

**Zufälliges Spiel auswählen**

Für den Zugriff auf ein Spiel in jpapi ist die Project-Klasse von zentraler Bedeutung. Sie beinhaltet alle dafür verfügbaren Methoden:
* `Project.getAll(OrderedBy.CREATION_DATE)`
* `Project.getRandom()`
* `Project.get(gameid)`
* `Project.get("username")`

Alle Methoden können jeweils eine _JsonSyntaxException_ und eine _IOException_ schmeißen. _IOExceptions_ weißen auf einen Fehler beim Lesen der Seite und _JsonSyntaxExceptions_ auf einen internen Fehler beim Parsen der json-Elemente hin. 

Für unsere Zwecke brauchen wir die `getAll()`-Methode. Als Argument müssen wir übergeben, in welcher Reihenfolge die Spiele sortiert sein sollen. Für uns relevant ist hier `OrderedBy.RATING`. Damit sieht unser Code bis jetzt so aus:

```java
Project[] spiele = Project.getAll(OrderedBy.RATING);
```

Da wir uns nur für das am besten bewertete Spiel interessieren, brauchen wir das Spiel an erster Stelle:
```java
spiele[0];
```

**Zugriff auf die Informationen**

Auf Informationen eines Spiels kann grundsätzlich nur über Methoden zugegriffen werden. Für den Titel und die durchschnittliche Bewertung klappt das folgendermaßen:
```java
spiele[0].getName();
spiele[0].getRating();
```

**Zusammenfassung**

Abschließend hier noch der komplette Source Code:
```java
public class GetStartedSample {

	public static void main(String... args) {
		Project[] spiele = null;
		try {
			spiele = Project.getAll(OrderedBy.RATING);
		} catch (JsonSyntaxException | IOException e) {
			System.out.println("Fehler beim Ausführen der Anfrage");
		}

		if (spiele != null) {
			System.out.println(spiele[0].getName());
			System.out.println(spiele[0].getRating());
		}
	}

}
```
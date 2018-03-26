Diese Seite liefert eine kurze Einführung in jpapi.

**Was dabei herauskommen soll**

Ein Programm, dass das am besten bewertete Spiel auswählt und den Titel zusammen mit der durchschnittlichen Bewertung ausgibt.

**Was du brauchst**

* Maximal 10 Minuten Zeit
* Einen Texteditor oder eine IDE
* JDK 1.8 oder neuer

**Setup**

Um zu starten, benötigst Du die neuste Version von _jpapi_, die Du [hier](https://github.com/crykn/jpapi/releases) finden kannst, und jeweils die aktuellsten Versionen von [_gson_](http://mvnrepository.com/artifact/com.google.code.gson/gson/), [_retrofit_](http://mvnrepository.com/artifact/com.squareup.retrofit2/retrofit) und dem [_retrofit-gson-Adapter_](http://mvnrepository.com/artifact/com.squareup.retrofit2/converter-gson). Retrofit benötigt dabei noch [_okhttp_](http://mvnrepository.com/artifact/com.squareup.okhttp3/okhttp) und  [_okio_](http://mvnrepository.com/artifact/com.squareup.okio/okio). Am einfachsten ist es, wenn Du _jpapi_, _gson_, _retrofit_ sowie den _retrofit-Adapter_ von einem Build-Tool deiner Wahl herunterladen lässt. Das geht beispielsweise in [Gradle](https://gradle.org/) folgendermaßen:
```
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compile group: 'com.google.code.gson:gson:2.8.1'
    compile group: 'com.squareup.retrofit2:retrofit:2.3.0'
    compile group: 'com.squareup.retrofit2:converter-gson:2.3.0'
    compile 'com.github.crykn:jpapi:0.6.1'
}
```

Nachdem Du die Dateien heruntergeladen hast, musst Du sie zum Classpath deines Projekts hinzufügen. Ein Tutorial für den Prozess bei Eclipse findest Du [hier](https://wiki.eclipse.org/FAQ_How_do_I_add_an_extra_library_to_my_project's_classpath%3F) (Auch das kann ein Build-Tool übernehmen).

**Zufälliges Spiel auswählen**

Für den Zugriff auf ein Spiel in jpapi ist die `Project`-Klasse von zentraler Bedeutung. Sie beinhaltet alle dafür verfügbaren Methoden:
* `Project.getAll(orderedBy)`
* `Project.getRandom()`
* `Project.getByProjectId(gameid)`
* `Project.getByUserId(userid)`

Alle Methoden können jeweils eine _JsonSyntaxException_ und eine _IOException_ schmeißen. _IOExceptions_ weißen auf einen Fehler beim Lesen der Seite und _JsonSyntaxExceptions_ auf einen internen Fehler beim Parsen der JSON-Elemente hin. 

Für unsere Zwecke brauchen wir die `getAll()`-Methode. Als Argument müssen wir übergeben, in welcher Reihenfolge die Spiele sortiert sein sollen. Für uns relevant ist hier `OrderedBy.RATING`, also dass die Spiele nach ihrer Durchschnittsbewertung sortiert werden. Damit sieht unser Code bis jetzt so aus:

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
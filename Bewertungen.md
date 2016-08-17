Diese Seite liefert eine kurze Einführung in den Umgang und die Verwendung von Bewertungen.

**Zugriff auf Bewertungen**

Bewertungen sind nicht - wie zum Beispiel der Name des Spiels - im Project-Objekt gespeichert, sondern werden erst nach einer eigenen Anfrage an die Pewn-API zurückgeliefert. Grund dafür ist die Konstruktionsweise der Pewn-API, die Projekte und ihre Bewertungen über zwei verschiedene Methoden ausliefert.
Deshalb kann man auf die Bewertungen eines Spiels über die `getByProjectId()`-Methode in der Rating-Klasse zuzugreifen.
Beispiel:
```java
Rating[] bewertungen = Rating.getByProjectId(1234);
```

Um alle Informationen eines Spiels auch über das Project-Objekt erreichbar zu machen, gibt es in der Project-Klasse selbst außerdem noch eine `getRatings()`-Methode, die intern allerdings auch nur die erste Variante aufruft. 

Dadurch, dass die Bewertungen erst nach einer eigenen Anfrage zurückgeliefert werden, kann die `getRatings()`-Methode bei ihrer Ausführung auch fehlschlagen und Exceptions schmeißen.

**Zusammenfassung**

Einige Hashtags haben Metatags, die synonym gebrauchte Hashtags unter einem Überbegriff zusammenfassen sollen. Wenn ein Hashtag also einen Metatag besitzt, sollte der Metatag anstelle des eigentlichen Hashtags verwendet werden.

Abschließend hier noch der Source Code für ein funktionstüchtiges Beispiel:
```java
public class RatingSample {

	public static void main(String[] args) {
		try {
			Project spiel = Project.getRandom();

			System.out.println("Durchschnittsbewertung: " + spiel.getRating());

			Rating[] bewertungen = spiel.getRatings();
			for (Rating r : bewertungen) {
				System.out.println("Bewertung von " + r.getAuthor().getName() + ":");
				System.out.println(r.getRating() + " von 10");
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

}
```
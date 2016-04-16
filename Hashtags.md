Diese Seite liefert eine kurze Einführung in den Umgang und die Verwendung von Hashtags.

**Zugriff auf Hashtags**

Die Hashtags sind nicht - wie zum Beispiel der Name des Spiels - im Project-Objekt gespeichert, sondern werden erst nach einer eigenen Anfrage an die Pewn-API zurückgeliefert. Grund dafür ist die Konstruktionsweise der Pewn-API, die Projekte und ihre Hashtags über zwei verschiedene Methoden ausliefert.
Deshalb kann man auf die Hashtags eines Spiels über die `get()`-Methode in der Hashtag-Klasse zuzugreifen.
Beispiel:
```java
Hashtag[] hashtags = Hashtag.get(1234);
```

Um alle Informationen eines Spiels anhand des Project-Objekts erreichbar zu machen, gibt es in der Project-Klasse außerdem noch eine `getHashtags()`-Methode, die intern allerdings auch nur die erste Variante aufruft. 

Dadurch, dass die Hashtags erst nach einer eigenen Anfrage zurückgeliefert werden, kann die `getHashtags()`-Methode bei ihrer Ausführung auch fehlschlagen und Exceptions schmeißen.

Einige Hashtags haben Metatags, die synonym gebrauchte Hashtags unter einem Überbegriff zusammenfassen sollen. Wenn ein Hashtag also einen Metatag besitzt, sollte der Metatag anstelle des eigentlichen Hashtags verwendet werden.

**Zusammenfassung**

Abschließend hier noch der Source Code für ein funktionstüchtiges Beispiel:
```java
public class HashtagsSample {

	public static void main(String[] args) {
		try {
			Project spiel = Project.getRandom();

			Hashtag[] hashtags = spiel.getHashtags();
			for (Hashtag h : hashtags) {
				System.out.println(h.getName());
			}
		} catch (JsonSyntaxException | IOException e1) {
			e1.printStackTrace();
		}
	}

}
```
[WIP]

Einige Hashtags haben Metatags, die synonym gebrauchte Hashtags unter einem Überbegriff zusammenfassen sollen. Wenn ein Hashtag also einen Metatag besitzt, sollte der Metatag anstelle des eigentlichen Hashtags verwendet werden.

**Zusammenfassung**

Abschließend hier noch der Source Code für ein funktionstüchtiges Beispiel:
```java
public class HashtagsSample {

	public static void main(String[] args) {
		Api.init();
		try {
			Project spiel = Project.getRandom();

			Hashtag[] hashtags = spiel.getHashtags();
			for (Hashtag h : hashtags) {
				if (h.getMetatag() == null)
					System.out.println(h.getName());
				else
					System.out.println(h.getMetatag().getName());
			}
		} catch (JsonSyntaxException | IOException e) {
			e.printStackTrace();
		}
	}

}
```
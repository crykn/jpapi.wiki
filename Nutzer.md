Diese Seite liefert eine kurze Einführung in Nutzer in jpapi.

**Zusammenfassung**

In der Pewn-API gibt es keine direkte Methode um auf Nutzer zuzugreifen. Deswegen können Nutzer in jpapi nur als Autoren anderer Objekte erhalten werden:
* `project.getAuthor()`
* `image.getAuthor()`
* `rating.getAuthor()`

Die User-Objekte enthalten Informationen zum Profiltext, dem Level, der Anzahl der XP und dem Registrierungsdatum. Die Spiele eines Nutzers sind nicht im User-Objekt gespeichert, lassen sich aber entweder über die `getProjects()`-Methode des User-Objekts über eine neue Anfrage an die Pewn-API, oder die `get(username)`-Methode der Project-Klasse erhalten. Hat ein Nutzer keine Spiele, wird ein leeres Array zurückgegeben.

**Zusammenfassung**

Abschließend hier noch der Source Code für ein funktionstüchtiges Beispiel:
```java
public class UserSample {

	public static void main(String[] args) {
		try {
			Project spiel = Project.getRandom();

			User entwickler = spiel.getAuthor();
			System.out.println(entwickler.getName());

			Project[] andereSpiele = entwickler.getProjects();
			if (andereSpiele.length > 0)
				System.out.println(andereSpiele[0].getName());
		} catch (JsonSyntaxException | IOException e) {
			e.printStackTrace();
		}
	}

}
```
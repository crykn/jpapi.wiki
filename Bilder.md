_[Work in Progress]_
```java
public class ImageSample {

	public static void main(String... args) {
		Project spiel = null;
		try {
			spiel = Project.getAll(OrderedBy.RATING)[0];
		} catch (JsonSyntaxException | IOException e1) {
			System.out.println("Fehler beim Ausführen der Anfrage");
		}

		if (spiel != null && spiel.getImages().length > 0) {
			try {
				ImageIO.write(
						ImageProvider.get(spiel.getId(),
								spiel.getImages()[0].getFileName()), "jpg",
						new File("image.jpg"));
			} catch (IOException e2) {
				System.out
						.println("Fehler beim Herunterladen oder Speichern des Bildes");
			}
		}
	}

}
```
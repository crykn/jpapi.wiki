Diese Seite liefert eine kurze Einführung in die Authentifizierung und den Zugriff auf geschützte Ressourcen.

**Authentifizierung**

Eine gute Übersicht über den technischen Ablauf der Authentifizierung ist [hier](https://pewn.de/profiles/damios/blogs/521786-Pewn-API-Authentifizierung/) zu finden. Um das ganze knapp zusammenzufassen:

1. Die Anwendung registriert sich auf [pewn.de](https://pewn.de/customer/api_clients/).

2. Die Anwendung leitet den Nutzer auf den Auth-Endpunkt um, damit dieser dort die Anwendung autorisiert. Die Anwendung erhält hier einen _auth_code_.

3. Der _auth_code_ wird gegen einen _refresh_token_ eingetauscht.

4. Der dauerhaft gültige _refresh_token_ kann dazu genutzt werden, temporäre _access_tokens_ zu erhalten, mit denen der Zugriff auf geschützte Ressourcen der API möglich ist.

Die Schritte 3. und 4. sehen in jpapi folgendermaßen aus:
```java
//3. Die Anwendung tauscht den auth_code gegen einen refresh_token
String refreshToken = Api.authForFirstTime(clientId, clientSecret, authCode, redirectUri);

//4. jpapi wird mit dem refresh_token initialisiert und verwendet diesen selbstständig, um access_tokens zu erhalten
Api.initAuth(clientId, clientSecret, refreshToken);
```

Der Schritt 3. muss dabei nur einmal durchgeführt werden – anschließend sollte der _refresh_token_ sicher verwahrt werden.

**Zusammenfassung**

Abschließend hier noch der Source Code für ein funktionstüchtiges Beispiel:
```java
public class AuthSample {
	public static void main(String[] args) {
		try {
			String clientId = "123";
			String clientSecret = "abc";
			String authCode = "xyz";
			String redirectUri="https://pewn.de";
			
			// Das muss nur einmal geschehen; der Refresh-Code sollte anschließend gespeichert werden
			String refreshToken = Api.authForFirstTime(clientId, clientSecret, authCode, redirectUri);
			
			// Ab hier kümmert sich die API automatisch um die Authentifizierung
			Api.initAuth(clientId, clientSecret, refreshToken);

			UserData data = UserData.get();
			System.out.println(data.getEmail());

		} catch (JsonSyntaxException | IOException e) {
			e.printStackTrace();
		}
	}
}
```
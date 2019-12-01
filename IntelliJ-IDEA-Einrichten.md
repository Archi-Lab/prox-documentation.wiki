Damit man `maven` nicht lokal installieren muss und damit wir alle mit identischen Versionen arbeiten, benutzen wir in allen unseren Projekten den `maven wrapper`.

Damit IntelliJ IDEA den intern auch benutzt, muss das Plugin [Maven Wrapper support](https://plugins.jetbrains.com/plugin/10633-maven-wrapper-support) in IntelliJ IDEA installiert werden.

## Installation des Plugins
1. Einstellungen öffnen (Windows: STRG+ALT+S)
2. Die Schritte 1-4 auf dem Screenshot befolgen
![Plugin Installation](images/intellij-idea-maven-wrapper-support.png)
3. IntelliJ neustarten

### Überprüfen
1. Ein beliebiges `prox`-Projekt in IntelliJ IDEA öffnen
2. Einstellungen öffnen (Windows STRG+ALT+S)
3. Einstellung überprüfen
![Maven Wrapper Verifizierung](images/intellij-idea-maven-wrapper-verify.png)
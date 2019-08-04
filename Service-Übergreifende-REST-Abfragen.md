# Service-Übergreifende REST-Abfragen

Die von Spring bereitgestellten REST-Controller entsprechen [REST Maturity Level](https://martinfowler.com/articles/richardsonMaturityModel.html) 3. Wenn Daten zwischen Services über REST übertragen werden sollen, soll dies über die Library [Traverson](https://docs.spring.io/spring-hateoas/docs/current/reference/html/#client.traverson) geschehen.
Die Wahl fiel auf Traverson, nachdem mehrere Librarys des Spring-Frameworks evaluiert wurden. Es wurden folgende Librarys betrachtet:
- Spring WebClient 
- Spring RestTemplates
- Spring Traverson
	
Letze Wahl fiel auf Traverson, da mithilfe dieser Library Ressourcen einfach [HAL](https://tools.ietf.org/html/draft-kelly-json-hal-08) konform angefragt werden können. Traverson kann einfach Links traversieren und sogar PagedRessourcen anfragen. 
Für Traverson im Allgemeinen spricht auch, dass es genau wie der Spring WebClient und Spring RestTemplates im spring Framework integriert ist. 
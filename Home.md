# Prox (Project Exchange TH Köln)

DIES IST EIN TEST

Vision: 

![Vision](images/prox_konzept.png)



Dieses Wiki/Repo ist Teil der [Prox-Plattform](https://prox.archi-lab.io).

Die Prox-Plattform ist als Microservice Architektur mit einem monolithischem Frontend aufgebaut. Entwickelt wurde das Backend mit dem Spring-Stack und das Frontend mit [Angular](https://angular.io/).

Dieses Wiki enthält Service-übergreifende Design Entscheidungen und Informationen des Projekts Prox.

## Architektur
![Architecture Overview](images/prox-architecture-overview.png)<br/>[Hier klicken um das Diagram zu bearbeiten](https://www.draw.io/?title=prox-architecture-overview.png&url=https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Farchi-lab%2Fprox-documentation%2Fimages%2Fprox-architecture-overview.png%3Ft%3D0)

## Branching model
Aktuell nutzen wir [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) als unser Git Branching-Modell. Dabei wird der `master` ausschließlich für Releases und `dev` als Basis für alle anderen Branches genutzt.

## CD/CI
Wir stellen für jeden Branch eine separate Umgebung mit Continuous Integration über unseren [Jenkins build server](https://build.archi-lab.io/) zur Verfügung.

## Namenskonventionen
Für eine einheitliche Benennung benutzen wir folgende Namenskonventionen für unsere Features-Branches. Diese Namen werden auch für die Continuous Integrations-Umgebungen und URLs genutzt.

branchname = \<projekttyp\>-\<semester\>\<jahr\> => https://[branchname].prox.archi-lab.io

| Name  | Possible values| Description |
| ------------- | ------------- | ------------- |
| **Projekttyp**  | ip, pp, gp | ip = Informatik Projek, pp = Praxis Projekt, gp = Guided Project |
| **Semester** | ss, ws  | ss = Sommersemester, ws = Wintersemester |
| **Jahr** | YYYY | Jahr in dem das Projekt gestartet ist | 

## Aktive Branches/Umgebungen
- master -> https://prox.archi-lab.io
- dev -> https://dev.prox.archi-lab.io
- gp-ws2019 -> https://gp-ws2019.prox.archi-lab.io
- pp-ss2019 -> https://pp-ss2019.prox.archi-lab.io
- ip-ws2019 -> https://ip-ws2019.prox.archi-lab.io

## Alle Repositories von Prox

| Repository - Code                                            | Wiki                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [web-client](https://github.com/Archi-Lab/prox-web-client)   | [web-client](https://github.com/Archi-Lab/prox-web-client/wiki) |
| [project-service](https://github.com/Archi-Lab/prox-project-service) | [project-service](https://github.com/Archi-Lab/prox-project-service/wiki) |
| [module-service](https://github.com/Archi-Lab/prox-module-service) | [module-service](https://github.com/Archi-Lab/prox-module-service/wiki) |
| [service-discovery](https://github.com/Archi-Lab/prox-service-discovery) | [service-discovery](https://github.com/Archi-Lab/prox-service-discovery/wiki) |
| [api-gateway](https://github.com/Archi-Lab/prox-api-gateway) | [api-gateway](https://github.com/Archi-Lab/prox-api-gateway/wiki) |
| [proposal-service](https://github.com/Archi-Lab/prox-proposal-service) | - |
| [tag-service](https://github.com/Archi-Lab/prox-tag-service) | [tag-service](https://github.com/Archi-Lab/prox-tag-service/wiki) |
| -                                                            | [Dokumentation](https://github.com/Archi-Lab/prox-documentation/wiki) |
| -                                                            | [Backlog](https://github.com/Archi-Lab/prox-backlog/wiki)    |
| [prox-hops-backup](https://github.com/Archi-Lab/prox-hops-backup) | -                                                            |
| [prox-local-setup](https://github.com/Archi-Lab/prox-local-setup) | -                                                            |


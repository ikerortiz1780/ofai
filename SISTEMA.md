#### COMPOSICIÓ

##COMPONENTS
Els components que formen part del projecte son:
* Servidor: Allotja els serveis del projecte
* Docker: Permet executar i gestionar els serveis en contenidors
* Joomla: Permet gestionar i editar la pàgina web
* Web Pública: Permet al usuari fer consultes a l'IA
* Web Privada: Permet als professionals accedir les diferents funcions del sistema
* 3 Models d'IA: S'utilitzaran per fer les consultes i s'entrenaran per el projecte. Pero no tenim accés al seu backend (codi font)
* Base de dades d'expedients: Conté una gran quantitat d'informació sobre pacients i casos que les IA's poden consultar per obtenir informació relacionada amb les preguntes dels professionals i per respondre als usuaris.

#### ESTRUCTURA
Com els components del sistema es relacionen entre si,
* Servidor: Allotja els serveis del projecte i Docker permet executar-los i gestionar-los.
* Joomla: S'utilitza per administrar i editar la pàgina web
* Web Pública: Permet als usuaris fer consultes als models d'IA.
* Web Privada: Està destinada als professionals, que poden consultar els expedients i entrenar als models d'IA.
* Models IA: processen les consultes i poden accedir als Expedients per consultar informes, casos i més sobre els pacients.
  Aquesta informació els permet generar respostes més adequades.
* Expedients: Conté informes dels pacients, casos clínics i altra documentació relacionada.

#### ENTORN
El nostre sistema interactua amb diferents persones que l'utilitzen.

Els actors que formen part de l'entorn són:

* Usuaris: Accedeixen a la web pública i fan consultes a l'IA.
* Professionals: Accedeixen a la web privada i poden consultar l'expedient.
* Administrador: Gestiona la web pública.
* Tècnic: S'encarrega de mantenir tot el sistema i el hardware en bon estat i que estigui en funcionament.
![ofai](DIAGRAMA.png)pacients

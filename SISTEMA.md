#### COMPOSICIÓ

##### COMPONENTS
Els components que formen part del projecte son:
* **Servidor:** Allotja els serveis del projecte
* **Docker:** Permet executar i gestionar els serveis en contenidors
* **Joomla:** Permet gestionar i editar la pàgina web
* **Web Pública:** Permet al usuari fer consultes a l'IA
* **Web Privada:** Permet als professionals accedir les diferents funcions del sistema
* **3 Models d'IA:** S'utilitzaran per fer les consultes i s'entrenaran per el projecte. Pero no tenim accés al seu backend (codi font)
* **Base de dades d'expedients:** Conté una gran quantitat d'informació sobre pacients i casos que les IA's poden consultar per obtenir informació relacionada amb les preguntes dels professionals i per respondre als usuaris.

#### ESTRUCTURA
Com els components del sistema es relacionen entre si,
* **Servidor:** Allotja els serveis del projecte i Docker permet executar-los i gestionar-los.
* **Joomla:** S'utilitza per administrar i editar la pàgina web
* **Web Pública:** Permet als usuaris fer consultes als models d'IA.
* **Web Privada:** Està destinada als professionals, que poden consultar els expedients i entrenar als models d'IA.
* **Models IA:** processen les consultes i poden accedir als Expedients per consultar informes, casos i més sobre els pacients.
  Aquesta informació els permet generar respostes més adequades.
* **Expedients:** Diguem que es una base de dades molt gran on té informes dels pacients, casos clínics i altra documentació relacionada.
  Tota aquesta informació està dividida en camps i registres.

#### ENTORN
El nostre sistema interactua amb diferents persones que l'utilitzen.

Els actors que formen part de l'entorn són:

* **Usuari:** Accedeix a la web pública i fa consultes a l'IA.
* **Professional:** Accedeix a la web privada i pot consultar l'expedient.
* **Administrador:** Gestiona la web pública.
* **Tècnic:** Manté el servidor, el maquinari i el sistema en funcionament.
![ofai](DIAGRAMA.png)pacients

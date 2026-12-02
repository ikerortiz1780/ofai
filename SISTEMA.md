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
* Servidor: Allotja els serveis del projecte i Docker, permet executar-los i gestionar-los.
* Joomla: S'utilitza per administrar la pàgina web
* Web Pública: Permet als usuaris fer consultes a  les IA's.
* Web Privada: Està destinada als professionals.
* Models IA:  processen les consultes i poden accedir a la base de dades d'expedients per consultar informes, casos i més sobre els pacients.
  Aquesta informació els permet generar respostes més adequades.
  
* Expedients: La base de dades d'expedients conté informes dels pacients, casos clínics i altra documentació relacionada. Tant els models d'IA com els professionals poden accedir
  als expedients.
![ofai](DIAGRAMA.png)pacients

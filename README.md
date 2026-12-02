## OfAI

#### 1.IDEA GENERAL
OFAI es un model d'IA situada en el sector Sanitari,
destinada a brindar suport als metges (oftalmolegs) davant
consultes o si aquestos necessiten ajuda.

#### 2.INFRAESTRUCTURA
Per desenvolupar el projecte OFAI, utilitzarem les tecnologies i els components següents:

* Docker: Es una plataforma de contenidors i gestionar els diferents serveis del sistema.
* Web Pública: La web on els usuaris interaccionen amb l'IA fent-li consultes.
* Web Privada: Pàgina web en la que els professionals proporcionen casos i revisen respostes a les IA's per que aprenguin correctament.
* Base de Dades: Sistema encarregat d'emmagatzemar les consultes, els casos, les respostes dels models i el feedback dels professionals.
* Intranet: Xarxa privada que permet la comunicació i accés als recursos interns del sistema per els professionals.
* Models d'IA: Models d'IA que processen l'informació rebuda i generen respostes respostes.
* Maquinari: Servidors físics, equips informatic i tot el hardware important per fer que la IA funcioni correctament i tingui recursos per funcionar

#### 2.CONTEXT
Per aquest projecte farem ús de dockers,
una web publica (una per les diferents consultes dels usuaris),
una web privada (per als professionals), una base de dades i una intranet.

També no farem ús d'un model creat per nosaltres desde 0,
si no que, en farem ús de models oberts d'us gratuit que els aconseguirem
de la web "Ollama" i veurem altres opcions per correr els models d'Inteligencia Artificial

Ofai no es una IA que estigui destinada a una sola empresa, sinó que es una IA que es desenvolupa
amb una finalitat experimental i d'aprenentatge per veure que pot oferir la IA dins del sector mèdic

#### 4.ABAST
L'abast del nostre projecte seria l'opinió de profesionals de l'informació que rebem de l'IA.
Perque no podem solicitar l'ajuda d'Oftalmolegs,
obviem el feedback dels professionals
al moment de veure les respostes de l'IA.

#### 5.RELACIÓ, INTERACCIÓ AMB ELS COMPONENTS (INTERNS O EXTERNS)
Internes (no són accessibles des de l'exterior del sistema):
Internes i Externes (ofereixen interacció amb el món exterior):

* Docker: Gestiona els contenidors o s'executa la pàgina web, la base de dades i els model d'IA. (INTERNA)
* Web Pública: Permet que els usuaris afegeixin respostes i consultes i aquestes es passen a la pàgina privada. (INTERNA I EXTERNA)
* Web Privada: A partir de les respostes i consultes dels usuaris ara es passen a la pàgina privada per que els professionals califiquin. (INTERNA I EXTERNA)
* Base de Dades: Emmagatzema i proporciona la informació per les webs i als models d'IA. (INTERNA)
* Intranet: Facilita la comunicació interna i l'accés dels professionals a la web privada i als recursos interns. (INTERNA I EXTERNA)
* Models d'IA: Reben les consultes, processen informació i retornen les respostes a la web correspondent. (INTERNA)
* Maquinari: Dona els recursos per que Docker pugui executar els diferents serveis. (INTERNA)

#### 5.DESENVOLUPAMENT DE L'INTELIGENCIA ARTIFICIAL
La idea es veure el desenvolupament de diferents Intel·ligencia Artificial provinents
d'un mateix hardware rebent la mateixa informació.

Aquesta mateixa s'entrenará mitjançant els casos que els oftalmolegs proporcionaran.
Una vegada ens donen l'informació els doctors donaran el seu feedback de cada resposta
i amb aquest feedback que se lis retora veure com es desenvolupen.

#### 6.FINALITAT DEL PROJECTE
La finalitat del projecte no és molt complicat.
El que nosaltres ens centrarem en veure, és en el fet de que els tres models
del mateix hardware ens donin respostes i mitjançant el feedback veure com es desenvolupen.

Al final, en una certa quantitat de temps, veure quina de les Inteligencies Artificials s'ha desenvolupat millor.
La qual, si bé no busquem que remplaci als mateixos oftalmolegs,
que fàcilitin el seu treball, descartant opcions
de quin problema pot estar patint el pacient.

En conclusió, la finalitat d'OFAI es estudiar com diferents models d'Intel·ligencia Artificial
poden evolucionar i arribar a convertirse en una eina de professionals de l'oftalmologia.

[OFAI](https://github.com/ikerortiz1780/ofai.git)

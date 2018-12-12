# RASPBERRY PI

<img src="https://github.com/olygood/imagesWeb/blob/master/Gif/raspigif.gif" width="50" height="50">  

#  première partie
###  Définition :
> un nano-ordinateur monocarte fourni nu et pouvant être connecté à un ensemble clavier/souris et un moniteur.
## Pourquoi le nom Raspberry Pi ?
> Construit par plusieurs administrateurs  de la fondation. La partie “Raspberry”(Framboise)
 se plie à une longue tradition consistant à choisir un nom de fruit pour un ordinateur.
  La partie Pi provient du langage “Python”devant être le langage de programmation unique de la platform.
  Langage qui est recommandé pour l’apprentissage et le développement.
  Mais aujourd’hui , vous disposez d’une panoplie de langages.
## Améliorations et Modèles :
* **Model 1** 
  * a
  * 1a+
  * 1B
  * 1B+
* **modèle 2**
  * B 
* **modèle3**
  * A+
  * 3B
  * 3B+ 
![models raspberry pi](https://github.com/olygood/imagesWeb/blob/master/raspberryPi/modelsRaspberryPi.jpg)
## Le Raspberry Pi 3 B + (Décembre 2018).
![processeur broadc](https://github.com/olygood/imagesWeb/blob/master/raspberryPi/raspiProcesseur.jpg)
> C'est donc un très bon appareil pour son prix extrêmement faible de 35 $.
  Il peut parfaitement faire office d’ordinateur de bureau avec des fonctionnalités fiables
  malgré ses quelques limitations.Et même si cette évolution du Pi 3 B+ ne 
  constitue pas un grand pas en avant d’un point de vue technologique, cela reste le perfectionnement
  d’une machine déjà excellente au niveau qualité/prix.
## Connectiques
- **4 prises USB** pour connecter clavier, souris, clés USB, disques durs externes
- **Port Ethernet:** 10/100/1000 pour se raccorder au réseau    
- **la prise Jack 3.5 :**
  on va pouvoir récupérer le signal pour :   
**pour le son :** pour alimenter des enceintes amplifiées.(pas d'écouteur) des écouteurs ne fonctionneront pas sur cette 
prise, car elle ne délivre pas de puissance c'est juste un signal.  
**pour la vidéo :** pour alimenter une ancienne TV analogique.   
- **le micro processeur et le Gpu** ce dernier qui est chargé de l’affichage graphique, pour afficher du 1080p.  
- **le composant** qui est chargé de gérer les ports USB et le port Ethernet
- **GPIO** 40 broches qui vont nous permettre de nous connecter vers l’extérieur avec : des actionneurs, des relais , des LED et de recevoir des informations des boutons poussoirs des interrupteurs et donc d'interagir avec le monde externe  
- **Derrière:** le raspberry pi   
- la mémoire système de 1.2ghz
- et le connecteur de carte mini SD
> Raspberry pi : 
![architectureRaspi](https://github.com/olygood/imagesWeb/blob/master/raspberryPi/raspiArchi2.jpg)
> - **Alimentation:** c'est un port micro usb de 5v qui fonctionne avec le chargeur de votre smartphone si celui-ci  
>  délivre au minimum 2 Ampère  
  **Dèriere le port Usb :** l'alimentation en découpage qui va fournir les différentes tensions pour le micro processeur  
et pour les différents éléments de la carte. 
> - sortie vidéo dsi : (Display Serial Interface).C’est le format utilisé par les écrans plats des tablettes. 
> et des smartphones.Ils sont en général utiles pour créer des systèmes embarqués compacts par les ingénieurs.
> On peut ajouter un afficheur DSI en insérant un câble en nappe.
> - L’ interface CSI ( camera Serial Interface ) il définit une interface entre une caméra et un processeur hôte.
## DSI: Connecteur DSI pour écran LCD embarqué
> Exemple:  
![connecteur DSI](https://github.com/olygood/imagesWeb/blob/master/raspberryPi/nappedsiscreen.jpg)
## CSI : Port CSI destiné à accueillir le câble en nappe d’une caméra 5 millions de pixels.
> Exemple:
![câble CSI avec camera](https://github.com/olygood/imagesWeb/blob/master/raspberryPi/cameraEsi.jpg)
### NEWS :
> - **4 nouvelles broches :** POE: Une nouvelle embase à 4 broches marquées "PoE"= Power-over-Ethernet (PoE) est un terme utilisé pour décrire à la fois les systèmes standardisés et ad-hoc qui transmettent de l'énergie et des données via le câblage par paires torsadées.Cela permet à un seul câble de fournir une connexion de données et une alimentation électrique à des périphériques tels que des points d'accès sans fil , des caméras IP et des téléphones VoIP .
![processeur broadc](https://github.com/olygood/imagesWeb/blob/master/raspberryPi/raspiProcesseur.jpg)
## Concept: 
> Le processeur qui anime le système Rasberry pi est un processeur multimédia Broadcom
de type SoC (System-on Chip) tout le système sur un seul circuit, cela signifie que les composants du système (unité centrale, coprocesseur graphique, matériel audio et vidéo) sont réunis dans un seul composant.
## architecture ARM
> l'architecture ARM a été inventée à la fin des années 1980 par la société Acorn Computers.
Elle est répandue dans l'univers des appareils nomades:de nombreux modèles de smartphones fonctionnent avec un processeur ARM.
La faible consommation électrique des circuits ARM leur donne un net avantage grâce à une alimentation de 5v, alimenté par Micro USB.
pas de radiateur, car la consommation du circuit rend ce genre de dissipateur de chaleur inutile
même dans les périodes de forte charge du processeur.  
il se distingue en utilisant un autre jeu d’instruction-machine(ISA, instruction Set Architecture) nommé ARM.
## Pourquoi je vous parle d'ARM (autre architecture) : 
> Puisque le Raspberry pi se base sur un jeu d’instruction-machine différente, les programmes ne sont pas compatibles avec ceux des PC bureau et portable qui ciblent l’architecture x86 (intel , Amd)
(jeu d’instruction)Machine réduite RISC
> Le raspberry pi a été conçu dès le départ pour faire fonctionner un système d’exploitation
linux, symbole même du logiciel libre.
#### Système d'exploitation : 
> - le Rasberry pi est livré sans système ou programme intégré.
> - ce sera à vous d'installer toute la partie logicielle en fonction de ce que vous voulez faire de votre machine: **ordinateur d'appoint**,**media center**,**nas**, etc.
> plusieurs distribution : mais Raspbian est la distribution qui tire pleinements parti de ses capacités 
> alimentattion 5v comme les chargeur de smartphone à condition que l'alimentation délivre  au minimum 2a (a=ampere).
> juste dèrière cette prise c'est l'alimentation en découpage qui va fournir les différentes tension pour le coeur du micro processeur et pur les différents éléments de la carte

### système exploitation.
https://www.raspberrypi.org/downloads/

# Deuxième Partie :
*** 
##  GPIO Définition :
> Les GPIO (pour General Purpose Input Output) sont des connecteurs sur votre carte qui permettent de parler directement au CPU. Pas de timing, pas de protocole : une tension sur le GPIO est lue comme un ‘1’ par  le CPU et un ‘1’ écrit dans le registre de commande met une tension sur le GPIO. Ces connexions sont donc parfaites pour bricoler des petits circuits électroniques.
> on peut voir ces broches comme des prises de courant pour lesquels deux modes sont possibles:
- input : le mode lecture
- output : le mode écriture
## Le GPIO qu’est ce que c’est ?
> Les ports GPIO (General Purpose Input/Output) soit entrée/sortie sont des ports qui sont très utilisés dans le monde des microcontrôleurs, en particulier dans le domaine de l’électronique embarquée. Selon la configuration, ces ports peuvent fonctionner aussi bien en entrée qu’en sortie.
Le GPIO : à quoi ça sert ?
L’interface GPIO permet une extension des fonctionnalités du Raspberry-Pi. Les broches permettent ainsi au Raspberry-Pi d’avoir un accès au « monde extérieur ». Notamment en agissant en sortie depuis des LED, des afficheurs LCD, des capteurs, ou encore lire l’état d’un interrupteur (on/off).
> -notez aussi que lorsque l'on développe un programme,il y à deux façons de se référer aux GPIO:
1 la numérotation <<board>> qui correspond à l'emplacement physique
2 la numérotation BCM qui correspond à la numérotation logique des GPIO telles qu'elles sont <<vues>> par le raspberry.  
## GPIO
![structure gpio](https://github.com/olygood/imagesWeb/blob/master/raspberryPi/gpio.png)
## exemple de test led : 
![clignote led avec borad](https://github.com/olygood/imagesWeb/blob/master/raspberryPi/testLedBord.jpg)
## Sortie GPIO: faire clignoter une Led
> les interfaces pour interagir avec le GPIO : 
> - python (IDLE)
> - Geany programmer's Editor
![BreadBoard](https://github.com/olygood/imagesWeb/blob/master/raspberryPi/breadbordrb.jpg)
> - La planche de montage expérimental (appelé en anglais breadboard et platine Labdec en France) est un outil essentiel pour l'électronique. Ce dispositif permet de réaliser le prototype d'un circuit électronique et de le tester. L'avantage de ce système est d'être totalement réutilisable, car il ne nécessite pas de soudure.
![breadbordshema](https://github.com/olygood/imagesWeb/blob/master/raspberryPi/breadboard1.png)
 ##  Sécurité : 
> Tout d’abord les GPIO du raspberry pi travaillent en 3.3v et la carte dispose à la fois de sources  3.3v et de 5v. Les GPIO ne sont pas protégés contre les surtensions.
Ensuite, il ne faut pas tirer trop de courant des GPIO. Le maximum autorisé est de l’ordre de 16mA. Il faudra protéger les GPIO avec des résistances pour ne pas tirer plus de courant. En particulier il ne faudra pas court-circuiter les GPIO sur la masse.
le port GPIO propose sur sa broche 2 une tension de 5 v qui provient directement du port d’alimentation micro-usb mais la logique du circuit fonctionne en 3.3 V(broche 1)
autrement dit les composants de la platine sont prévus pour fonctionner en 3,3v pas en 5v
## Installation : 
> installation 
1. télécharger  une version linux raspbian .zip  // https://www.raspberrypi.org/downloads/
2. décompresser sur votre disque dur.
   * ça devient un  .img donc une image.
3. insérer la micro sd dans un lecteur de carte  
4. ensuite avec le logiciel "win32 disk imager" donnez le chemin du .img clicquez sur écrire 
### système d'exploitation
> Sur le raspberry il n' y a pas de bios, mais il y a un système d'exploitation (OS opérating system) il est destiné à gérer les ressources du raspberry pi, mémoire,stockage,la puissance de calcules de calcules du processeur.
> la fondation raspberry pi à choisi DEBIAN pour animer le rasberry pi et ce DEBIAN a été recompilé pour le rasberry sous le nom de RASPBIAN.
> DEBIAN est très connu puisque c'est la base d’Ubuntu et il faut savoir que DEBIAN est le système d'exploitation qui équipe tous les ordinateurs de la station spatiale ISS.  
> il n'y a pas d'installation comme sur un PC il s'agit simplement de copier le système d'exploitation sur une carte SD et de faire démarrer le rasberry pi sur la carte SD.
### installation du système d'exploitation
>- download un système d'exploitation 
>- ce n'est pas possible de copier directement  l'image sur la carte SD, comme c'est une image binaire il vous faudra un utilitaire W32 Disk Imager.
>- win32 Disk Imager 
>- les créateurs du raspberry pi on décidé d'inclure Python dans la version Rasbian et ce langage python est accessible via une interface qui s'appelle idle python 2 et Python 3.
### encore GPIO
> pour les gens qui ont des besoins de commande externe c'est la partie la plus importante puisque c'est l'ouverture du raspberry pi sur le monde extérieur 
>- détails il y a un certain nombre de broches d'alimentation qui sont marquées alim 5v alim 3V ainsi que des masses qui sont répartit tout au long de ce GPIO,toutes les autres broches du GPIO sont utilisables comme entrée sortie même si elles ont une appellation spéciale,elles sont utilisées soit pour faire du bus série,du bus spi,bus i2c, elles pourront être utilisées pour faire de l'entrée sortie si on en a besoin seules 2 broches sont a l'eqaurt,
<img src="https://github.com/olygood/imagesWeb/blob/master/Gif/raspigif.gif" width="50" height="50" alt="raspigif">
## suivant
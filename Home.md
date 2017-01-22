# **Manuel du Développeur :  RobApp** 

## **Sommaire**
###  1. Introduction
###  2. Installation
####    A. Git
####    B. Manuel
###  3. Fonctionnement
####    A. La gestion des comportements
####    B. Téléchargement et importation de comportements
####    C. Le partage
###  4. Organisation du code
####    A. L'Application - app
#####      a. app
#####      b. adapter
#####      c. dialog
#####      d. listener
####    B. Les comportements - behaviors
#####      a. actions
#####      b. exceptions
#####      c. executions
#####      d. interfaces
#####      e. item
#####      f. listener
#####      g. loader
#####      h. natives
####    C. Autres - tools
###  5. Ajout de modules
###  6. Évolution
     
     
      

###  1. Introduction
  
Ce manuel a pour objectif de permettre au développeur de réutiliser le code du projet RobApp. Ce document va vous aider à importer le projet et le prendre en main pour vous permettre de faire évoluer l'application plus facilement.
Le projet RobApp a pour but de créer une application permettant de faire exécuter des comportements au robot [Robobo](https://bitbucket.org/mytechia/robobo-framework/wiki/Home). L'utilisateur crée des comportements pour son robot grâce à un framework, puis en utilisant l'application il peut exécuter le comportement pour diriger le robot. Ce projet a vu le jour, car nous voulions rendre la création de comportement et l'utilisation de robot plus simple.
 
Ce projet fonctionne en parallèle avec trois autres projets, le premier est le framework des comportements [RobDev](https://github.com/RoboboUPMC2016/RobDev). C'est en utilisant ce framework que les comportements doivent être créés.  
Le second projet est le réseau [RobHub](https://github.com/RoboboUPMC2016/RobHub/wiki). RobHub permet de partager ses comportements de les noter et de partager des contenus liés aux comportements.   
Le dernier projet est [RobDex](https://github.com/RoboboUPMC2016/RobDex), ce projet est plus interne que les autres et son utilisation et masqué aux utilisateurs. RobDex permet de compiler les comportements pour avoir un fichier exécutable et qui peut être chargé dynamiquement depuis l'application.
 
###  2. Installation

Ce chapitre vous explique comment récupérer le projet pour travailler dessus. Il vous faut AndroidStudio et Git si vous souhaitez installer le projet avec Git.

####   A. Git

Pour installer le projet avec git : 

* Lancer Git Bash.
* Placer vous dans le répertoire de votre choix.
* Lancer la commande : git clone https://github.com/RoboboUPMC2016/RobApp.git
* Lancer Android Studio et ouvrez le projet.
* Lancer un clean sur le projet :  Build -> Clean Project (Optionnel)
* Félicitations : Vous avez installé le projet

####   B. Manuel

* Télécharger le [projet](https://github.com/RoboboUPMC2016/RobApp/archive/master.zip)
* Décompresser l'archive dans le dossier de votre choix
* Lancer Android Studio et ouvrez le projet
* Lancer un clean sur le projet :  Build -> Clean Project (Optionnel)
* Félicitations : Vous avez installé le projet

###  3. Fonctionnement

 L'application offre plusieurs fonctionnalités dont nous allons parler plus en détails dans cette partie. Comme nous l'avons indiqué dans l'introduction le but de ce projet est de facilité l'utilisation de robot et la création de comportements.
Pour atteindre cet objectif nous avons du créer un système de gestion de comportements. Nous avons aussi mis en place un moyen de de télécharger et d'importer des comportement et de les charger dynamiquement pour les exécuter depuis notre applications. Il fallait aussi permettre aux utilisateurs de partager des informations sur les comportements
facilement depuis l'application.

#### A.La gestion des comportements

Nous avons développé en parallèle de ce projet le framework RobDev. Le framework RobDev permet de créer des comportements réactifs pour les robots. Il fallait donc implémenter le framework dans l'application en gardant en tête cette particularité. Nous avons mis en place notre système propre système pour gérer l'exécution des comportements.
Nous avons essayé de mettre en place un système de handler (<strong>Un peu</strong> comme les signaux en C) pour gérer les évènements. On définit un comportement "principal" qui va être exécuté et on définit des handlers pour gérer des évènements. Le comportement "principal" s'exécute et est suspendu lors de l'arrivée d'un évènement si cet évènement à un handler associé. Lors que la fonction associée au handler est terminée on reprend l'exécution du comportement "principal" là où elle a été suspendue.

Un handler n'est actif que dans les fonctions où il est défini. On peut définir des handlers pour des évènements dans un handler. Nous avons fait c'est choix de conception, car nous voulions laisser la possibilité à l'utilisateur d'imbriquer des handlers pour essayer d'obtenir des comportements plus complexes et plus intéressants.  

Exemple 1 :
Le comportement C définit la fonction F comme handler de l'évènement E1. 
Dans la fonction F on ne définit pas de handler pour les évènements.

Durant l'exécution du comportement E1 se produit. L'exécution du comportement se suspend et on exécute le handler E1 c'est-à-dire la fonction F.
Pendant l'exécution de F si E si produit F continue de s'exécuter (C'est la même chose pour tout évènement qui pourrait se produire, car aucun handler n'est défini).
Une fois F fini on retourne à l'exécution du comportement de base.

Exemple 2 : 
Cette fois dans F nous définissons la fonction G comme handler de l'évènement E1 et H comme handler de E2.

Durant l'exécution du comportement E2 se produit. L'exécution du comportement n'est pas suspendue, car le handler de E1 est défini dans F est pas dans le comportement de base.
Maintenant l'évènement E1 se produit, alors comme dans le premier exemple on suspend l'exécution du comportement et on exécute F. Pendant l'exécution de F l'évènement de E se produit, cette fois F est suspendue et la fonction G est exécutée. Une fois G fini on reprend l'exécution de F. C'est la même chose si E2 se produit, comme l'évènement E2 a un handler dans F, F sera suspendu et H exécuté. Une fois F terminé on reprend l'exécution du comportement de base.

Pour régler les problèmes de synchronisation et de concurrence on à simulé le principe des sémaphores avec du java. Pour empêcher de l'exécution de plusieurs handler en parallèle.

Pour jeter un œil au code il faut regarder les classes ContextManager, ExecutionContext et Acts

#### B.Téléchargement et importation de comportement

Le premier problème que l'on a rencontré est que nous n'avons pas trouvé d'outil pour faire de la compilation dynamique dans un mobile Android. De plus, ce genre d'outil aurait tout de suite apporté énormément de problèmes sécurités. Nous avons donc créé un serveur ([RobDex](https://github.com/RoboboUPMC2016/RobDex)) pour compiler les comportements. L'utilisation de ce serveur complètement masqué aux utilisateurs. L'utilisateur qui télécharge un comportement depuis le réseau [RobHub](https://github.com/RoboboUPMC2016/RobHub/wiki) télécharge directement un comportement compiler et l'enregistre dans sont smartphone. Le comportement peut ensuite être lancé depuis l'application.

L'utilisateur peut s'il le souhaite importer un comportement compilé dans l'application. Il lui suffit de mettre le comportement dans le téléphone puis de l'application de l'importer ensuite il pourra l'utiliser.
<strong>Le fichier .dex doit avoir le même nom que la classe</strong>
Pour compiler un comportement manuellement : 

* Compiler le .java vers un .class en utilisant le jar de RobDev.(Commande javac )
* Comipler le .class vers un .dex (Commande dx)

Exemple : 

javac -source 1.7 -target 1.7 -cp RobDev.jar DummyRobot.java
dx --dex --output="DummyRobot.dex" "DummyRobot.class"

Lors de l'import et du téléchargement de comportement le fichier robapp_behaviors_.xml est édité.
Dedans on trouve toutes les informations sur les comportements téléchargés et importés.

Ce fichier se trouve dans le dossier downloaded_behavior.

#### C.Le partage

Le partage de vidéos ne se fait pas directement depuis l'application tous les comportements téléchargé sur RobHub on un QRcode qui permet de se rediriger sur la page du comportement via un navigateur. Une fois sur la page l'utilisateur peut noter le comportement partager ou regarder des vidéos sur le comportement. Depuis le navigateur l'utilisateur aura accès à toutes les fonctionnalités de RobHub.
   
###  4. Organisation du code

Nous allons parler de l'organisation du code, le code est découpé en trois packages principaux pour plus de lisibilité.
Nous détaillons chaque le contenue des packages dans les parties suivantes.

#### A. L'Application - app

Le package app est décomposé en quatre sous-packages, app, adapter, dialog et listener.
Il continent toutes les classes utilisées pour l'application c'est-à-dire les activités et ce qui leur est nécessaire pour fonctionner.

##### a. Le package activity
  
Dans le package app vous trouverez toutes les classes des activités de l'application.
- BaseActivity : L'activité de base , elle permet de gérer la partie commune de toutes les activités, le NavigationDrawer. Toutes nos activité ont un navigation drawer commun, pour simplifier sa création nous avons créé la classe BaseActivity qui permet de gérer la création et la gestion du navigation drawer. Si vous souhaitez créer une activité avec le même navigation drawer vous devez étendre cette classe et appeler la fonction setupNavigationDrawer après avoir définit le layout dans la fonction onCreate. Il faut aussi que vous définissiez les fichiers layout de votre activité correctement en appelant bien le le fichier du navigation drawer. Vous trouverez des exemples en regardant les layouts de nos activités. 

Exemple :   
`super.onCreate(savedInstanceState);`   
`setContentView(R.layout.activity_behavior);`   
`setupDrawer();`

- BehaviorActivity : C'est l'activité pour lancer un comportement, elle permet de lancer un comportement et de l'arrêter. Elle affiche l'émotion du robot durant le comportement.

- DownloadBehaviorActivity : Cette activité gère le téléchargement de comportements. Elle fait une requête au serveurRobHub pour récupérer la liste des comportements téléchargeables puis les affiche. On peut ensuite cliquer sur un comportement pour le télécharger. Le comportement est enregistré dans le répertoire privé (downloaded_behavior) de l'application. Pour éviter le problème de renommage des fichiers ayant le même nom chaque comportement est enregistré dans un sous répertoire  dont le nom est l'identifiant du comportement sur RobHub.

Exemple : 
Le comportement Danse avec l'identifiant 1 et le fichier Danse.dex sera enregistré comme ceci downloader_behavior/1/Danse.dex  
Un autre comportement Danse avec l'identifiant 2 et le fichier Danse.dex sera enregistré comme ceci downloader_behavior/2/Danse.dex

- FileExplorerActivity : Avec cette activité on peut importer un fichier de comportement compilé qui se trouve sur le téléphone (Carte SD / Mémoire Interne). Ici, nous avons un explorateur de fichier qui permet de parcourir la carte SD ou la mémoire interne du téléphone. Le fichier est copié dans le répertoire privé de l'application, mais cette fois dans le dossier downloaded_behavior. Si l'utilisateur importe un fichier et qu'un fichier avec le même nom existe déjà le fichier sera renommé. Les fichiers importés non pas d'identifiant ils sont tous enregistrés dans le sous répertoire imported.

Exemple : 
Le fichier Danse.dex est importé  il sera enregistré sous le nom Danse et sera enregistré comme ceci downloader_behavior/imported/Danse.dex  
Un autre fichier Danse.dex  est importé il sera renommé Danse_1 et sera enregistré comme ceci downloader_behavior/2/Danse.dex

- QRCode Activity : L'activité QRCodeActivity génère un QRCode lié au comportement sélectionné scanné le QRCode permet d'être redirigé sur la page du comportement sélectionné. A partir de cette page l'utilisateur peut noter le comportement, poster et consulter des vidéos sur le comportements  mais aussi voir le code du comportement.

##### b. Le package adapter

Dans le package adapter vous trouverez deux classes BehaviorAdapter et FileExplorerAdapter.

- BehaviorAdapter : L'adapter utilisé pour gérer la liste des comportements. Cet adapter crée les vues des items comportement dans la ListView "nav_behavior" du menu. Chaque vue contient le nom du comportement et une image informant sur le faite que le comportement est un comportement téléchargé (ou importé) ou s'il s'agit d'un comportement de base de l'application.

- FileExplorerAdapter : Ici, l'adapter crée les vues de la ListView de l'activité FileExplorerActivity. Chaque vue contient le nom du fichier et une image permettant de déterminer si c'est un fichier ou un répertoire.

##### c. Le package dialog

Ce package fournit plusieurs classes pour créer des boites de dialogues.

- BehaviorSelectionDialog : Boite de dialogue pour sélectionner un comportement (C'est ici qu'est utilisé le BehaviorAdapter)

- Launcher : Boite de dialogue pour lancer le comportement. Cette boite de dialogue va créer thread pour lancer le comportement sélectionné.

- RobDeviceSelectionDialog : Boite de dialogue pour sélectionner le périphérique à utiliser pour la connexion bluetooth.

##### d. Le package listener

Dans le dernier sous-package on trouve des listeners utilisés pas l'activité FileExplorerActivity.

- FileExplorerListener : C'est un OnClickListener utilisé pour les fichiers et les dossiers affichés par l'activité. Ce listener est utilisé pour naviguer dans l'arborescence de fichiers  

- FileExplorerLongListener : C'est un OnLongClickListener utilisé pour les fichiers et les dossier affichés par l'activité. Ce listener est utilisé pour importer le fichier.

####   B. Les comportements 

Dans ce package on trouve le code liée à l'exécution des comportements, on y trouve aussi  l'implémentation du framework RobDev.

#####      a. actions

C'est l'implémentation de RobDev, plus exactement l'implémentation de l'interface Action. Cette classe fait le lien entre les fonctions pour manipuler le robot et celles proposées par le framework. Pour chaque fonction qui manipule le robot on va  utiliser notre système de sémaphore pour verrouiller l'accès au robot afin d'éviter les accès concurrent au robot. Le robot peut effectuer une seule action à la fois, s'il reçoit une action pendant qu'il en fait une il arrête celle qu'il faisait et commence la nouvelle. Pour pouvoir piloter le robot simplement on a rendu les appels de fonction bloquant. Lorsque l'on utilise une fonction qui va communiquer avec le robot (Avancer, Tourner, etc.) la fonction ne se terminera que lorsque l'action aura été terminée.
Nous avons aussi mis un petit test au début de chaque fonction, on vérifie si un handler s'exécute avant d'effectuer l'action pour ne pas perturber l'exécution du handler. Si le thread qui vérifie si un handler s'exécuter est le dernier handler créer il ne sera pas bloqué tous les autres le seront. Un handler sera bloqué tant que son handler (S'il en a un) n'aura pas terminé son exécution.
 
#####      b. exception

Si l'utilisateur peut lancer un comportement il peut aussi l'arrêter pour ça nous avons utilisé les exceptions de java. Pour augmenter la lisibilité du code des comportements nous avons utilisé des RuntimeException pour ne pas avoir à les déclarer dans la déclaration des fonctions (Et celle du framework). En java, le thread n'est pas interrompu directement lorsque l'on appele la fonction interrupt. Le thread recevra l'InterruptedException quand il fera un wait. Dans notre système on s'appuie sur ce mécanisme pour interrompre le thread. Comme nous avons des wait régulièrement (Lors de la vérification de l'exécution d'un handler, attente de la fin d'une commande, etc.) on arrive à interrompre les différents handlers proprement.  

#####      c. executions

C'est le cœur du système, grâce à ces classes on peut créer les contextes d'exécutions, les supprimer, distribuer les évènements aux différents threads pour appeler les handlers associés.

- ContextManager : Gère les différents contextes d'exécution, un contexte est créé au lancement du comportement puis un nouveau contexte est créé pour chaque handler puis il est supprimé à la fin de l'exécution du handler. On utilise cette classe pour synchroniser les handlers. Les différents handlers vont accéder a leur contexte d'exécution grâce à cette classe.

- Dispatcher : Permet de distribuer les évènements aux différant handlers enregistrés. 
 
- ExecutionContext : Le contexte d'exécution, il possède un thread qui est le thread pour lequel le contexte à été créé, il a aussi un dispatcher, pour enregistrer ses propres handlers sans les mélanger avec ceux des autres contexte. 


#####      d. interfaces

Les différentes interfaces que nous avons définis pour les handlers  des évènements et les comportements.

- BehaviorItemI : C'est une interface pour gérer les comportements.
- CmdHandlerI : Interface pour gérer l'évènement fin de commande.
- EventHandlerI : Interface pour attendre un évènement.
- HandlerListenerI : Interface pour attendre la fin d'un handler.


#####      e. item

Dans ce package on trouve les implémentations de l'interface BehaviorItemI.
Ces item sont utilisés dans une même liste c'est pourquoi elle on un interface commune.

- BehaviorFileItem : Représente un comportement qui a été importé ou téléchargé.
- NativeBehaviorItem :  Représente un comportement "natif". Le code de ces comportements est inclus dans le code de l'application ce sont les comportements par défaut.

#####      f. listener

Nous trouvons dans ce package tous nos listeners et handlers.

- CmdHandler : Implémentation de CmdHandlerI. 
- HandlerListner  : Implémentation de HandlerListenerI.
- RobHelperListener : Implementation de RoboboServiceHelper.Listener, ce listener est utilisé pour surveiller la création du Robobo manager. Le Robobo manager permet d'interagir avec le robot.(Voir code du projet [robobo](https://bitbucket.org/mytechia/robobo-framework))
- StatusListener : Ce listener est utilisé pour détecter les fins de commandes(i.e Dans les moteurs ne sont plus en mouvements). Le code du projet robobo ne propose pas de manière plus simple de savoir si une commande est terminée. (Voir code du projet [robobo](https://bitbucket.org/mytechia/robobo-framework))
- WaitEventListener : Le premier type de handler. Ce n'est pas à proprement parler un handler, permet d'attendre un évènement avant de reprendre son exécution.
- WhenEventListener : Le second type de handler, permet de définir une fonction à appeler lorsqu'un évènement survient.

##### g. loader

Ce package contient la classe BehaviorClassLoader pour charger dynamiquement une classe

##### h. natives

Ce package contient tous les comportements par défaut de l'application. Nous l'avons utilisé pour tester notre framework, sans avoir à compiler les comportements manuellement avant de les tester.

####   C. tools

Dans ce package nous trouvons des classes outils qui n'avait pas pas leur place dans les autres packages.
- FileRequest : Permet de faire une requête http et de récupérer un fichier.
- Utils : En ensemble de fonction pour gérer la copie de fichiers etc.
- XmlHandler et XMLParser : Deux classes pour gérer le parsing d'un fichier xml.

###  5. Évolution du code

Nous n'avons pas eu le temps d'implémenter toutes les fonctionnalités que nous voulions. Dans cette partie nous aborderons des fonctionnalités qui pourraient être ajouter plus ou moins facilement au projet.

La première et la plus évidente est la reconnaissance vocal. L'équipe du projet Robobo a préparé le code de leur projet pour pouvoir utiliser la reconnaissance vocal via un smartphone Android. Cet ajout nécessite la mise jour de RobDev.

On pourrait imaginer pouvoir accéder au réseau RobHub depuis l'application directement sans passez par le QRCode.
Il pourrait
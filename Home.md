# **Manuel du Développeur :**
# **RobApp** 

## **Sommaire**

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

###  3. Organisation du code

Nous allons parler de l'organisation du code, le code est découpé en trois packages principaux pour plus de lisibilité.
Nous détaillons chaque le contenue des packages dans les parties suivantes.

#### A. L'Application
Ce package est décomposé en quatre sous-packages, app, adapter, dialog et listener.
Il continent toutes les classes utilisées pour l'application c'est-à-dire les activités et ce qui leur est nécessaire pour fonctionner.
  
Dans le package app vous trouverez toutes les classes des activités de l'application.
* BaseActivity : L'activité de base , elle permet de gérer la partie commune de toutes les activités, le NavigationDrawer. Toutes nos activité ont un navigation drawer commun, pour simplifier sa création nous avons créé la classe BaseActivity qui permet de gérer la création et la gestion du navigation drawer. Si vous souhaitez créer une activité avec le même navigation drawer vous devez étendre cette classe et appeler la fonction setupNavigationDrawer après avoir définit le layout dans la fonction onCreate. Il faut aussi que vous définissiez les fichiers layout de votre activité correctement en appelant bien le le fichier du navigation drawer. Vous trouverez des exemples en regardant les layouts de nos activités. 

Exemple :   
`super.onCreate(savedInstanceState);`   
`setContentView(R.layout.activity_behavior);`   
`setupDrawer();`

####   B. Les comportements 
####   C. Autres
###  4. Fonctionnement
###  5. Évolution du code


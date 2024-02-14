Ci-dessous, vous trouverez les diagrammes UML créés pour la version 1.0 d'EasySave.

## Diagramme de classe

![Classe drawio (1)](https://github.com/yaniswav/EasySave/assets/116546117/dc9ee57c-e38a-42e4-94c6-5371f8488759)

Le diagramme de classe représente l'architecture du logiciel de sauvegarde EasySave. Voici une
explication détaillée :

1. **BackupManager**
: Il s'agit de la classe centrale gérant les sauvegardes. Elle utilise une liste de travaux
de sauvegarde (BackupJobs) et une stratégie de gestion de sauvegarde (IBackupManagerStrategy). Elle
offre des méthodes pour ajouter, exécuter et obtenir des informations sur les travaux de sauvegarde.

2. **IBackupManagerStrategy**
: C'est une interface définissant la méthode ExecuteBackupJob qui est
implémentée par des stratégies spécifiques comme SequentiallyBackupManagerStrategy et
MonoBackupManagerStrategy.

3. **BackupJob**
: Cette classe représente un travail de sauvegarde individuel avec des détails tels que le
nom, les répertoires source et cible, et le type de sauvegarde (complet ou différentiel).

4. **BackupState**
: Représente l'état d'une sauvegarde, incluant des informations telles que le nom, l'heure,
l'état (actif, fini, échoué), la progression, et les détails sur les fichiers à sauvegarder.

5. **BackupLog**
: Gère l'écriture des informations de sauvegarde dans un fichier log, incluant des détails
comme le nom, les fichiers source et cible, la taille des fichiers, le temps de transfert, etc.

6. **DirectoryInfos**
: Fournit des informations sur les répertoires, telles que la taille et le nombre de fichiers.

7. **IBackupJobStrategy**
: Cette interface définit la stratégie d'exécution d'un travail de sauvegarde.

## Diagrammes de séquence

Vous retrouverez ci-dessous le diagramme de séquence qui illustre les interactions entre les objets et les acteurs au sein du logiciel de sauvegarde.

![Diagramme de séquence V1 drawio (1)](https://github.com/yaniswav/EasySave/assets/98279610/6a6c9a1a-8bcb-4a89-a5a4-e425d450b44e)

Voici les étapes majeures de la sauvegarde :
 
1. L'utilisateur interagira avec la console en définissant les paramètres nécessaires pour lancer la sauvegarde.
2. La console sera responsable de transmettre la demande de sauvegarde au système de sauvegarde.
3. Le système de sauvegarde prendra en charge l'initiation de la sauvegarde.
4. **Durant la sauvegarde :**
- Le système de sauvegarde récupérera les fichiers à sauvegarder.
- Le système de sauvegarde se chargera de les écrire dans le répertoire de destination.

5. **Fin de sauvegarde** : Le système de sauvegarde informe la console de la fin de sauvegarde.

_Durant l'intégralité du processus, le système de sauvegarde écrira chaque action effectuée dans le fichier de journal et procédera également à la mise à jour du fichier de statut._

## Diagramme de cas d'utilisation 

![image](https://github.com/yaniswav/EasySave/assets/116546117/0cde25ce-e9f5-42a7-b114-9782ca49f3a1)

L'objectif d'un diagramme de cas d'utilisation est de représenter les différentes façons dont un utilisateur peut interagir
avec un système.
Le système, dans notre cas présent est le logiciel de sauvegarde.

1. "**User**"
: Représente l'acteur, c'est-à-dire la personne qui interagit avec le logiciel de sauvegarde.

2. "**Backup software**"
: C'est le système ou l'application de sauvegarde qui offre différentes fonctionnalités à l'utilisateur.

3. "**Creation of one or more savejob(s)**"
: Cas d'utilisation où l'utilisateur peut créer un ou plusieurs travaux de
sauvegarde.

4. "**Edit of a savejob**"
: Cas d'utilisation où l'utilisateur peut modifier les détails d'un travail de sauvegarde existant. C'est
un processus inclusif qui nécessite l'entrée de données.

5. "**Deletion of one or more savejob(s)**"
: Cas d'utilisation permettant à l'utilisateur de supprimer un ou plusieurs
travaux de sauvegarde.

6. "**Enter data**"
: Ce cas d'utilisation étendu est nécessaire pour l'édition d'un travail de sauvegarde. Cela implique que
l'utilisateur doit entrer des données pour modifier un travail de sauvegarde.

7. "**Request for execution**"
: L'utilisateur demande l'exécution d'un ou de plusieurs travaux de sauvegarde.

8. "**Execution of one or more savejob(s)**"
: C'est le processus qui est déclenché après une demande d'exécution, où
le ou les travaux de sauvegarde sont effectivement exécutés.


## Diagramme d'activités

Vous retrouverez ci-dessous le diagramme d'activité, qui illustre les actions possibles sur notre logiciel de sauvegarde.

![Diagramme d'activité V1 drawio (1)](https://github.com/yaniswav/EasySave/assets/98279610/55c135b6-d167-4fa6-b86a-f9f509840b7c)

Lors de la première utilisation, l'utilisateur sera invité à sélectionner la langue pour l'usage du logiciel. Tandis que pour les prochaines utilisations, il ne sera pas nécessaire de faire à nouveau ce choix.

Une fois dans l’interface, l’utilisateur aura plusieurs choix, il pourra :
-	Créer une sauvegarde ;
-	Modifier une sauvegarde ;
-	Supprimer une sauvegarde ;

Examinons chacune de ces étapes : 

•	Création de sauvegarde : Afin de créer la sauvegarde, l'utilisateur devra effectuer la configuration. Cela implique de spécifier le type de sauvegarde, de définir la source des fichiers à sauvegarder, ainsi que de choisir la destination.

•	Modification de la sauvegarde : Il existe plusieurs options pour personnaliser la sauvegarde, telles que la possibilité de modifier le nom, le type de sauvegarde, etc.

•	Suppression sauvegarde : L’utilisateur pourra décider de la sauvegarde à supprimer.


À la fin de ces étapes, il sera invité à confirmer ou annuler la sauvegarde, ce qui entraîne trois scénarios potentiels :
-	Renvoie d’erreur pour plusieurs raisons : plus d’espace disponibles, configuration incorrecte => il y a donc possibilité de visualiser les fichiers de logs 
-	Annulation de la sauvegarde selon l’utilisateur
-	Démarrage de la sauvegarde : possibilité de visualiser l’état de la sauvegarde


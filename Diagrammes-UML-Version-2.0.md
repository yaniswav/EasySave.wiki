Ci-dessous, vous trouverez les diagrammes UML créés pour la version 2.0 d'EasySave.

## Diagramme de classe

![Classe](https://github.com/yaniswav/EasySave/assets/116546117/5d79f885-7579-496a-9185-0a2c55902fe5)

Le diagramme de classe représente l'architecture du logiciel de sauvegarde EasySave. Voici une explication détaillée :

* **ICryptoSoftService & CryptoSoftAdapter** : Une interface pour le service de cryptage et son adaptateur, permettant de crypter des fichiers.
* **ILogFormatStrategy, JsonLogFormat & XmlLogFormat** : Une stratégie d'interface pour la gestion des formats de log avec des implémentations JSON et XML.
* **BusinessSoftwareDetector** : Composant pour détecter la présence de logiciels spécifiques avant d'exécuter une tâche.
* **ProgressConverter** : Convertit l'état d'avancement des opérations.
* **BackupManager** : Coeur du système, gère les tâches de sauvegarde à l'aide d'une stratégie spécifique et maintient une instance unique (singleton).
* **BackupJobViewModel** : Représente la vue modèle d'un travail de sauvegarde, incluant nom, statut, et progression.
* **BackupLog** : Enregistre les détails des opérations de sauvegarde, comme les fichiers sources et cibles.
* **IBackupManagerStrategy**, SequentiallyBackupManagerStrategy & MonoBackupManagerStrategy : Définit une stratégie pour exécuter des tâches de sauvegarde, avec des implémentations pour des exécutions séquentielles ou uniques.
* **DirectoryInfos** : Fournit des informations sur les dossiers, comme la taille et le nombre de fichiers.
* **BackupJob** : Représente une tâche de sauvegarde, incluant les répertoires source et cible, et le type de sauvegarde.
* **BackupState & BackupStateType** : Représente l'état d'une tâche de sauvegarde, y compris son avancement et son statut (Actif, Terminé, Échoué).


* **Indépendance fonctionnelle** : Des classes comme **ProgressConverter**, **JsonLogFormat**, **XmlLogFormat**, et **DirectoryInfos** fournissent des services ou des fonctionnalités qui sont utilisées de manière conditionnelle ou à la demande par d'autres composants du système. Elles sont conçues pour être réutilisables et indépendantes, ce qui leur permet d'être intégrées dans différents points du système sans nécessiter de liens directs permanents.

* **Modularité** : La séparation de ces classes vise à maintenir une architecture modulaire, facilitant la maintenance, l'évolution du système, et la réutilisation des composants dans différents contextes.

Ces classes peuvent interagir avec les autres à travers des mécanismes tels que l'injection de dépendances, les callbacks, ou les événements, sans nécessiter de relations explicites dans le diagramme de classe.

Vous pouvez consulter le diagramme de classe en format PDF, ci-joint : 
[UML.classe.pdf](https://github.com/yaniswav/EasySave/files/14293191/UML.classe.pdf)


## Diagramme de séquence
Vous retrouverez ci-dessous le diagramme de séquence qui illustre les interactions entre les objets et les acteurs au sein du logiciel de sauvegarde.

![Diagramme de séquence V2 drawio](https://github.com/yaniswav/EasySave/assets/98279610/77194cf8-1fcb-4ca8-9494-e961c4811785)

Vous retrouverez [ici](https://github.com/yaniswav/EasySave/wiki/Diagrammes-UML-Version-1.0#diagramme-de-s%C3%A9quence) le diagramme de séquence illustrant les interactions entre les objets et les acteurs flux présent lors de la version 1.0 du logiciel EasySave.

Voyons maintenant voir les nouveautés dans la version 2.0 :

## Diagramme de cas d'utilisation 

![image](https://github.com/yaniswav/EasySave/assets/116546117/d60072be-8849-4287-aa7b-93d620031b05)

## Diagramme d'activité

Vous retrouverez ci-dessous le diagramme d'activité, qui illustre les actions possibles sur notre logiciel de sauvegarde.

![image](https://github.com/yaniswav/EasySave/assets/98279610/b58be6e4-45e5-47e9-a587-28a5f03d0e3e)

Vous trouverez dans le lien suivant les actions qui étaient possibles à réaliser dans la version 1.0 : 
[ici](https://github.com/yaniswav/EasySave/wiki/Diagrammes-UML-Version-1.0#diagramme-dactivit%C3%A9s)

Comme vous pouvez le constater, notre logiciel bénéficie de nouvelles fonctionnalités dans cette dernière version. 

Plus spécifiquement, dans les paramètres de sauvegarde, les utilisateurs auront désormais la possibilité de choisir de chiffrer ou non leurs documents. 

En activant le chiffrement, ils pourront également consulter le temps nécessaire à cette opération dans les fichiers de journalisation, qui peuvent être générés dans deux formats différents (XML ou JSON). 
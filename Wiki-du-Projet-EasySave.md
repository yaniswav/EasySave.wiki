# Page d'Introduction

Bienvenue sur le wiki du projet **EasySave** développé par **ProSoft**. Ce projet vise à fournir une solution de sauvegarde robuste, flexible et facile à utiliser pour des environnements professionnels et personnels. Notre objectif est de créer un logiciel capable de gérer efficacement divers types de sauvegardes, offrant à la fois fiabilité et simplicité d'utilisation.

## Objectif du projet EasySave

Le projet **EasySave** a pour but de développer un logiciel de sauvegarde qui se distingue par sa facilité d'utilisation et sa robustesse. Il permet de créer jusqu'à cinq travaux de sauvegarde différents, avec la possibilité d'exécuter des sauvegardes complètes ou différentielles. Le logiciel est conçu pour être utilisable par des utilisateurs anglophones et francophones, rendant la sauvegarde des données accessible à un large public.

## Fonctionnalités

**EasySave** offre un large éventail de fonctionnalités, notamment :

- La création de jusqu'à cinq travaux de sauvegarde distincts.
- La prise en charge de sauvegardes complètes et différentielles.
- Une interface utilisateur disponible en anglais et en français.
- La sauvegarde de répertoires sur des disques locaux, des disques externes et des lecteurs réseau.
- La journalisation en temps réel des actions de sauvegarde dans un fichier log journalier.
- La mise à jour en temps réel de l'état d'avancement des travaux de sauvegarde dans un fichier unique.

## Public Cible

Ce wiki est destiné à un large éventail de publics, y compris :

- **Développeurs** : Ceux qui cherchent à comprendre la structure interne du logiciel, à contribuer au code ou à personnaliser le logiciel pour leurs besoins.
- **Contributeurs** : Individus intéressés par l'amélioration du logiciel par des suggestions, des corrections de bugs ou des ajouts de fonctionnalités.
- **Utilisateurs** : Personnes recherchant une solution fiable pour sauvegarder leurs données importantes, que ce soit dans un contexte professionnel ou personnel.

Nous espérons que ce wiki fournira toutes les informations nécessaires pour vous aider à utiliser, comprendre et contribuer à **EasySave**. Pour toute question ou suggestion, n'hésitez pas à nous contacter.





# Table des Matières

- [**Aperçu du Projet**](#aperçu-du-projet)
  - Description de haut niveau et objectifs du projet.
- [**Démarrage Rapide**](#démarrage-rapide)
  - Étapes pour configurer l'environnement de développement, incluant les prérequis comme Visual Studio 2019 et .NET Core 5.X.
- [**Architecture**](#architecture)
  - Vue d'ensemble de l'architecture du projet, incluant si possible un diagramme, et des descriptions brèves des composants principaux.
- [**Explication du Code**](#explication-du-code)
  - Analyse des modules/classes clés, en se concentrant sur `BackupModel.cs`, `ConfigModel.cs`, `LoggingModel.cs`, `StateModel.cs`, et les vues et viewmodels pour l'interface WPF.
- [**Logique des Travaux de Sauvegarde**](#logique-des-travaux-de-sauvegarde)
  - Explication détaillée de la création, gestion, et exécution des travaux de sauvegarde, en soulignant les différences entre les sauvegardes complètes et différentielles.
- [**Journalisation et Gestion de l'État**](#journalisation-et-gestion-de-létat)
  - Aperçus sur la manière dont l'application enregistre les activités et gère l'état, en mettant l'accent sur la structure et le but des fichiers de log et d'état.
- [**Guide de l'Interface Utilisateur**](#guide-de-linterface-utilisateur)
  - Pour la version 2.0 et au-delà, inclure un guide sur l'interface utilisateur WPF, expliquant les principales fenêtres et interactions utilisateur.
- [**Meilleures Pratiques et Décisions de Conception**](#meilleures-pratiques-et-décisions-de-conception)
  - Discussion sur pourquoi certains modèles (par exemple, le modèle de commande, MVC, MVVM) ont été choisis et comment ils bénéficient au projet.
- [**Dépannage et FAQ**](#dépannage-et-faq)
  - Problèmes communs que les développeurs ou les utilisateurs pourraient rencontrer et leurs solutions.
- [**Contribuer**](#contribuer)
  - Directives pour contribuer au projet, incluant le style de code, la stratégie de branching, et le processus de pull request.



# Commencer

Cette section vous guidera à travers les étapes nécessaires pour obtenir une copie du projet EasySave sur votre machine locale, configurer l'environnement de développement, et exécuter le projet pour la première fois.

## Cloner le dépôt

Pour commencer, vous aurez besoin d'une copie locale du dépôt. Ouvrez un terminal et exécutez la commande suivante :

git clone https://adresse_du_depot/EasySave.git


Remplacez `https://adresse_du_depot/EasySave.git` par l'URL réelle du dépôt GitHub.

## Configurer l'environnement de développement

1. **Installer Visual Studio 2019** : Assurez-vous que Visual Studio 2019 (version 16.3 ou ultérieure) est installé sur votre machine. Si ce n'est pas le cas, téléchargez-le depuis le [site officiel de Microsoft](https://visualstudio.microsoft.com/fr/vs/).

2. **.NET Core 5.X** : Le projet nécessite .NET Core 5.X. Vous pouvez vérifier si cette version est installée en exécutant `dotnet --version` dans le terminal. Sinon, téléchargez-le depuis le [site .NET de Microsoft](https://dotnet.microsoft.com/download/dotnet/5.0).

3. **Outils recommandés** : Bien que facultatif, l'installation d'ArgoUML peut être utile pour visualiser et modifier les diagrammes UML du projet.

## Exécuter le projet

Une fois l'environnement configuré, ouvrez le fichier de solution `.sln` du projet EasySave dans Visual Studio.

1. **Restaurer les packages NuGet** : Faites un clic droit sur la solution dans l'explorateur de solutions de Visual Studio et sélectionnez "Restaurer les packages NuGet" pour vous assurer que toutes les dépendances sont correctement installées.

2. **Construire le projet** : Appuyez sur `Ctrl+Shift+B` pour construire le projet.

3. **Exécuter le projet** : Appuyez sur `F5` pour démarrer le projet. Cela devrait lancer l'application console (pour la version 1.0) ou l'interface WPF (pour la version 2.0 et ultérieure).

## Tester l'installation

Pour vérifier que tout fonctionne comme prévu, suivez ces étapes :

- **Pour la version console (1.0)** : Essayez de créer un nouveau travail de sauvegarde en suivant les instructions à l'écran.
- **Pour l'interface WPF (2.0 et ultérieure)** : Explorez les différentes fonctionnalités de l'interface utilisateur pour vous familiariser avec les options disponibles.

Si vous rencontrez des problèmes, consultez la section [Dépannage](#Dépannage) ou soumettez un problème sur le dépôt GitHub du projet.






# 5. Architecture

L'architecture du projet EasySave est conçue pour être modulaire, flexible et extensible, permettant une évolution facile du logiciel à travers ses différentes versions. Cette section décrit l'organisation globale du projet, la circulation des données et l'interaction entre les différents composants.

## Conception Modulaire

EasySave est construit autour d'une **architecture modulaire** où chaque composant a une responsabilité clairement définie. Cette approche permet une maintenance et une mise à jour plus aisées du code, en plus de faciliter l'ajout de nouvelles fonctionnalités.

- **Models** : Contient les classes représentant les données et la logique de l'application. Cela inclut `BackupJob`, `ConfigModel`, `LoggingModel`, et `StateModel`.
- **Views** : Gère l'interface utilisateur pour la version 2.0 et ultérieures, utilisant WPF pour créer une expérience utilisateur graphique intuitive.
- **ViewModels** : Fait le lien entre les Models et les Views, en appliquant le patron MVVM pour séparer la logique d'affichage de la logique métier.

## Circulation des Données

Le flux de données au sein d'EasySave suit un parcours clair et organisé, garantissant que les opérations de sauvegarde sont effectuées de manière efficace et sécurisée.

1. **Initialisation** : L'application charge la configuration et initialise les travaux de sauvegarde à partir du `ConfigModel`.
2. **Exécution des Travaux** : Les utilisateurs initient des travaux de sauvegarde via l'interface utilisateur ou la ligne de commande, activant les méthodes `Start` dans `BackupJob` ou ses dérivés.
3. **Gestion des Fichiers** : Les opérations sur les fichiers, y compris la copie et la vérification de l'état, sont gérées par les méthodes dans `BackupJob` et ses classes enfants.
4. **Logging et État** : Tout au long du processus de sauvegarde, les informations sont enregistrées dans des fichiers de log via `LoggingModel`, et l'état actuel de chaque travail est mis à jour dans un fichier d'état via `StateModel`.

## Interaction Entre les Composants

Les interactions entre les composants d'EasySave sont conçues pour minimiser les dépendances et faciliter l'évolutivité.

- **Models et ViewModel** : Les `ViewModels` agissent comme intermédiaires entre les `Views` et les `Models`, récupérant les données nécessaires et répondant aux actions de l'utilisateur.
- **ViewModels et Views** : Les `ViewModels` mettent à jour les `Views` avec les données les plus récentes, permettant une réactivité et une mise à jour en temps réel de l'interface utilisateur.

## Diagramme de l'Architecture

![Diagramme d'Architecture](lien_vers_un_diagramme_en_ligne)

*Note* : Le diagramme ci-dessus illustre comment les différents composants d'EasySave interagissent entre eux, offrant une vue d'ensemble de l'architecture du logiciel.

---

En résumé, l'architecture d'EasySave est conçue pour être robuste, modulaire et facilement extensible, soutenant efficacement le développement continu du projet.









# Explication du Code

Dans cette section, nous allons explorer les principales classes ou modules de notre projet EasySave, notamment `BackupModel.cs`, `ConfigModel.cs`, `LoggingModel.cs`, et `StateModel.cs`. Pour chaque classe, nous discuterons de son objectif, des méthodes clés et des choix de conception.

## `BackupModel.cs`

### Objectif

La classe `BackupModel` représente un travail de sauvegarde dans notre application. Elle contient toutes les informations nécessaires pour effectuer une sauvegarde, y compris les répertoires source et destination, et le type de sauvegarde (complète ou différentielle). Cette classe est essentielle pour organiser et exécuter les sauvegardes de manière efficace.

### Méthodes Clés

- `Start()`: Cette méthode initie le processus de sauvegarde. Elle prépare l'environnement de sauvegarde, vérifie les répertoires et démarre la copie des fichiers.
  - **Entrées**: Aucune.
  - **Sorties**: Aucune.
  - **Effets secondaires**: Démarre le processus de sauvegarde et met à jour l'état de la sauvegarde.
- `CopyFileWithBuffer(string sourceFile, string destinationFile)`: Copie un fichier du répertoire source vers le répertoire cible en utilisant un tampon pour optimiser les performances.
  - **Entrées**: Chemin du fichier source (`sourceFile`), chemin du fichier destination (`destinationFile`).
  - **Sorties**: Aucune.
  - **Effets secondaires**: Le fichier est copié, et un log de l'opération est créé.

### Choix de Conception

Nous avons opté pour une structure orientée objet pour représenter les travaux de sauvegarde, permettant une meilleure encapsulation des données et des opérations liées à chaque sauvegarde. L'utilisation de méthodes protégées pour des opérations comme `CopyFileWithBuffer` permet de réutiliser le code au sein de classes dérivées sans exposer la logique interne.

## `ConfigModel.cs`

### Objectif

`ConfigModel` gère la configuration de l'application, y compris les paramètres de langue et les configurations des travaux de sauvegarde. Elle permet de charger, modifier et sauvegarder ces configurations de manière centralisée.

### Méthodes Clés

- `LoadCurrentLocale()`: Charge la locale actuelle à partir des paramètres de configuration de l'application.
  - **Entrées**: Aucune.
  - **Sorties**: Aucune.
  - **Effets secondaires**: Met à jour la locale utilisée par l'application.
- `AddBackupJob(BackupJobConfig jobConfig)`: Ajoute une nouvelle configuration de travail de sauvegarde.
  - **Entrées**: Configuration du travail de sauvegarde (`jobConfig`).
  - **Sorties**: Aucune.
  - **Effets secondaires**: La nouvelle configuration de travail de sauvegarde est ajoutée si elle ne dépasse pas le nombre maximal autorisé et n'existe pas déjà.

### Choix de Conception

Le modèle `ConfigModel` utilise le pattern Singleton pour assurer qu'une seule instance de la configuration est utilisée à travers l'application, évitant ainsi les incohérences. L'utilisation de `ConfigurationManager` pour la gestion des paramètres de configuration facilite l'accès et la modification des configurations sans nécessiter de manipulation directe des fichiers de configuration.

## `LoggingModel.cs` et `StateModel.cs`

Ces classes fournissent des fonctionnalités similaires pour le logging et la gestion de l'état des travaux de sauvegarde. `LoggingModel` enregistre les détails des opérations de sauvegarde tandis que `StateModel` suit l'état actuel de chaque travail de sauvegarde.

### Choix de Conception

L'utilisation de fichiers JSON pour le logging et le suivi de l'état offre une structure flexible et facilement extensible pour stocker et récupérer des informations. Cela facilite également l'intégration avec des outils de surveillance et d'analyse externes.




## `MainWindowViewModel.cs`

### Objectif

`MainWindowViewModel` sert de pont entre la vue `MainWindow` de l'interface utilisateur WPF et la logique métier de l'application EasySave. Cette classe ViewModel facilite la liaison de données (data binding) et la gestion des commandes initiées par l'utilisateur, rendant l'interface réactive et dynamique.

### Méthodes Clés

- `DeleteBackupJob(string jobName)`: Supprime un travail de sauvegarde spécifié par son nom.
  - **Entrées** : Nom du travail de sauvegarde (`jobName`).
  - **Sorties** : Aucune.
  - **Effets secondaires** : Si le travail de sauvegarde existe, il est supprimé et la liste des travaux de sauvegarde est mise à jour.
- `LoadBackupJobs()`: Charge la liste des travaux de sauvegarde configurés à partir du modèle de configuration.
  - **Entrées** : Aucune.
  - **Sorties** : Aucune.
  - **Effets secondaires** : Met à jour la liste des travaux de sauvegarde disponibles pour l'affichage dans l'interface utilisateur.

### Choix de Conception

L'architecture MVVM a été choisie pour séparer les préoccupations entre la logique d'affichage (Vue) et la logique métier (Modèle), avec le ViewModel agissant comme intermédiaire. Cela rend le code plus modulaire, facilite les tests unitaires et améliore la maintenabilité. L'utilisation de commandes et de liaisons de données assure une interaction fluide entre l'interface utilisateur et le modèle de données sans nécessiter de code impératif pour manipuler les éléments de l'interface.

## `ViewModelBase.cs`

### Objectif

`ViewModelBase` agit comme classe de base pour tous les ViewModel dans l'application, fournissant une implémentation par défaut pour l'interface `INotifyPropertyChanged` et la gestion des erreurs de validation des données (`INotifyDataErrorInfo`). Elle permet une notification automatique des changements de propriétés aux vues, ce qui est crucial pour la liaison de données bidirectionnelle en MVVM.

### Méthodes Clés

- `OnPropertyChanged(string propertyName)`: Déclenche l'événement `PropertyChanged` pour notifier les vues d'un changement de propriété.
  - **Entrées** : Nom de la propriété modifiée (`propertyName`).
  - **Sorties** : Aucune.
  - **Effets secondaires** : Les vues liées à la propriété sont mises à jour avec la nouvelle valeur.
- `ValidateProperty(string propertyName)`: Valide la propriété spécifiée et met à jour la collection d'erreurs si des violations sont trouvées.
  - **Entrées** : Nom de la propriété à valider (`propertyName`).
  - **Sorties** : Aucune.
  - **Effets secondaires** : La collection d'erreurs est mise à jour, ce qui peut déclencher la mise à jour de l'interface utilisateur pour refléter les erreurs de validation.

### Choix de Conception

L'héritage de `ViewModelBase` par les autres ViewModel simplifie le code en centralisant la logique de notification de changement de propriété et de validation des données. Cela favorise le principe DRY (Don't Repeat Yourself) et assure que tous les ViewModel bénéficient de fonctionnalités de base cohérentes, telles que la notification de changement et la gestion des erreurs de validation, réduisant ainsi la redondance et les erreurs.






# Logique des Travaux de Sauvegarde

Les travaux de sauvegarde dans EasySave sont définis, planifiés et exécutés à travers une série de classes et méthodes qui permettent une flexibilité et une fiabilité dans le processus de sauvegarde des données. Cette section explique comment ces travaux sont gérés, ainsi que les différences entre les sauvegardes complètes et différentielles, et comment l'application gère les erreurs et les logs.

## Définition et Planification

Un travail de sauvegarde est initialement défini par un ensemble de paramètres spécifiques, incluant :

- **Nom de la sauvegarde** : Identifie de manière unique le travail de sauvegarde.
- **Répertoire source** : Emplacement des fichiers et dossiers à sauvegarder.
- **Répertoire de destination** : Emplacement où les fichiers et dossiers seront sauvegardés.
- **Type de sauvegarde** : Complet ou différentiel.

Les utilisateurs peuvent définir ces travaux via l'interface console ou l'interface graphique (pour les versions 2.0 et ultérieures), permettant une planification flexible selon les besoins.

## Exécution

L'exécution d'un travail de sauvegarde peut être déclenchée manuellement par l'utilisateur ou programmée à des intervalles réguliers. EasySave gère l'exécution séquentielle de plusieurs travaux, assurant que chaque tâche est correctement traitée avant de passer à la suivante.

### Sauvegardes Complètes

Une sauvegarde complète copie tous les fichiers et dossiers du répertoire source vers le répertoire de destination, indépendamment de leur état précédent. Ce processus garantit que la destination est une réplique exacte de la source au moment de la sauvegarde.

### Sauvegardes Différentielles

À l'inverse, une sauvegarde différentielle n'enregistre que les fichiers qui ont été modifiés ou ajoutés depuis la dernière sauvegarde complète, économisant ainsi de l'espace de stockage et réduisant le temps nécessaire à l'exécution de la sauvegarde.






# Guide de l'interface utilisateur

Pour l'interface WPF (version 2.0 et ultérieures), EasySave présente une interface utilisateur graphique moderne et intuitive, facilitant la gestion des tâches de sauvegarde. Ce guide fournit un aperçu des fenêtres principales, des interactions utilisateur et de la navigation dans l'application.

## Fenêtre principale

La **fenêtre principale** sert de tableau de bord pour l'application EasySave. Elle offre un accès rapide aux fonctions clés telles que la création, la gestion et l'exécution des tâches de sauvegarde.

![image](https://github.com/yaniswav/EasySave/assets/116546117/47765a9c-0fb5-4389-82f3-a76e5d63e5e2)

### Création d'une tâche de sauvegarde

1. **Créer une nouvelle tâche** : Cliquez sur le bouton `Nouvelle Tâche` pour ouvrir l'assistant de création de tâche.
2. **Remplir les détails** : Entrez les informations nécessaires telles que le nom de la tâche, le répertoire source, le répertoire de destination et le type de sauvegarde (complet ou différentiel).
3. **Sauvegarder** : Cliquez sur `Sauvegarder` pour ajouter la tâche à votre liste de tâches.

### Gestion des tâches

- **Modifier** : Sélectionnez une tâche et cliquez sur `Modifier` pour ajuster ses paramètres.
- **Supprimer** : Pour supprimer une tâche, sélectionnez-la et cliquez sur `Supprimer`.

### Exécution des tâches

- **Exécuter une tâche** : Sélectionnez une tâche et cliquez sur `Exécuter` pour démarrer immédiatement la sauvegarde.
- **Exécution séquentielle** : Pour exécuter plusieurs tâches à la suite, utilisez la fonction `Exécuter tout`.




# Troobleshooting et FAQ

Cette section vise à fournir des réponses aux problèmes courants et aux questions fréquemment posées par les développeurs et les utilisateurs d'EasySave.

## Problèmes d'installation et de configuration

**Q : L'application ne démarre pas après l'installation. Que faire ?**

**R :** Assurez-vous que toutes les dépendances nécessaires sont installées, y compris .NET Core 5.X et Visual Studio 2019 16.3 ou supérieure. Vérifiez également que votre configuration système répond aux exigences minimales.

## Problèmes de sauvegarde

**Q : Comment résoudre une erreur de sauvegarde complète qui ne parvient pas à copier certains fichiers ?**

**R :** Vérifiez les autorisations du répertoire source et du répertoire cible. Assurez-vous que l'application a le droit d'accéder et de modifier les fichiers. Vérifiez également l'espace disque disponible pour éviter les problèmes de manque d'espace.

## Problèmes de journalisation

**Q : Que faire si le fichier journal ne contient pas toutes les entrées de sauvegarde ?**

**R :** Assurez-vous que le processus de sauvegarde s'exécute sans erreur. En cas d'erreur, le processus pourrait être interrompu avant d'écrire dans le journal. Vérifiez les logs d'erreur pour plus de détails sur l'échec.

## Problèmes de performance

**Q : L'application est lente lors de l'exécution de travaux de sauvegarde. Comment améliorer les performances ?**

**R :** La performance peut être affectée par la taille des fichiers et le nombre de fichiers à sauvegarder. Considérez la possibilité de réaliser des sauvegardes différentielles pour réduire la quantité de données traitées à chaque sauvegarde. Vérifiez également la santé de votre disque dur et envisagez d'utiliser un SSD pour améliorer les performances.

## Problèmes de cryptage

**Q : Le cryptage des fichiers échoue avec le message "Erreur de cryptage". Comment puis-je résoudre cela ?**

**R :** Vérifiez que le logiciel CryptoSoft est correctement installé et configuré. Assurez-vous également que les extensions de fichiers à crypter sont correctement définies dans les paramètres de l'application.

## Questions diverses

**Q : Où puis-je trouver plus d'informations sur la configuration des travaux de sauvegarde ?**

**R :** Consultez la documentation utilisateur sur la page principale du Wiki pour des instructions détaillées sur la configuration des travaux de sauvegarde et les options disponibles.

**Q : Comment puis-je contribuer au projet EasySave ?**

**R :** Les contributions sont les bienvenues ! Consultez la section "Contribuer" pour obtenir des instructions sur la manière de soumettre des bugs, des demandes de fonctionnalités, et des pull requests.

Si vous rencontrez un problème qui n'est pas couvert ici, n'hésitez pas à ouvrir un ticket sur le dépôt GitHub du projet ou à contacter l'équipe de support pour une assistance supplémentaire.


## Conclusion

Nous arrivons à la fin de ce wiki. Nous espérons que les informations fournies vous seront utiles et faciliteront votre compréhension du projet EasySave.

**Pour toute question supplémentaire**, n'hésitez pas à nous contacter.

**Rappelez-vous, la clé d'un excellent wiki GitHub réside dans la capacité à rendre des informations complexes accessibles et compréhensibles.** Utilisez un langage clair et concis, évitez le jargon autant que possible. Décomposez les explications en sections digestes, utilisez des points pour les listes et incluez des extraits de code ou des diagrammes pour illustrer vos points.

Merci d'avoir pris le temps de lire ce wiki. 


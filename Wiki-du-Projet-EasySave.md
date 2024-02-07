# Wiki du Projet EasySave

## Introduction

EasySave est une application console en C# qui permet la gestion de sauvegardes de fichiers et répertoires. Elle offre des fonctionnalités telles que la sauvegarde complète et différentielle, la configuration des travaux de sauvegarde via un fichier JSON, et un système de logs.

## Structure du Projet
Le projet est organisé en plusieurs dossiers et fichiers clés :

* **Models**: Contient les classes **BackupModel**, **ConfigModel** et **LoggingModel** qui représentent respectivement les travaux de sauvegarde, la configuration de l'application et la journalisation des actions.

* **Resources**: Inclut les fichiers de configuration JSON (**backupConfig.json** et **localesConfig.json**) qui stockent les informations des travaux de sauvegarde et la configuration des locales.

* **View**: Contient le fichier **View.cs** qui gère l'affichage et les interactions avec l'utilisateur.

* **ViewModel**: Inclut le fichier **ViewModel.cs** qui fait le lien entre la vue et le modèle.

## BackupModel.cs
Cette classe définit la structure de base d'un travail de sauvegarde avec les propriétés **Name**, **SourceDir**, **DestinationDir** et **Type**. Elle comprend deux sous-classes :

* **CompleteBackup** : Effectue une sauvegarde complète des fichiers et dossiers.
* **DifferentialBackup** : Prévue pour implémenter une sauvegarde différentielle (non implémentée dans l'exemple).

## ConfigModel.cs
Gère le chargement des configurations des travaux de sauvegarde et des paramètres locaux à partir des fichiers JSON. Permet également d'ajouter de nouveaux travaux de sauvegarde.

## LoggingModel.cs
Fournit une structure pour les entrées de journalisation (LogEntry) et un modèle pour la gestion de ces entrées (LogModel).

## backupConfig.json
Un fichier de configuration qui contient une liste des travaux de sauvegarde configurés.

## localesConfig.json
Stocke les informations sur les paramètres locaux et les langues disponibles pour l'application.

## View.cs
Contient la classe **View** qui utilise **ResourceManager** pour afficher les messages internationalisés à l'utilisateur et gérer le menu de l'application.

## ViewModel.cs
Actuellement un squelette pour une future implémentation de la logique de traitement des commandes de l'utilisateur.

## easySave-console.csproj
Le fichier projet pour la construction de l'application avec MSBuild. Spécifie les paramètres tels que le framework cible et les fichiers à inclure.

## Program.cs
Point d'entrée de l'application qui instancie le **ConfigModel** et démarre l'interface utilisateur via **View**.

## Contribution
Les contributions sont les bienvenues, veuillez suivre le guide de contribution pour maintenir la cohérence et la qualité du projet.

Remarque : La structure actuelle est conçue pour être facilement étendue et maintenue, avec une séparation claire des responsabilités entre les composants de l'application.

Pour plus d'informations sur le développement ou l'utilisation d'EasySave, veuillez vous référer à la documentation supplémentaire fournie avec l'application ou poser des questions via les issues GitHub du projet.
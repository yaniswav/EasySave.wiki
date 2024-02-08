## Introduction

EasySave est une application console en C# qui permet la gestion de sauvegardes de fichiers et répertoires. Elle offre des fonctionnalités telles que la sauvegarde complète et différentielle, la configuration des travaux de sauvegarde via un fichier JSON, et un système de logs.

## Structure du Projet
Le projet est organisé en plusieurs dossiers et fichiers clés :

* **Models**: Contient les classes **BackupModel**, **ConfigModel** et **LoggingModel** qui représentent respectivement les travaux de sauvegarde, la configuration de l'application et la journalisation des actions.

* **Resources**: Inclut les fichiers de configuration JSON (**backupConfig.json** et **localesConfig.json**) qui stockent les informations des travaux de sauvegarde et la configuration des locales.

* **View**: Contient le fichier **View.cs** qui gère l'affichage et les interactions avec l'utilisateur.

* **ViewModel**: Inclut le fichier **ViewModel.cs** qui fait le lien entre la vue et le modèle.

## BackupModel.cs
Objectif : Définit la structure de base et les fonctionnalités d'un travail de sauvegarde.
Méthodes Principales :
Start(): Lance le processus de sauvegarde. Cette méthode est virtuelle, permettant aux classes dérivées de fournir des implémentations spécifiques.
CopyFileWithBuffer(): Copie les fichiers de la source vers la destination en utilisant un tampon pour optimiser les performances.

* **CompleteBackup.cs & DifferentialBackup.cs ** : Effectue une sauvegarde complète des fichiers et dossiers.
Objectif : Ces fichiers étendent la classe BackupModel pour implémenter des stratégies de sauvegarde spécifiques.
Méthodes Principales (CompleteBackup) :
Start(): Surcharge la méthode Start de BackupModel pour effectuer une sauvegarde complète.

## ConfigModel.cs
Objectif : Gère le chargement des configurations de l'application et des travaux de sauvegarde à partir des fichiers JSON.
Méthodes Principales :
LoadBackupJobs(): Charge les configurations des travaux de sauvegarde.

## LoggingModel.cs
Objectif : Gère la journalisation des détails des travaux de sauvegarde.
Méthodes Principales :
LogFileTransfer(): Journalise les détails du transfert de fichiers pendant les sauvegardes.

## View.cs & ViewModel.cs
Objectif : Facilite l'interaction de l'utilisateur avec l'application console.
Méthodes Principales (View) :
DisplayMenu(): Affiche le menu principal et gère les sélections de l'utilisateur.

## backupConfig.json
Un fichier de configuration qui contient une liste des travaux de sauvegarde configurés.

## localesConfig.json
Stocke les informations sur les paramètres locaux et les langues disponibles pour l'application.

## easySave-console.csproj
Le fichier projet pour la construction de l'application avec MSBuild. Spécifie les paramètres tels que le framework cible et les fichiers à inclure.

## Program.cs
Point d'entrée de l'application qui instancie le **ConfigModel** et démarre l'interface utilisateur via **View**.

## Contribution
Les contributions sont les bienvenues, veuillez suivre le guide de contribution pour maintenir la cohérence et la qualité du projet.

Remarque : La structure actuelle est conçue pour être facilement étendue et maintenue, avec une séparation claire des responsabilités entre les composants de l'application.

Pour plus d'informations sur le développement ou l'utilisation d'EasySave, veuillez vous référer à la documentation supplémentaire fournie avec l'application ou poser des questions via les issues GitHub du projet.
# Application iOS – Gestion des traitements

> Application mobile iOS permettant de gérer ses traitements médicaux, de programmer des rappels personnalisés et de suivre son stock de médicaments.

**Statut :** En cours de développement  
**Plateforme :** iOS  
**Version minimale :** iOS 17  
**Distribution :** Non disponible sur l'App Store à ce jour

---

## Présentation du projet

Cette application mobile iOS a pour objectif de simplifier la gestion quotidienne des traitements médicaux.

Elle permet à l'utilisateur d'enregistrer ses différents traitements, de définir des horaires de prise personnalisés et de recevoir des notifications de rappel.

Chaque traitement dispose de ses propres paramètres, notamment son nom, sa quantité par prise et, facultativement, une photo de son emballage.

L'application intègre également un système de suivi automatique des stocks, mis à jour après chaque prise confirmée.

**Le projet est conçu pour fonctionner entièrement en local.** Aucune donnée personnelle n'est destinée à être partagée ou transmise à un serveur distant. Les informations restent stockées sur l'appareil de l'utilisateur.

## Fonctionnalités

### Gestion des traitements

- Ajout de plusieurs traitements.
- Nom du traitement obligatoire.
- Ajout facultatif d'une photo du médicament ou de son emballage.
- Définition des quantités nécessaires pour chaque prise.
- Configuration des horaires de prise.
- Gestion individuelle du stock de chaque traitement.

### Système de notifications

L'application permet de programmer des rappels personnalisés en fonction des horaires définis par l'utilisateur.

Lorsqu'un rappel est déclenché, l'utilisateur est invité à confirmer sa prise.

### Confirmation des prises

Après avoir ouvert l'application depuis une notification, une fenêtre de confirmation propose plusieurs possibilités :

- **Oui :** la prise est confirmée et le stock du traitement concerné est automatiquement diminué de la quantité prévue.
- **Non :** un nouveau rappel est programmé 30 minutes plus tard.
- **Juste cette fois :** l'utilisateur peut choisir un autre horaire de rappel ponctuel, sans modifier la programmation habituelle.

### Gestion automatique des stocks

Le stock de chaque traitement est actualisé en fonction des prises confirmées.

Exemples :
- Comprimés : diminution d'une ou plusieurs unités.
- Inhalateurs : diminution du nombre de doses utilisées.
- Autres traitements : diminution selon la quantité définie par l'utilisateur.

## Compatibilité

L'application est exclusivement destinée aux iPhone fonctionnant sous iOS 17 ou une version ultérieure.

### iPhone avec Dynamic Island

- iPhone 14 Pro et 14 Pro Max
- Gamme iPhone 15
- Gamme iPhone 16
- Gamme iPhone 17
- iPhone 18 Pro et 18 Pro Max
- iPhone Air

### iPhone avec Touch ID

- iPhone SE (2e génération)
- iPhone SE (3e génération)

### iPhone avec encoche (Notch)

- iPhone XS et XS Max
- iPhone XR
- iPhone 11 et 11 Pro
- iPhone 12 et 12 Pro
- iPhone 13, 13 Pro et 13 Pro Max
- iPhone 16e
- iPhone 17e

### Autres appareils

- iPhone Duo

La liste de compatibilité est susceptible d'évoluer au cours du développement. La compatibilité effective dépend de la version d'iOS installée et des caractéristiques de chaque appareil.

## Installation

L'application n'est actuellement pas disponible sur l'App Store.

Son installation nécessite une méthode de distribution alternative adaptée aux applications iOS en développement.

### Prérequis

- Posséder un iPhone compatible.
- Disposer d'iOS 17 ou d'une version ultérieure.
- Activer le mode développeur lorsque la méthode d'installation utilisée le nécessite.

Les instructions d'installation détaillées seront ajoutées ultérieurement.

## Confidentialité et stockage des données

La confidentialité constitue l'un des principes fondamentaux du projet.

L'application est développée dans une logique de fonctionnement local :

- Aucune création de compte prévue.
- Aucun partage de données personnelles.
- Aucun serveur distant nécessaire au fonctionnement prévu.
- Aucune transmission des informations relatives aux traitements.
- Stockage des données directement sur l'appareil.

L'objectif est de garantir à l'utilisateur un contrôle total sur ses informations personnelles.

## État du développement

**Projet en cours de développement.**

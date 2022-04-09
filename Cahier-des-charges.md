# Membres du groupe
Ilyas Boillat<br>
David Oktay<br>
Milán Cerviño

# Contexte 
Dans le cadre du cours de développement Web à la HE-Arc Ingénierie, un groupe de 3 étudiants de troisième année de la filière Développement Logiciel et Multimédia réalise un projet qui a pour but de développer une application Web avec le framework Django.

Le projet à pour but pédagogique de former les étudiants au framework Django et de mettre en pratique les ateliers étudiés durant les cours associés.

# Description 

Le projet consiste à créer des événements et l'associer à un emplacement sur une carte.

Ces événements pourront être publics ou partagés uniquement à des amis. Pour utiliser l'application, l'utilisateur n'a pas besoin de s'enregistrer tant qu'il ne souhaite pas créer d'événements.L'utilisateur peut ainsi rechercher des utilisateurs et les ajouter en tant qu'amis.

Finalement, cette application permet donc de retrouver des événements à proximité.

# Objectifs

L'objectif du projet est de créer une application web en utilisant le framework Django implémentant les fonctions principales listées ci-dessous. Le but final du projet est d'avoir une application déployée et utilisable par tout le monde.

## Fonctions principales

### Création d'événements
- Création/Recherche/Modification/Suppression d'évenements;
- Un évenement est défini par :
  - Un titre;
  - Une description;
  - Une position;
  - une image
  - Une date de début et de fin;
  - Une accessibilité (public ou amis uniquement).
- Un invité peut uniquement visualiser les événements publique.

### Gestion utilisateurs
- Créer un compte;
- Ajouter des amis;
- Accepter/Refuser une demande d'ami;
- Visualiser la liste d'amis;
- Supprimer un ami.

### Gestion carte
- Visualiser les événements à proximité;
- Rechercher un lieu;
- Afficher un événement depuis la carte (popup).

## Fonctions secondaires

### Système de notification
- Notification lors d'une demande d'ami;
- Notification lorsqu'un événement à proximité a été ajouté;

### Profil utilisateur
- Système de modification de profil :
  - Importation d'une photo de profil;
  - Modification du mot de passe.

### Evénements 
- Participer à des événements (intérêt);
- Ajout d'image pour un événements;
- Catégoriser les événements:
  - Filtrer par catégorie;

# MindMap
![image](https://user-images.githubusercontent.com/91072148/155533637-560ded87-fc61-4803-86f1-8f0e548d98a1.png)

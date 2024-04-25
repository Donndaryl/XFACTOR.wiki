# # Dev

# Database
Mysql

# Backend 
L'application backend est developpé en Java la version 17 plus précisement, elle contient les API nécessaire pour pouvoir inteagir avec la base de donné.
Plusieurs packages ont été developpé à savoir : 
* Configuration : ici tout ce qui es en relation avec sécurité et le fonctionnement de l'application est définis;
* Controllers : le fameux controllers , utilisé ici pour pour une première étape de vérification avec de pouvoir réellement passer des ordres au composant en relation avec la base de donnée;
* entities : ou nous allons définir le notre model de donnée, qui est aussi l'image de notre base de donnée;
* execption : Gestion des execptions;
* JWT : pour Json Web Token, utilisé pour la gestion des clé d'authentification pour la connexion frontend backend
* Models;
* Repositories;
* Service: ici les différents fonction pour le CRUD avec la base de donée

# Frontend
Application angular 17, utilise node 17. Ici plusieurs composants sont developpés pour inteagir avec l'application Backend.

# # OPs

# Ngrok
utilisé pour exposer notre serveur jenkins qui est en local sur internetn ceci pour mieux communiquer avec le SCM (Source Code Management)
# Jenkins server
Il est installé en local, et nous permettra d'éffectuer des tâches tels que: 
* Automatisation des Builds: Jenkins permet d'automatiser le processus de construction des applications à partir du code source. Il peut récupérer le code depuis des systèmes de gestion de versions tels que Git, Subversion, etc., puis déclencher des builds automatiques selon un planning ou des 1. déclencheurs définis.
* Exécution de Tests: Jenkins facilite l'exécution de différents types de tests automatiques, tels que les tests unitaires, les tests d'intégration, les tests de régression, etc. Après chaque build, il peut déclencher l'exécution de ces tests pour vérifier la qualité du code.
* Intégration Continue: Jenkins favorise la pratique de l'intégration continue en permettant une intégration fréquente des modifications de code dans un référentiel partagé. Cela permet de détecter rapidement les éventuels problèmes d'intégration entre les différentes parties du code.
* Déploiement Continu: En plus de la construction et des tests, Jenkins facilite également le déploiement continu des applications. Il peut automatiser le processus de déploiement sur différents environnements tels que les environnements de développement, de test, de pré-production et de production.
* Extensibilité: Jenkins est très extensible grâce à son écosystème de plugins. Il existe une large gamme de plugins disponibles pour étendre les fonctionnalités de Jenkins selon les besoins spécifiques d'une équipe ou d'un projet.
* Surveillance et Notification (Grace au webHook): Jenkins offre des fonctionnalités de surveillance et de notification pour informer les développeurs des résultats des builds et des tests, ainsi que des éventuels problèmes rencontrés.

# Docker
Le logiciel Docker est une technologie de conteneurisation qui permet la création et l'utilisation de conteneurs Linux, nous pouvons donc pour chaque service de notre système le faire tourner dans un conteneurs.

# DockerHub
Après contruction de l'image Docker, il est pushé sur DockerHub de façon à être accéssible depuis l'internet l'ors de la création des différents conteneurs
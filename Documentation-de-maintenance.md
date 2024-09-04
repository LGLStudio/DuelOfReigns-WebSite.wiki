# Documentation de Maintenance

## Rapports d'incident
Pour consulter les rapports d'incident voir [Voir la page Gestion des Incidents](Gestion-des-Incidents)


## Objectifs
Cette documentation de maintenance vise à fournir des directives claires pour la gestion des incidents, la mise à jour des composants, et les procédures de maintenance régulières pour assurer la fiabilité, la disponibilité et la performance du site vitrine et des services associés (frontend sur Vercel, backend sur AWS EC2, et intégration Stripe).

## Table des Matières
1. [Gestion des Incidents](#gestion-des-incidents)
2. [Procédures de Maintenance](#procédures-de-maintenance)
3. [Mises à Jour des Composants](#mises-à-jour-des-composants)
4. [Surveillance et Vérifications](#surveillance-et-vérifications)
5. [Bonnes Pratiques](#bonnes-pratiques)

## Gestion des Incidents

### 1. Détection et Notification
- Les incidents sont détectés par des tests manuels réguliers ou par des utilisateurs internes avant le lancement public.
- Dès la détection d'un incident, l'équipe concernée (Frontend, Backend, SRE) doit être immédiatement notifiée via les canaux de communication internes (Slack, Email).

### 2. Classification des Incidents
- **Critique** : Affecte directement les fonctionnalités principales (ex. : téléchargement du launcher, transactions Stripe).
- **Majeur** : Affecte des fonctionnalités secondaires mais importantes (ex. : accès aux pages d'information).
- **Mineur** : Problèmes esthétiques ou fonctionnalités non critiques.

### 3. Procédures de Réponse
- **Identification** : Définir rapidement la cause de l'incident à l'aide de logs, de vérifications manuelles ou de diagnostics système.
- **Mitigation** : Appliquer des actions temporaires pour limiter l'impact (ex. : redirection temporaire, rollback).
- **Résolution** : Corriger la cause sous-jacente de l'incident.
- **Communication** : Mettre à jour les parties prenantes sur l'état de l'incident et la résolution.
- **Post-Mortem** : Rédiger un rapport d'incident pour documenter ce qui s'est passé, les causes, les actions entreprises, et les améliorations futures.

## Procédures de Maintenance

### 1. Maintenance Préventive
- **Vérifications Hebdomadaires** : Tester les liens critiques (ex. : téléchargement du launcher, paiements Stripe).
- **Revue des Règles de Sécurité** : Vérifier les configurations des pare-feu et des règles de sécurité AWS pour s'assurer qu'il n'y a pas de blocages non intentionnels.

### 2. Maintenance Corrective
- **Réparations** : En cas d'incident, appliquer les correctifs nécessaires rapidement selon les procédures de réponse.
- **Mises à Jour Correctives** : Appliquer les correctifs de sécurité et de performance identifiés.

## Mises à Jour des Composants

### 1. Planification des Mises à Jour
- **Frontend (Vercel)** : Les mises à jour doivent être testées sur un environnement de staging avant la mise en production.
- **Backend (AWS EC2)** : Utiliser des instances de staging pour tester les mises à jour des dépendances et configurations.
- **Stripe** : Valider les nouvelles versions de l'API Stripe sur un environnement de développement avant la mise en production.

### 2. Procédures de Déploiement
- **Déploiement Continu** : Utiliser des pipelines CI/CD pour automatiser le déploiement des mises à jour après les tests de validation.
- **Rollback** : Préparer des procédures de rollback en cas de défaillance lors d'une mise à jour.

## Surveillance et Vérifications

### 1. Vérifications Manuelles
- Effectuer des tests manuels réguliers sur les fonctionnalités critiques du site, y compris les téléchargements et les paiements.
- Vérifier la connectivité entre le frontend (Vercel) et le backend (AWS EC2) après chaque mise à jour.

### 2. Automatisation
- Mettre en place des scripts de vérification automatisés pour tester les liens et la connectivité après chaque déploiement.
- Considérer l'intégration d'outils de monitoring de base à l'avenir pour une détection proactive des problèmes.

## Bonnes Pratiques
- **Documentation** : Maintenir à jour la documentation de toutes les procédures et configurations. Utiliser le Wiki GitHub pour centraliser ces informations.
- **Revue de Code** : Inclure des vérifications spécifiques des liens et configurations critiques lors des revues de code.
- **Tests Réguliers** : Mettre en place des tests automatisés et manuels pour vérifier la fonctionnalité des principales caractéristiques du site après chaque changement.

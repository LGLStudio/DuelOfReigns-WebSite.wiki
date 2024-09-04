# Gestion d'incident
## Rapports d'incident
### [12.04.2024] - [Frontend]
#### Résumé de l'Incident
Le site en anglais de l'application vitrine était indisponible en raison d'une mauvaise utilisation de la bibliothèque de traduction i18n. L'incident a été détecté et résolu rapidement sans impact financier majeur.

#### Chronologie
- **09h30** : Détection de l’incident et notification du développeur frontend.
- **10h00** : Résolution complète et clôture de l’incident.

#### Impact
- Les utilisateurs de la version anglaise de l'application vitrine ont été affectés par cet incident.
- Pas de coût potentiel identifié en raison de l'absence d'une mise en œuvre à l'étranger.

#### Cause Racine
- Mauvaise utilisation de la bibliothèque de traduction i18n, entraînant une indisponibilité des traductions pour la version anglaise du site.

#### Améliorations et Actions Correctives
- Un balayage complet du site sera effectué par un tiers pour vérifier les éventuels manquements dans l'utilisation de la bibliothèque i18n.

#### Leçons Apprises
- Il est essentiel de prévoir, dans la mesure du possible, l'inclusion de tests unitaires et de tests utilisateur systématiques pour éviter ce type de problème à l'avenir.

#### Prochaines Étapes
- Intégrer systématiquement des tests utilisateur après chaque mise à jour de l'application pour vérifier la bonne implémentation des fonctionnalités et des traductions.


### [02.09.2024] – [Frontend]

#### Résumé de l'Incident
Un lien mort sur le site vitrine empêchant le téléchargement du launcher du jeu. L'incident a été causé par une erreur dans l'URL du fichier de téléchargement lors d'une récente mise à jour du frontend. Le problème a été résolu en mettant à jour le lien avec la bonne URL.

#### Chronologie
- **15h00** : Détection de l’incident par un développeur lors d'une vérification manuelle du site vitrine.
- **15h05** : Notification de l'équipe frontend et investigation immédiate pour identifier la source du problème.
- **15h10** : Identification de l'erreur dans le lien : l'URL pointait vers un emplacement incorrect sur le serveur de stockage.
- **15h20** : Mise à jour de l'URL dans le code du site vitrine pour pointer vers la bonne localisation du fichier.
- **15h25** : Vérification des modifications et validation du rétablissement de la fonctionnalité.
- **15h30** : Résolution complète et clôture de l’incident.

#### Impact
- Les utilisateurs étaient incapables de télécharger le launcher du jeu depuis le site vitrine.
- Impact limité car le site n'est pas encore ouvert au public et ne génère pas de trafic élevé.
- Pas d'impact sur d'autres fonctionnalités ou services, comme les paiements Stripe.

#### Cause Racine
- Une erreur de copie dans l'URL du fichier de téléchargement lors d'une mise à jour du frontend, résultant en un lien mort.

#### Améliorations et Actions Correctives
- Vérification de tous les liens critiques du site après chaque mise à jour pour s'assurer de leur validité.
- Mise en place d'un processus de revue de code plus strict incluant la vérification des URL.

#### Leçons Apprises
- Importance de tester les liens de téléchargement, surtout ceux critiques comme le launcher du jeu, après chaque modification du site.
- Nécessité d’automatiser la vérification des liens avec des outils qui peuvent détecter les URL mortes avant les mises en production.

#### Prochaines Étapes
- Intégrer des tests automatisés pour vérifier la validité des liens sur le site vitrine après chaque déploiement.
- Documenter la procédure de vérification des liens pour qu'elle soit incluse dans les revues de code futures.


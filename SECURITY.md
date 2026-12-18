# Politique de sécurité

## Signaler une vulnérabilité

Merci de **ne pas** ouvrir d'issue publique pour une faille de sécurité.

Utilisez le signalement privé de GitHub : onglet **Security → Report a vulnerability** du dépôt. Indiquez :

- la version ou le commit concerné ;
- les étapes de reproduction et l'impact estimé (données exposées, élévation de droits, campus concernés) ;
- si possible, une proposition de correctif.

Un accusé de réception est envoyé sous 72 heures. Le correctif est préparé en privé, puis publié avec une note dans le [CHANGELOG](CHANGELOG.md).

## Versions prises en charge

Seule la dernière version de la branche `main` reçoit des correctifs de sécurité.

## Mesures en place

| Domaine | Mesure |
|---------|--------|
| Authentification | Mots de passe hachés avec bcrypt ; sessions par jeton signé ; limitation des tentatives de connexion par compte et par adresse IP |
| Autorisation | Droits fins (RBAC) attribuables à des groupes, vérifiés côté serveur sur chaque route ; délégation bornée par les droits du délégant |
| Cloisonnement | Chaque requête est filtrée par les campus du compte ; des tests d'intégration vérifient qu'aucune donnée d'un autre campus ne fuit |
| Traçabilité | Journal d'activité de toutes les écritures sensibles et des connexions, consultable sur droit `audit.view` et exportable ; les secrets n'y figurent jamais |
| Configuration | En production, l'API refuse de démarrer avec un secret par défaut ou trop court ; l'adresse IP cliente n'est lue dans les en-têtes que derrière un proxy déclaré |
| Transport et en-têtes | nginx durci : CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, limitation de taille des requêtes |
| Données | Sauvegardes MySQL quotidiennes avec rotation ; chaque exécution est enregistrée et une alerte signale une sauvegarde manquante ou en échec |
| Dépôt | Aucun secret versionné (`.env`, sauvegardes et comptes de test exclus par `.gitignore`) |

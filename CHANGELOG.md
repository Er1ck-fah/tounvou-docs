# Journal des modifications

Toutes les évolutions notables du projet sont consignées ici.
Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) ; versionnement [SemVer](https://semver.org/lang/fr/).

## [Non publié]

### Modifié
- Le Directeur général reçoit les droits `campus.manage` et `user.manage` : il crée et modifie les campus, crée les comptes du personnel (secrétariat, coordination, enseignants…), modifie, désactive et réinitialise les comptes de campus. Les comptes à rôle global restent réservés à l'administrateur (migration 014 pour les installations existantes).

## [0.4.0] — 2026-12-17

### Ajouté
- **Gestion des campus** : fiches avec indicateurs (apprenants actifs, promotions, taux de remplissage, salles, enseignants, présence sur 7 jours, impayés), équipe de coordination et alertes de poste vacant.
- **Espace apprenant / parent** : notes publiées, moyenne pondérée, assiduité, prochaines séances et attestations ; compte créé depuis la fiche apprenant.
- **Centre de notifications** : retards de paiement, absences répétées, rentrées et promotions manquantes, examens TELC à venir, anomalies de sécurité, état des sauvegardes.
- **Suivi des sauvegardes** : chaque exécution de `scripts/backup.sh` est enregistrée ; alerte si la dernière sauvegarde réussie date de plus de 26 h.
- Export Excel du journal d'activité.

### Documentation et outillage
- Intégration continue GitHub Actions : formatage, analyse statique, tests unitaires avec détection de concurrence, tests d'intégration sur MySQL 8.4, build du frontend et des images Docker.
- README restructuré, document d'architecture, guide de contribution, politique de sécurité, modèles d'issue et de pull request.
- Cahier des charges et maquettes regroupés sous `docs/`.

### Modifié
- Menu latéral réduit en icônes seules, piloté par le bouton menu de la barre supérieure.
- Le code d'un campus devient immuable ; un campus ayant des promotions ou inscriptions actives ne peut plus être désactivé.

## [0.3.0] — 2026-12-17

### Ajouté
- Quitus de tranche et tableau financier par campus.
- Journal d'activité des utilisateurs, consultable sur le droit `audit.view`.
- Pointage du personnel par la coordination ou le secrétariat, limité à son campus.
- Configuration de production : compose dédié, nginx durci, sauvegardes avec rotation.

### Sécurité
- Limitation des tentatives de connexion par compte et par adresse IP.
- Refus de démarrage en production avec un secret faible ou par défaut.
- Lecture de l'adresse IP réelle uniquement derrière le proxy déclaré.

### Modifié
- Nouvelle page de connexion et langage visuel unifié sur tout l'espace de travail ; refonte de la barre latérale.

## [0.2.0] — 2026-12-17

### Ajouté
- Gestion des apprenants : suspension, filtres, export Excel.
- Import d'apprenants avec inscription et facturation ; générateur de données de démonstration et modèles d'import.
- Groupes d'utilisateurs aux droits modifiables, délégation bornée par les droits du délégant, droit `teacher.view`.
- Annuaire des enseignants : disponibilités, charge horaire, évaluations.
- Validation explicite des séances et vue hebdomadaire des présences.
- Impression des attestations de niveau et de participation.
- Page de profil personnel.

### Corrigé
- Statut initial des promotions calculé à partir de l'horloge du serveur.

## [0.1.0] — 2026-12-16

### Ajouté
- Socle : API Go, base MySQL, interface React bilingue FR/DE, authentification et rôles (Admin, DG, CG, coordination, secrétariat, enseignant).
- Campus, niveaux A1–C1, promotions mensuelles, inscriptions, frais d'inscription pour les nouveaux apprenants.
- Échéancier de scolarité (4 tranches au plus sur 30 jours), encaissements et kits.
- Séances, présences, évaluations du samedi et examen TELC à partir du B1.

### Sécurité
- Cloisonnement strict des données par campus, couvert par un test d'isolation.

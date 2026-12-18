<div align="center">

# Tounvou

**Plateforme de gestion d'une école de langue allemande multi-campus**
Scolarité · Pédagogie · Finances · Pilotage, en français et en allemand

![Go](https://img.shields.io/badge/Go-1.23-00ADD8?logo=go&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)
[![Licence: CC BY 4.0](https://img.shields.io/badge/Licence-CC%20BY%204.0-lightgrey.svg)](LICENSE)

<img src="docs/screenshots/tableau-de-bord.png" alt="Tableau de bord" width="900">

**Français** · [English](README.en.md) · [Deutsch](README.de.md)

</div>

> Dépôt public de documentation. Le code source de Tounvou est privé.

## Sommaire

- [Le besoin](#le-besoin)
- [Fonctionnalités](#fonctionnalités)
- [Rôles et droits](#rôles-et-droits)
- [Aperçu](#aperçu)
- [Architecture](#architecture)
- [Qualité et tests](#qualité-et-tests)
- [Mise en production](#mise-en-production)
- [Sécurité](#sécurité)
- [Organisation du code](#organisation-du-code)
- [Documentation](#documentation)
- [Licence](#licence)

## Le besoin

Un centre de langue allemande au Cameroun accueille chaque mois de nouveaux
apprenants, du niveau A1 au C1. Chaque niveau dure deux mois : cours cinq jours
sur sept, évaluation chaque samedi, examen de passage, puis examen TELC à partir
du B1. Les frais de formation se paient en quatre tranches au plus, dans les
30 jours. Plusieurs campus, chacun avec sa coordination et son secrétariat,
sont supervisés par la direction (Admin, DG, CG).

Tounvou remplace les registres et les tableurs par une application unique, où
chacun ne voit que **ses** campus et ne fait que **ce que ses droits permettent**.

## Fonctionnalités

| Domaine | Ce que fait l'application |
|---|---|
| **Scolarité** | Rentrées mensuelles, promotions et cohortes par niveau, dossiers apprenants (doublons détectés, suspension motivée), import Excel/CSV validé avant écriture, export Excel |
| **Pédagogie** | Emploi du temps généré (cours, répétitions, évaluations du samedi) avec détection des conflits, présences validées par séance, notes pondérées par module, passages de niveau selon des règles configurables, sessions TELC |
| **Enseignants** | Annuaire, disponibilités, charge horaire, évaluations ; pointage du personnel par le secrétariat du campus |
| **Finances** | Facturation automatique (inscription pour les nouveaux seulement, formation en 1 à 4 tranches), caisse multi-moyens (espèces, Orange Money, MTN MoMo, virement), reçus, **quitus par tranche**, impayés et relances, annulation tracée, kits d'apprentissage |
| **Pilotage** | Tableau de bord, **tableau financier** (facturé / encaissé / reste dû par niveau, promotion, campus ; retards par ancienneté ; export Excel comptable), fiches campus (remplissage, équipe, présence, reste à percevoir) |
| **Documents** | Attestations de fin de formation et de participation, numérotées et réimprimables à l'identique |
| **Espace apprenant / parent** | Compte ouvert par le secrétariat : échéancier et quitus, notes publiées, présences, séances à venir, certificats |
| **Administration** | Comptes, **groupes et droits modifiables** (délégation bornée), barèmes, salles, réglages, journal d'activité consultable et exportable, centre de notifications, suivi des sauvegardes |

## Rôles et droits

29 droits élémentaires, regroupés en groupes modifiables par l'administrateur ;
tout groupe peut recevoir n'importe quel droit. Les rôles livrés :

| Rôle | Portée | Exemples de droits |
|---|---|---|
| Administrateur | tous les campus | tout, y compris groupes, réglages et sauvegardes |
| Directeur général (DG) | tous les campus | supervision, finances, journal d'activité, gestion des campus et des comptes de campus |
| Coordination générale (CG) | tous les campus | supervision, promotions, emplois du temps, évaluation des enseignants |
| Coordination de campus | son campus | scolarité, pédagogie, présences, finances (lecture) |
| Secrétariat | son campus | inscriptions, caisse et quitus, pointage du personnel, import |
| Enseignant / répétiteur | ses promotions | présences, notes, propositions de passage |
| Apprenant / parent | son dossier | espace apprenant en lecture |

Le serveur reste l'unique autorité : l'interface masque ce qui n'est pas
permis, l'API le refuse et le trace.

## Aperçu

| Dossier apprenant | Tableau financier |
|---|---|
| <img src="docs/screenshots/dossier-apprenant.png" alt="Dossier apprenant" width="440"> | <img src="docs/screenshots/tableau-financier.png" alt="Tableau financier" width="440"> |

| Fiches campus | Tableau de bord |
|---|---|
| <img src="docs/screenshots/campus.png" alt="Fiches campus" width="440"> | <img src="docs/screenshots/tableau-de-bord.png" alt="Tableau de bord" width="440"> |

<sub>Captures réalisées sur les données de démonstration générées (noms fictifs).</sub>

## Architecture

```mermaid
flowchart LR
    U["Navigateur<br/>React + TypeScript"] -->|HTTPS| P["Reverse proxy TLS"]
    P --> N["nginx<br/>fichiers statiques, CSP"]
    N -->|/api/| A["API Go<br/>net/http"]
    A --> D[("MySQL 8.4")]
    B["scripts/backup.sh<br/>cron"] -->|dump + suivi| D
```

- **Monolithe modulaire** : une API Go (bibliothèque standard, sans framework)
  et une SPA React, déployées en deux conteneurs derrière nginx.
- **Règles métier pures** (`internal/domain`) : échéanciers, notes, passages,
  conflits d'emploi du temps… testées sans base de données (94 à 100 % de couverture).
- **Cloisonnement par campus** appliqué dans chaque requête SQL à partir des
  droits de l'utilisateur, relus en base à chaque appel.
- **Migrations SQL versionnées**, embarquées dans le binaire et appliquées au démarrage.

Détails et choix techniques : [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Qualité et tests

```bash
bash scripts/test.sh                  # → « TOUS LES TESTS PASSENT »
```

| Niveau | Contenu |
|---|---|
| Unitaires Go | 112 fonctions de test ; règles métier couvertes à 94–100 % |
| Intégration | 18 suites contre un vrai MySQL : droits, cloisonnement, finances, journal… |
| Interface | 102 tests Vitest + Testing Library, typage TypeScript strict |
| CI | GitHub Actions à chaque push et pull request : gofmt, go vet, tests avec `-race`, intégration MySQL, tests et build de l'interface, build des images Docker |

## Mise en production

```bash
cp .env.example .env                  # remplir chaque valeur
openssl rand -base64 48               # pour JWT_SECRET et les mots de passe MySQL
docker compose -f docker-compose.prod.yml --env-file .env up -d --build
```

- Avec `APP_ENV=production`, l'API **refuse de démarrer** si un secret manque,
  est trop court ou vaut une valeur de développement.
- Seule l'interface est publiée (`127.0.0.1:8000` par défaut). La base et l'API
  ne sont pas exposées : nginx relaie `/api/`. Placer un reverse proxy HTTPS
  (Caddy, Traefik, nginx) devant ; ne jamais exposer en HTTP simple.
- Mise à jour : `git pull` puis la même commande ; les migrations s'appliquent
  seules. Faire une sauvegarde avant.
- `ADMIN_PASSWORD` n'est lu qu'à la création du compte : changer ensuite le mot
  de passe depuis « Mon profil » et vider la variable.

### Sauvegardes

```bash
scripts/backup.sh -f docker-compose.prod.yml
```

Dump cohérent (`--single-transaction`), compressé et **vérifié** avant d'être
conservé, avec rotation (`BACKUP_KEEP_DAYS`). Chaque passage, réussi ou non,
est enregistré : l'application alerte l'administrateur si la dernière sauvegarde
a échoué ou date de plus de 26 h (Administration › Sauvegardes).

```cron
0 2 * * * cd /srv/tounvou && scripts/backup.sh -f docker-compose.prod.yml >> backups/backup.log 2>&1
```

Restauration (une sauvegarde de sécurité est faite avant) :

```bash
scripts/restore.sh backups/tounvou-AAAAMMJJ-HHMMSS.sql.gz --yes -f docker-compose.prod.yml
docker compose -f docker-compose.prod.yml restart api
```

Tester régulièrement une restauration dans une autre base
(`scripts/restore.sh FICHIER --yes --db tounvou_verif`) et copier les
sauvegardes hors du serveur.

## Sécurité

- Mots de passe hachés (bcrypt) ; sessions signées (HS256) de 12 h ; droits et
  statut du compte relus à chaque requête : un retrait s'applique immédiatement.
- Anti force brute : blocage de 15 min après 5 échecs par identifiant ou 30 par adresse.
- Cloisonnement par campus ; un délégué n'attribue que des droits qu'il détient lui-même.
- Journal d'activité de toutes les écritures, connexions, exports et refus
  d'accès (jamais le corps des requêtes ni les mots de passe).
- nginx : CSP stricte (aucun script externe ni inline), anti-iframe, `nosniff`.

Signaler une vulnérabilité : [SECURITY.md](SECURITY.md).

## Organisation du code

```
backend/
  cmd/api            point d'entrée : configuration, migrations, serveur HTTP
  cmd/demo           générateur de données de démonstration
  internal/domain    règles métier pures (sans E/S), testées unitairement
  internal/store     accès MySQL (requêtes, transactions)
  internal/api       routes, contrôle des droits, journal ; tests d'intégration z*_integration_test.go
  internal/auth      jetons, permissions, groupes
  migrations         schéma SQL versionné (001 → 014)
frontend/src
  pages/             un écran par module
  nav.tsx            menu et droits requis par entrée
  i18n.tsx           textes français / allemand
docs/                architecture, cahier des charges, maquettes, modèles d'import
scripts/             tests, sauvegarde, restauration
```

## Documentation

| Document | Contenu |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Architecture, modèle de sécurité, choix techniques |
| [docs/cahier-des-charges.txt](docs/cahier-des-charges.txt) | Besoin exprimé par l'école |
| [CHANGELOG.md](CHANGELOG.md) | Historique des évolutions |

## Licence

Cette documentation (textes et captures d'écran) est publiée sous licence
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/deed.fr)
([texte complet](LICENSE)). Vous pouvez la partager et l'adapter, y compris à des
fins commerciales, à condition de citer « Tounvou » et ce dépôt, et d'indiquer
les modifications effectuées.

Le logiciel Tounvou lui-même n'est pas couvert par cette licence : son code
source est privé.

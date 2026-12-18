# Architecture

Ce document décrit l'organisation de Tounvou, son modèle de sécurité et les
choix techniques qui le structurent, avec leurs raisons.

## Vue d'ensemble

```mermaid
flowchart TB
    subgraph Client
      SPA["SPA React + TypeScript<br/>(Vite, i18n FR/DE)"]
    end
    subgraph Serveur["Hôte Docker"]
      NGINX["nginx<br/>statiques, CSP, relais /api/"]
      subgraph API["API Go (net/http)"]
        MW["Middleware<br/>CORS · récupération · authentification · journal"]
        H["internal/api<br/>routes, droits, validation"]
        DOM["internal/domain<br/>règles métier pures"]
        ST["internal/store<br/>SQL, transactions"]
        MW --> H --> DOM
        H --> ST
      end
      DB[("MySQL 8.4")]
      BK["scripts/backup.sh (cron)"]
    end
    SPA -->|HTTPS| NGINX --> MW
    ST --> DB
    BK --> DB
```

Deux conteneurs applicatifs (API, interface) et une base. En production, seule
l'interface est publiée ; nginx relaie `/api/` vers l'API, qui n'est joignable
que sur le réseau Docker.

## Backend (Go)

| Paquet | Rôle | Dépendances |
|---|---|---|
| `cmd/api` | Configuration (refus des secrets faibles en production), migrations, serveur | tous |
| `internal/domain/*` | Règles métier : échéanciers et état des tranches, notes et passages, conflits d'emploi du temps, présences, certificats, inscriptions | **aucune E/S** |
| `internal/store` | Requêtes SQL, transactions, projections pour l'interface | `database/sql`, `domain` |
| `internal/api` | Routes REST, contrôle des droits, validation, journal | `store`, `auth`, `domain` |
| `internal/auth` | Jetons HS256, permissions, rôles et groupes, délégation | bcrypt |
| `migrations` | Schéma SQL versionné, embarqué (`embed`) | — |

**Pourquoi la bibliothèque standard** : le routeur de Go 1.22+
(`GET /api/v1/students/{id}`) suffit ; moins de dépendances signifie moins de
surface d'attaque et de mises à jour à suivre.

**Pourquoi des règles métier pures** : les calculs qui engagent l'école
(imputation des versements aux tranches, retards, moyennes pondérées, décisions
de passage) sont testés exhaustivement sans base (94–100 % de couverture),
puis réutilisés par le store et l'API.

### Requête type

1. `authed` vérifie le jeton, **relit en base** le compte (actif ?) et ses
   affectations : un retrait de droit ou une désactivation agit immédiatement,
   sans attendre l'expiration du jeton.
2. Le handler contrôle le droit sur le campus concerné (`Principal.Can(perm, campus)`)
   ou calcule une portée (`Principal.Scope(perm)` → `store.Filter`).
3. Le store applique la portée dans la requête SQL (`campus_id IN (…)`) : une
   liste ne peut pas contenir de données hors périmètre.
4. `tracked` journalise toute écriture : entrée métier avec avant / après quand
   le handler la fournit, sinon entrée générique (route, statut) ; les refus
   (403) sont tracés. Le corps des requêtes n'est jamais stocké.

### Conventions d'API

- Préfixe `/api/v1`, JSON, dates `AAAA-MM-JJ`, horodatages UTC (RFC 3339).
- Montants en **entiers FCFA** (pas de flottants pour l'argent).
- Erreurs : `{"error": {"code": "…", "message": "…"}}` ; 422 avec le détail par
  champ (`{"fields": {...}}`), 409 pour les conflits métier, 403 hors droits,
  404 pour ce qui est hors périmètre.
- Les exports (Excel) sont des routes dédiées, elles-mêmes journalisées.

## Modèle de sécurité

- **Droits élémentaires** (29) groupés en rôles ; les rôles sont modifiables
  et tout groupe peut recevoir n'importe quel droit.
- **Portée** : une affectation = un rôle sur un campus. Les rôles de direction
  (Admin, DG, CG) sans campus valent pour tous les campus.
- **Délégation bornée** : un responsable ne peut attribuer que des droits qu'il
  détient lui-même, sur son campus ; seul l'administrateur attribue les rôles globaux.
- **Comptes apprenants** : rôle `STUDENT` (droit `self.view`), rattachés à un
  dossier ; ils ne lisent que ce dossier, via une route dédiée.
- **Authentification** : bcrypt, sessions de 12 h, blocage après échecs
  répétés (par identifiant et par adresse IP), adresse réelle lue derrière nginx.

## Données

- MySQL 8.4, `utf8mb4`, UTC. Contraintes en base (clés étrangères, unicités,
  `CHECK`, colonnes générées) pour les invariants critiques : une seule facture
  d'inscription par apprenant, une facture de formation par inscription,
  4 tranches au plus, numéros de reçu et de quitus uniques.
- Les versements ne sont jamais supprimés : une annulation est logique, motivée
  et tracée.
- **Migrations** : fichiers `NNN_nom.sql` immuables une fois publiés, appliqués
  dans l'ordre au démarrage et notés dans `schema_migrations`.

## Frontend (React)

- SPA Vite + TypeScript strict, sans bibliothèque d'état : hooks et modules
  d'API typés par domaine (`records.ts`, `finance.ts`, `pedagogy.ts`, `system.ts`).
- **Navigation déclarative** (`nav.tsx`) : chaque entrée déclare la condition
  d'affichage selon les droits ; l'URL suit la page (`#/students`).
- **i18n** : dictionnaires FR / DE typés ; une clé manquante est une erreur de compilation.
- Accessibilité : rôles ARIA, libellés de formulaires, états annoncés
  (`role="status"` / `alert`) ; les tests interrogent l'interface comme un
  utilisateur (Testing Library).

## Exploitation

- `scripts/backup.sh` : dump cohérent vérifié, rotation, et suivi de chaque
  passage dans `backup_runs` ; l'API en déduit l'état (OK, en retard, en échec)
  et alerte l'administrateur.
- Centre de notifications calculé à la demande (rien n'est stocké) : retards de
  paiement, absences répétées, rentrée à préparer, examens TELC proches,
  incidents de sécurité, sauvegardes.

## Stratégie de test

| Niveau | Outil | Ce qui est vérifié |
|---|---|---|
| Domaine | `go test` | Règles métier, cas limites (échéances, arrondis, conflits) |
| API (mémoire) | `go test` | Authentification, journal, validation |
| Intégration | `go test -tags integration` + MySQL réel | Droits et cloisonnement de bout en bout, transactions, numérotation |
| Interface | Vitest + Testing Library | Parcours utilisateurs, affichage selon les droits, traductions |
| CI | GitHub Actions | Tout ce qui précède, plus gofmt, go vet, `-race` et build des images |

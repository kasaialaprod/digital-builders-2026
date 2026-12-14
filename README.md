# 🏀 CTH Lannion – Digital Mind

> Solution digitale réalisée dans le cadre d'un projet d'école pour le **Club Trégorrois Handisport de Lannion (CTH Lannion)**, club de basket fauteuil des Côtes-d'Armor.

---

## 📌 Sommaire

- [Le client](#-le-client)
- [Le projet](#-le-projet)
- [Fonctionnalités](#-fonctionnalités)
- [Stack technique](#️-stack-technique)
- [Installation](#-installation)
- [Variables d'environnement](#-variables-denvironnement)
- [Utilisation](#-utilisation)
- [Structure du projet](#-structure-du-projet)
- [API et webhooks (AIA)](#-api-et-webhooks-aia)
- [Déploiement](#-déploiement)
- [Contribuer](#-contribuer)
- [Accessibilité](#-accessibilité)
- [Équipe](#-équipe)

---

## 🤝 Le client

Le **CTH Lannion** est un club de basket fauteuil breton fondé en 1979. Il engage deux équipes en championnat de France (Elite Nationale et Nationale 3) et participe à des compétitions européennes. Le club mène aussi des actions de sensibilisation au handisport.

## 🎯 Le projet

**Problématique :** le club manque d'un outil centralisé pour communiquer sur ses matchs, attirer des partenaires et se faire connaître.

**Objectif :** un site web moderne et accessible (niveau AA du WCAG / RGAA), que le club met à jour lui-même depuis un back-office, avec le calendrier et les résultats des matchs, la présentation des joueurs, les actualités et un parcours en ligne pour devenir partenaire.

**Contexte :** projet réalisé par l'équipe **Digital Mind**, un groupe d'étudiants de [Nom de l'école], [Formation / année], dans le cadre du projet **Digital Builders 2026**, de [mois année] à [mois année].

## ✨ Fonctionnalités

- [ ] Page d'accueil présentant le club et ses équipes
- [ ] Calendrier et résultats des matchs, avec lien vers les highlights (YouTube)
- [ ] Présentation des joueurs et de leurs statistiques
- [ ] Actualités
- [ ] Page des partenaires
- [ ] **Demande de partenariat en ligne** (fonctionnalité métier) : le club publie ses offres, une entreprise envoie sa demande, le club la traite dans le back-office et une demande acceptée crée automatiquement la fiche du partenaire
- [ ] Lien externe vers les dons et adhésions (HelloAsso) : aucun paiement n'est traité par le site
- [ ] Formulaire de contact
- [ ] Back-office pour le club (compte éditeur aux droits limités)
- [ ] SEO éditable sur chaque page, `sitemap.xml` et `robots.txt` générés
- [ ] API REST et webhooks pour les workflows des AIA

## ⚙️ Stack technique

| Couche | Technologie |
|---|---|
| CMS | [Payload 3](https://payloadcms.com/docs) |
| Framework | [Next.js](https://nextjs.org/docs) 16 (App Router) |
| Langage | TypeScript |
| Exécution | Node.js 24 LTS |
| Base de données | PostgreSQL |
| Styles | [CSS Modules ou Tailwind : à préciser] |
| Stockage des médias | [S3 / R2 / Vercel Blob : à préciser] |
| Hébergement | [VPS ou Vercel : à préciser] |

## 📦 Installation

### Prérequis

- [Node.js](https://nodejs.org/) 24 LTS (la version exacte est dans `.nvmrc` : `nvm use`)
- [pnpm](https://pnpm.io/) (`corepack enable`)
- [Docker](https://www.docker.com/) pour lancer PostgreSQL en local
- Git

### Étapes

```bash
# 1. Cloner le dépôt
git clone https://github.com/kasaialaprod/digital-builders-2026.git
cd digital-builders-2026

# 2. Utiliser la bonne version de Node et installer les dépendances
nvm use
pnpm install

# 3. Configurer les variables d'environnement
cp .env.example .env
# puis remplir les valeurs (voir la section suivante)

# 4. Lancer PostgreSQL en local
docker compose up -d

# 5. Créer les tables de la base
pnpm payload migrate

# 6. Lancer le projet
pnpm dev
```

- Site : `http://localhost:3000`
- Back-office : `http://localhost:3000/admin`. Au premier lancement, Payload demande de créer le premier compte administrateur.

## 🔐 Variables d'environnement

Le fichier `.env` n'est jamais commité. `.env.example` liste les variables sans leurs valeurs.

| Variable | Rôle | Exemple en local |
|---|---|---|
| `DATABASE_URI` | Connexion PostgreSQL | `postgres://postgres:postgres@localhost:5432/cth` |
| `PAYLOAD_SECRET` | Clé de chiffrement des sessions (longue chaîne aléatoire) | générer avec `openssl rand -hex 32` |
| `NEXT_PUBLIC_SERVER_URL` | URL publique du site | `http://localhost:3000` |
| `WEBHOOK_SECRET` | Signature des webhooks envoyés aux AIA | chaîne aléatoire |
| `[STOCKAGE_*]` | Identifiants du stockage des médias | [à compléter selon le service choisi] |
| `[SMTP_*]` | Envoi des e-mails (accusés de réception) | [à compléter] |

## 🚀 Utilisation

| Commande | Description |
|---|---|
| `pnpm dev` | Lance le serveur de développement |
| `pnpm build` | Génère la version de production |
| `pnpm start` | Lance la version de production |
| `pnpm lint` | Vérifie la qualité du code |
| `pnpm payload migrate:create` | Crée une migration après une modification des collections |
| `pnpm payload migrate` | Applique les migrations à la base |
| `pnpm payload generate:types` | Régénère les types TypeScript des collections |

Le guide d'utilisation du back-office pour le club se trouve dans [`docs/guide-back-office.md`](docs/guide-back-office.md).

## 🗂️ Structure du projet

```text
src/
├── app/
│   ├── (frontend)/        # Pages du site public
│   └── (payload)/         # Back-office et API générés par Payload
├── collections/           # Matchs, Joueurs, Statistiques, Partenaires, Offres, Demandes…
├── globals/               # Navigation, pied de page, intégrations
├── access/                # Règles d'accès réutilisables (par rôle)
├── hooks/                 # Revalidation, webhooks, création des partenaires
├── endpoints/             # Endpoints personnalisés (demande de partenariat)
├── components/            # Composants de l'UI kit
└── payload.config.ts      # Configuration de Payload
```

[À ajuster à la structure réelle du dépôt.]

## 🔌 API et webhooks (AIA)

- **Accès :** compte dédié `integration`, authentifié par clé API, en lecture seule. En-tête : `Authorization: users API-Key <clé>`.
- **API REST :** chaque collection est disponible sur `/api/<collection>` (par exemple `/api/matchs`, `/api/demandes-partenariat`).
- **Endpoint personnalisé :** `POST /api/demandes-partenariat/envoyer` (formulaire public de demande de partenariat).
- **Webhooks :** un `POST` JSON est envoyé à l'URL configurée dans le back-office, signé avec `WEBHOOK_SECRET` (en-tête de signature HMAC).

| Événement | Déclencheur |
|---|---|
| `demande.creee` | Nouvelle demande de partenariat |
| `demande.statut_modifie` | Le club change le statut d'une demande |

La documentation complète des endpoints (paramètres, exemples de réponse, codes d'erreur) est dans [`docs/api.md`](docs/api.md).

## 🌐 Déploiement

- **Hébergement :** [à compléter une fois validé par le client], en HTTPS.
- **Mise en production :** [ex. déploiement automatique à chaque push sur `main`].
- **Version en ligne :** [lien vers le site déployé]

## 🤲 Contribuer

- `main` : version en production, protégée
- `dev` : version d'intégration
- `feature/<nom>` : une branche par fonctionnalité, fusionnée dans `dev` par pull request relue par un autre membre

## ♿ Accessibilité

Objectif : niveau AA du WCAG / RGAA. Les audits (Lighthouse, axe ou WAVE) et leurs corrections sont consignés dans [`docs/accessibilite.md`](docs/accessibilite.md).

## 👥 Équipe

Équipe **Digital Mind** :

| Membre | Rôle |
|---|---|
| [Prénom Nom] | Développement |
| [Prénom Nom] | Webdesign |
| [Prénom Nom] | Marketing (MKIT) |
| [Prénom Nom] | Automatisation (AIA) |

## 📄 Licence

Projet sous licence MIT : voir [`LICENSE`](LICENSE).

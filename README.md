# BetAnalytic

Application d'analyse de paris sportifs assistée par IA, avec 14 agents spécialisés.

## Fonctionnalités

- **Matchs et direct** : suivi des rencontres
- **Agents IA** : analyses, historique et débats entre agents
- **Signaux et coupons** : rapports par match
- **Salles** : discussions en temps réel par canaux
- **Experts** : candidatures, profils et contenus
- **Communauté** : concours, classement, points et parrainage
- **Administration** : engagement et candidatures d'experts

## Technologies

T3 Stack : Next.js 15, React 19, TypeScript, tRPC, Prisma, PostgreSQL, NextAuth, Tailwind CSS. Temps réel avec Ably, application installable (PWA).

## Installation

Prérequis : Node.js, pnpm et Docker (pour PostgreSQL).

```bash
cp .env.example .env    # puis renseigner les valeurs
docker compose up -d
pnpm install
pnpm db:push
pnpm dev
```

L'application s'ouvre sur http://localhost:3000.

Les clés et mots de passe vont uniquement dans `.env`, jamais dans un fichier suivi par Git.

## Commandes utiles

| Commande | Rôle |
|---|---|
| `pnpm build` | Compiler pour la production |
| `pnpm lint` | Vérifier le code |
| `pnpm format` | Mettre le code en forme |
| `pnpm db:studio` | Explorer la base de données |

## Structure

- `src/app` : pages et routes API
- `src/server` : API tRPC, authentification et base de données
- `src/components` : composants d'interface
- `src/lib` : agents, temps réel, notifications et services
- `prisma` : schéma de la base
- `data`, `research`, `rapports` : données et documents d'analyse

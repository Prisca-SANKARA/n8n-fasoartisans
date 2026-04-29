# FasoArtisans — Workflow n8n Onboarding

Workflow d'automatisation pour l'onboarding des artisans de FasoArtisans.bf.

## Pipeline
Formulaire → Webhook → Supabase → Email artisan → Notification admin

## Stack

- **n8n** — orchestration du workflow
- **Supabase** — base de données PostgreSQL
- **SMTP Gmail** — envoi des emails
- **Docker** — environnement d'exécution

## Lancer n8n avec Docker

```bash
docker-compose up -d
```

Ensuite ouvre `http://localhost:5678` et importe le fichier `fasoartisans-onboarding.workflow.json`.

## Importer le workflow

1. Ouvre n8n → menu "⋯" → "Import from file"
2. Sélectionne `fasoartisans-onboarding.workflow.json`
3. Configure tes credentials (Supabase + Gmail SMTP)
4. Active le workflow

## Variables à configurer

| Variable | Description |
|----------|-------------|
| Supabase URL | URL de ton projet Supabase |
| Supabase Service Role Key | Clé service_role Supabase |
| Gmail SMTP User | ton@gmail.com |
| Gmail App Password | Mot de passe d'application Google |

## Projet lié

- [FasoArtisans Landing Page](https://fasoartisans-landing.netlify.app)
- [Portfolio — Prisca SANKARA](https://github.com/Prisca-SANKARA/MON_PORTFOLIO)

---

Built by [Prisca SANKARA](https://github.com/Prisca-SANKARA)
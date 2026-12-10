# Nathan Serfaty

Fondateur de **[NSJ Agency](https://nsjagency.com)**, studio tech & design à Paris. Je conçois et je livre des SaaS, des applications web et des systèmes d'IA, de l'idée à la mise en production.

Mes dépôts publics sont surtout des projets d'école. L'essentiel de mon travail est en privé : clés d'API, données clients, code livré sous contrat.

## En chiffres

- **1 670 commits** dans **21 dépôts privés**, contre 77 en public
- **41 dépôts privés** au total : mes produits, ceux de l'agence et ceux de mes clients

## En ligne

- 🛒 **[destokr.com](https://destokr.com)** : marketplace B2B de déstockage entre professionnels
- 🦷 **[esmiles.ai](https://esmiles.ai)** : aide au diagnostic orthodontique par IA pour les dentistes
- 📊 **[dataanalyse.fr](https://dataanalyse.fr)** : analyse de données par IA (import, graphiques, rapports, questions en langage naturel)
- 🎨 **[nsjagency.com](https://nsjagency.com)** : le site de mon studio

## NSJ Agency

Studio fondé avec Jérémy Manset (direction artistique, branding, UI/UX). Je m'occupe du développement, de l'IA et du produit.

- **Ce qu'on fait :** MVP et sites web, produits SaaS, logiciels sur mesure, branding
- **Site nsjagency.com** : réservation d'appel, paiement, suivi des conversions
- **NSJ Growth Engine** : une équipe de 8 agents d'acquisition (SEO, Google Ads, contenu, prospection, closing, développement, analytics), pilotée depuis Telegram, avec budget, garde-fous et validation humaine avant chaque action externe

## [Destokr](https://destokr.com), marketplace B2B de déstockage (1 200+ commits)

Mon produit principal, en ligne.

- **Plateforme complète :** API FastAPI, frontend React Router 7 rendu côté serveur, Supabase (Postgres, Auth, Storage), paiements Stripe, interface français/anglais, PageSpeed mobile ≥ 90
- **Sécurité :** accès aux données verrouillé au niveau de la base, montants et statuts de commande calculés uniquement côté serveur, audits de sécurité appliqués
- **Moteur SEO/GEO autonome :** 14 workflows GitHub Actions qui planifient, rédigent, contrôlent, publient et retirent des articles, avec un agent Telegram pour suivre et piloter (`/status`, `/rapport`, `/pause`)
- **Growth Engine :** un agent qui mène des missions d'acquisition et d'activation, propose ses actions et ne les exécute qu'après approbation

## SaaS et plateformes livrés

- **[DataAnalyse](https://dataanalyse.fr) :** import CSV et Excel, profilage automatique, graphiques, synthèses par LLM, questions-réponses RAG sur les données (FAISS, pgvector), export PDF. FastAPI sur Google Cloud
- **Santé mentale :** portail d'orientation. Next.js 16, API NestJS, Postgres et pgvector, trois assistants IA sur AWS Bedrock, visioconférence AWS Chime, authentification Clerk, 13 documents de conformité
- **Prévisionnel financier pour entrepreneurs :** moteur financier et dossier de financement prêt à envoyer à une banque, à Bpifrance ou à un investisseur. Isolation des données par RLS, Stripe, 184 tests
- **Prévisionnel pour la restauration :** 6 formats d'établissement, moteur déterministe sur 36 mois, scénarios, assistante intégrée, tests de bout en bout
- **Analyse de dossiers de visa :** parcours Check, Review et Ask. 25 tables Postgres, RLS, MFA TOTP pour l'équipe interne, documents stockés en privé avec liens signés
- **Recrutement :** mise en relation PME et candidats avec un indicateur d'adéquation transparent, espaces recruteur et candidat, CV privés, conformité RGPD
- **Conversations clients d'hôtels :** RAG sur l'historique des échanges et rapports de direction (sentiment, causes racines, plan d'action à 30, 60 et 90 jours)
- **Site éditorial bilingue** avec CMS sur mesure pour une maison littéraire (Payload, Neon, Vercel Blob)
- **Lettres de motivation :** lecture des CV par OCR et extraction automatique des offres d'emploi
- **Contrats :** génération automatique de contrats Word à partir d'une base Monday
- **Prospection :** pipeline outbound LinkedIn et e-mail, avec CRM

## Contributions en équipe

- **[E-Smiles](https://esmiles.ai), orthodontie :** plateforme d'aide au diagnostic par IA pour les dentistes (interface, traduction anglaise, tri automatique des photos)
- **Fintech, gestion de patrimoine :** agrégation de comptes bancaires, transactions de change, tests Playwright
- **Agent vocal téléphonique pour l'e-commerce :** protection des appels contre la fraude, performances Lighthouse au-dessus de 90
- **Hackathon Mistral AI :** fine-tuning d'un modèle qui écrit du code de scraping

## Stack

TypeScript · Python · Next.js · React · NestJS · FastAPI · PostgreSQL · Supabase · Drizzle · Prisma · Stripe · AWS · Google Cloud · Vercel · Docker · GitHub Actions · Playwright · RAG · agents IA

## Travaillons ensemble

Un projet, une démo à voir, une collaboration ? Écris-moi, avec plaisir.

- 📫 **contact@nsjagency.com**
- 💼 [LinkedIn](https://www.linkedin.com/in/nathan-serfaty-11a620292)
- 🌐 [nsjagency.com](https://nsjagency.com)

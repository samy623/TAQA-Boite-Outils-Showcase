# Boîte à outils Microsoft 365, TAQA Morocco

*[English version](https://github.com/samy623/TAQA-Toolbox-Showcase)*

Portail de formation interne que j'ai conçu et développé seul pendant mon stage en génie logiciel (Université Laval, GLO-2580), de mai à juillet 2026, chez TAQA Morocco, premier producteur privé d'électricité au Maroc.

> Le code source appartient à TAQA Morocco et reste privé. Ce dépôt présente l'architecture, les choix techniques et des captures de l'application.

![Accueil de la Boîte à outils](https://samy623.github.io/assets/taqa-accueil.jpg)

## Le besoin

TAQA déployait Microsoft 365 (Copilot, Teams, SharePoint, Outlook, Planner) auprès de ses employés. Il fallait un endroit unique pour suivre des parcours de formation, retrouver les ressources et mesurer l'adoption.

## Ce que j'ai livré

- Une application web full-stack déployée sur le serveur interne et accessible aux quelque 830 employés (intégration au portail intranet en cours).
- Cinq parcours Microsoft 365, soit 32 leçons : vidéos, PDF, textes et quiz notés.
- Un espace administrateur pour créer les modules, ordonner les leçons et classer le contenu par domaine.
- Un tableau de bord de suivi : taux d'achèvement, moyenne aux quiz, progression par domaine.
- Les formations en personne auprès des employés et le mode opératoire de déploiement.

Évaluation de ma superviseure : 45 sur 45.

## Architecture

![Architecture back-end](https://samy623.github.io/assets/taqa-architecture.png)

```mermaid
flowchart LR
  C[Client Vue.js] -- REST --> API
  subgraph API[API ASP.NET Core 8]
    Ctrl[Contrôleurs] --> Svc[Services]
    Svc --> EF[Entity Framework Core]
  end
  EF -- SQL --> DB[(PostgreSQL dans Docker)]
  Svc -- chemins virtuels --> FS[(Stockage des médias)]
```

**Médias hors de la base.** Les vidéos de formation peuvent peser 500 Mo. Les stocker dans PostgreSQL aurait alourdi chaque requête et chaque sauvegarde. La base garde seulement le chemin du fichier ; les médias vivent dans un volume dédié, servi directement par l'API.

**Base conteneurisée.** PostgreSQL tourne dans Docker, ce qui rend l'environnement reproductible et simplifie le déploiement sur le réseau interne.

**Schéma évolutif.** Le modèle a évolué en 13 migrations Entity Framework Core : modules, leçons, quiz notés, étiquettes de domaine (plusieurs à plusieurs), progression par utilisateur avec reprise de la vidéo là où elle s'est arrêtée, rôles administrateur et apprenant.

## Captures

| Catalogue filtrable par domaine | Tableau de bord administrateur |
| --- | --- |
| ![Catalogue](https://samy623.github.io/assets/taqa-catalogue.jpg) | ![Tableau de bord](https://samy623.github.io/assets/taqa-dashboard.jpg) |

## Technologies

C# .NET 8 (ASP.NET Core), Entity Framework Core, PostgreSQL, Docker, Vue.js, Vue Router, Git, JetBrains Rider.

---

**English summary.** Internal Microsoft 365 training portal I designed and built on my own during my 2026 internship at TAQA Morocco. ASP.NET Core 8 REST API, Entity Framework Core and PostgreSQL in Docker, Vue.js front end. Five learning paths (32 lessons), an admin dashboard for completion and quiz results, deployed on the company's internal server and open to about 830 employees (intranet portal integration in progress). Supervisor evaluation: 45/45. Source code is owned by TAQA and stays private.

Samy Mouchrek · [Portfolio](https://samy623.github.io) · [LinkedIn](https://www.linkedin.com/in/samymouchrek/)

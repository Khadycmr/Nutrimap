# Nutrimap — Règles du projet

## Objectif

Développer une plateforme permettant aux utilisateurs de rechercher des établissements alimentaires selon leurs allergies et intolérances.

## Développement

- Utiliser du HTML5 sémantique.
- Privilégier un code lisible, maintenable et structuré.
- Séparer le HTML, le CSS et le JavaScript.
- Adopter une approche responsive et mobile-first.
- Respecter les maquettes Figma et le design system Nutrimap.

## Accessibilité — RGAA / niveau AA

- Respecter les contrastes de couleurs.
- Permettre la navigation au clavier.
- Ajouter des alternatives textuelles aux images informatives.
- Associer les champs de formulaire à des labels.
- Respecter la hiérarchie des titres.
- Ne pas transmettre une information uniquement par la couleur.

## Sécurité

- Ne jamais versionner le fichier `.env`.
- Ne jamais inscrire d'identifiants confidentiels dans le code.
- Utiliser `.env.example` comme modèle de configuration.
- Ne pas exposer directement PostgreSQL à Internet.
- Ne pas présenter les informations alimentaires comme une garantie d'absence d'allergènes.

## Conventions Git

- `main` : branche stable.
- `dev` : branche de développement.
- `feature/` : développement de nouvelles fonctionnalités.
- `fix/` : correction des anomalies.

Utiliser des messages de commit explicites :

- `feat:` nouvelle fonctionnalité
- `fix:` correction
- `docs:` documentation
- `style:` modification visuelle
- `refactor:` amélioration du code

## Environnement technique

- Docker Compose
- Nginx Alpine
- PostgreSQL 16 Alpine
- Port web : 8080
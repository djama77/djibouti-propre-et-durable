# Djibouti Propre et Durable

Plateforme numérique de signalement citoyen, de suivi des opérations d'assainissement et de pilotage territorial en République de Djibouti.

## État du projet

Le dépôt GitHub constitue la source de vérité du code. Le projet dispose d'un déploiement Vercel pilote et la documentation d'architecture, de sécurité et de mise en œuvre est en cours de consolidation.

**Point important :** l'audit du 2 décembre 2026 a constaté que le dépôt ne contenait alors que ce README, tandis que le déploiement Vercel examiné ne présentait qu'un fichier source HTML et aucun rattachement GitHub visible. La récupération et la synchronisation du code réellement déployé sont donc la première priorité. Les documents ci-dessous définissent une cible et ne signifient pas que tous les modules sont déjà implémentés.

## Périmètre territorial

Couverture cible des cinq régions de l'intérieur :
- Ali-Sabieh
- Dikhil
- Arta
- Tadjourah
- Obock

Les référentiels territoriaux doivent être vérifiés avant utilisation opérationnelle.

## Modules visés

- Signalement citoyen avec photo facultative et géolocalisation consentie.
- Numéro de suivi individuel.
- Modération, qualification et affectation des dossiers.
- Suivi des opérations d'assainissement et historique des interventions.
- Cartographie et tableaux de bord territoriaux.
- Exports et indicateurs soumis à des règles d'accès et de confidentialité.

## Socle technique déclaré

Le projet est prévu avec Supabase/PostgreSQL et PostGIS, et un hébergement Vercel. Le schéma de base, les politiques RLS, les fonctions et les variables d'environnement doivent être audités avant une mise en production.

## Documentation

- [Architecture cible](docs/ARCHITECTURE.md)
- [Sécurité et protection des données](docs/SECURITE-DONNEES.md)
- [Plan d'amélioration et critères de validation](docs/PLAN-AMELIORATION.md)

## Référence d'intégration

Le projet [HackTheTrash](https://github.com/samikciku/hackthetrash) est étudié comme référence possible pour le signalement photo + GPS, la cartographie publique, la modération et le suivi des interventions. Toute reprise de code doit faire l'objet d'une revue de licence, de sécurité, de dépendances et de compatibilité avec l'architecture existante. Aucune copie automatique n'est présumée avoir été réalisée.

## Déploiement

Application pilote : https://djibouti-propre-et-durable.vercel.app

Vercel doit être relié à ce dépôt et déployer le code de la branche de production. Les évolutions doivent passer par une branche dédiée, une pull request et des contrôles avant fusion.

## Principes

- Protection des données personnelles et séparation des accès par rôle et territoire.
- Données publiques agrégées ; aucune information personnelle ou position GPS précise exposée.
- Aucun objectif statistique fixé avant établissement d'un diagnostic initial.
- Traçabilité des signalements, décisions et interventions.
- Aucune réalisation institutionnelle annoncée sans validation par les responsables compétents.

## Avertissement

Le projet est un pilote technique. Les responsabilités institutionnelles, les référentiels territoriaux, les procédures, les indicateurs et les règles de conservation des données doivent être validés par les autorités compétentes avant une mise en production institutionnelle.

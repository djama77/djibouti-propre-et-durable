# Djibouti Propre et Durable

Plateforme numérique de signalement citoyen, de suivi des opérations d'assainissement et de pilotage territorial en République de Djibouti.

## État du projet

Le dépôt est initialisé. L'application pilote est déployée sur Vercel et utilise Supabase/PostgreSQL avec PostGIS.

## Référence d'intégration

Le projet [HackTheTrash](https://github.com/samikciku/hackthetrash) est étudié comme base de référence pour le signalement photo + GPS, la cartographie publique, la modération et le suivi des interventions. Son code doit être importé et adapté dans une branche dédiée, après vérification de l'arborescence, des dépendances, de la licence MIT et de la compatibilité avec l'architecture Supabase existante.

## Déploiement

Application : https://djibouti-propre-et-durable.vercel.app

## Principes

- Couverture territoriale des cinq régions de l'intérieur : Ali-Sabieh, Dikhil, Arta, Tadjourah et Obock.
- Protection des données personnelles et séparation des accès par rôle et territoire.
- Aucune cible statistique n'est fixée avant l'établissement d'un diagnostic initial.
- Les données publiques sont agrégées et ne doivent pas exposer les informations personnelles des déclarants.

## Avertissement

Le projet est un pilote technique. Les responsabilités institutionnelles, les référentiels territoriaux, les procédures et les indicateurs doivent être validés par les autorités compétentes avant une mise en production institutionnelle.

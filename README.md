# Djibouti Propre et Durable

Plateforme numérique de signalement citoyen, de suivi des opérations d'assainissement et de pilotage territorial en République de Djibouti.

## État du projet

Le dépôt contient le pilote web déjà déployé sur Vercel et connecté à Supabase/PostgreSQL avec PostGIS.

## Référence logicielle intégrée

Le dépôt source [HackTheTrash](https://github.com/samikciku/hackthetrash) est référencé comme **sous-module Git** dans `vendor/hackthetrash`, épinglé sur un commit précis. Il apporte une base de travail pour les signalements photo + GPS, la carte, la modération et le suivi des interventions.

Pour récupérer le sous-module lors d'un clonage local :

```bash
git clone --recurse-submodules https://github.com/djama77/djibouti-propre-et-durable.git
```

La plateforme applicative du projet source se trouve dans `vendor/hackthetrash/hackthetrash/`. Le sous-module conserve le dépôt amont complet, y compris ses autres dossiers de recherche et de démonstration.

## Adaptation Djibouti

- Remplacer les références, données de démonstration et coordonnées de Pristina.
- Couvrir les cinq régions de l'intérieur : Ali-Sabieh, Dikhil, Arta, Tadjourah et Obock.
- Préserver Supabase Auth et les politiques RLS du projet cible.
- Porter le stockage des photos vers Supabase Storage après audit.
- Ne jamais exposer de clé service-role dans le navigateur.
- Exiger une modération humaine avant publication des signalements.
- Contrôler les métadonnées EXIF et la confidentialité des déclarants.

## Déploiement

Application pilote : https://djibouti-propre-et-durable.vercel.app

Le sous-module source n'est pas encore configuré comme racine de déploiement Vercel. Le déploiement actuel du pilote reste indépendant.

## Principes

- Protection des données personnelles et séparation des accès par rôle et territoire.
- Aucune cible statistique n'est fixée avant l'établissement d'un diagnostic initial.
- Les données publiques sont agrégées et ne doivent pas exposer les informations personnelles des déclarants.

## Avertissement

Le projet est un pilote technique. Les responsabilités institutionnelles, les référentiels territoriaux, les procédures et les indicateurs doivent être validés par les autorités compétentes avant une mise en production institutionnelle.

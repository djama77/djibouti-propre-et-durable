# Architecture cible — Djibouti Propre et Durable

## 1. Finalité

Plateforme de signalement citoyen, de suivi des opérations d'assainissement et de pilotage territorial. Le périmètre couvre les cinq régions de l'intérieur : Ali-Sabieh, Dikhil, Arta, Tadjourah et Obock. Toute extension à Djibouti-ville doit être décidée explicitement.

## 2. Principes d'architecture

- **Source de vérité** : le dépôt GitHub contient le code réellement déployé.
- **Séparation des responsabilités** : interface publique, espace agent/modérateur et administration.
- **Données minimales** : ne collecter que les informations nécessaires au traitement d'un signalement.
- **Confidentialité par défaut** : coordonnées précises, identité et pièces jointes ne sont jamais publiques par défaut.
- **Traçabilité** : chaque changement de statut d'un signalement et chaque intervention sont historisés.
- **Territorialité** : les accès et tableaux de bord sont limités au périmètre géographique autorisé.
- **Aucune statistique inventée** : les indicateurs sont calculés à partir des données validées et affichent leur période et leur périmètre.

## 3. Architecture fonctionnelle

### Espace citoyen
- Déposer un signalement avec catégorie, description et photo facultative.
- Ajouter une position GPS avec consentement explicite ; proposer la saisie manuelle si la géolocalisation est refusée.
- Obtenir un numéro de suivi non prédictible.
- Consulter uniquement les informations de suivi autorisées.

### Espace agent et modération
- Consulter les signalements affectés à son territoire.
- Vérifier les doublons, la pertinence et les informations sensibles.
- Affecter un responsable ou une équipe.
- Faire évoluer le statut avec commentaire interne et date.
- Enregistrer une intervention, ses dates et son résultat.

### Espace pilotage
- Filtrer par région, commune, catégorie, statut et période.
- Présenter les volumes reçus, validés, en cours et clôturés.
- Afficher les délais de traitement uniquement si les dates nécessaires sont disponibles.
- Publier des données agrégées, jamais les coordonnées ou identifiants personnels.

## 4. Socle technique

Le README du projet mentionne Supabase/PostgreSQL avec PostGIS et le déploiement Vercel. La version actuellement déployée utilise un fichier HTML et charge le client Supabase depuis un CDN. Cette architecture doit être consolidée avant toute extension.

- Frontend : conserver temporairement l'interface existante, puis organiser les composants et services.
- Données : PostgreSQL/Supabase ; PostGIS uniquement pour les opérations géographiques nécessaires.
- Authentification : Supabase Auth pour les agents et administrateurs.
- Fichiers : stockage privé pour les photos originales ; publication éventuelle d'une copie modérée.
- Hébergement : Vercel, relié au dépôt GitHub et déployé depuis la branche de production.
- Configuration : variables d'environnement ; aucune clé privilégiée dans le navigateur.

## 5. Modèle de données cible

Les noms ci-dessous sont conceptuels. Ils ne doivent pas être appliqués comme migrations avant comparaison avec le schéma Supabase existant.

- `regions` : référentiel des régions.
- `communes` : communes rattachées à une région.
- `profiles` : profil applicatif lié à un utilisateur authentifié.
- `reports` : signalements, catégorie, description, statut, territoire et dates.
- `report_media` : références vers les photos stockées en privé.
- `assignments` : affectations des signalements aux équipes ou agents.
- `interventions` : opérations réalisées et résultats.
- `status_history` : historique immuable des changements de statut.
- `audit_logs` : événements d'administration et de sécurité.

Chaque table contenant des données sensibles doit avoir une politique RLS explicite. Les rôles et les périmètres territoriaux doivent être vérifiés côté serveur/base de données, pas seulement masqués dans l'interface.

## 6. Flux d'un signalement

1. Le citoyen saisit les informations et donne, s'il le souhaite, son consentement à la géolocalisation.
2. Le système valide les champs et applique des limites anti-abus.
3. Le signalement est créé avec le statut « reçu ».
4. Un agent habilité le modère et le qualifie.
5. Le signalement est affecté à un territoire et à une équipe.
6. L'intervention est enregistrée et son avancement historisé.
7. La clôture est justifiée par un résultat documenté.
8. Les tableaux de bord sont recalculés à partir des enregistrements validés.

## 7. Intégration et déploiement

- GitHub est la source de vérité.
- Chaque évolution passe par une branche dédiée et une pull request.
- Les contrôles automatisés doivent réussir avant fusion.
- Vercel doit être connecté au dépôt et déployer la branche de production.
- Les environnements Preview servent à vérifier les changements sans modifier la production.
- Les migrations de base de données doivent être versionnées et relues séparément.

## 8. État de validation

Cette architecture est une cible de travail, pas une preuve que tous les modules sont déjà opérationnels. Le schéma Supabase, les politiques RLS, les fonctions et les variables Vercel doivent être audités avant de déclarer l'application prête pour un usage institutionnel.

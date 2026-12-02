# Intégration de HackTheTrash — plan de portage

## Source
- Dépôt : https://github.com/samikciku/hackthetrash
- Sous-projet applicatif : `hackthetrash/`
- Licence annoncée dans le dépôt : MIT (à conserver avec les notices et attributions du code importé).

## Périmètre fonctionnel à reprendre
1. Signalement citoyen avec photo et géolocalisation.
2. Carte publique des signalements, avec statuts publiables uniquement après modération.
3. Tableau de bord des équipes habilitées.
4. Modération, détection des doublons et historique des décisions.
5. Parcours mobile et mise en attente des soumissions hors connexion.

## Adaptation obligatoire à Djibouti
- Remplacer les données de démonstration de Pristina par des données djiboutiennes validées.
- Configurer les cinq régions : Ali-Sabieh, Dikhil, Arta, Tadjourah et Obock.
- Ne pas importer les comptes, secrets, utilisateurs, données personnelles ou données de démonstration de la source.
- Préserver Supabase Auth et les politiques RLS déjà définies dans le projet cible.
- Évaluer le portage des API et du stockage de photos vers Supabase Storage ; ne pas exposer de clé service-role dans le navigateur.
- Garder les statuts, rôles et règles d'accès du cahier des charges Djibouti comme référence métier.
- Vérifier l'effacement des métadonnées EXIF des photos avant publication.
- Prévoir une validation humaine des signalements avant leur affichage public.

## Contrôles avant fusion
- Inventaire complet des fichiers, dépendances et scripts de la source.
- Vérification des licences des dépendances et conservation des mentions MIT.
- Audit des secrets, variables d'environnement, authentification, autorisations et téléversements.
- Tests de sécurité RLS, tests des parcours de signalement et tests mobiles.
- Vérification du build et du déploiement Vercel.
- Revue des données de démonstration pour s'assurer qu'aucune donnée du Kosovo/Pristina ne subsiste.

## État
Branche d'intégration préparatoire créée. Le code source de HackTheTrash n'a pas encore été copié : l'environnement d'exécution courant ne permet pas de cloner le dépôt Git distant en bloc. Cette branche ne doit donc pas être fusionnée ni considérée comme une intégration terminée.

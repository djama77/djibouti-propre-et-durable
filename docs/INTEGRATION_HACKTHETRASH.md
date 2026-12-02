# Intégration de HackTheTrash — suivi du portage

## Source référencée
- Dépôt amont : https://github.com/samikciku/hackthetrash
- Sous-projet applicatif : `hackthetrash/`
- Commit amont épinglé : `13733de301b8cc9cb9c3e6652fcb1c3e76d17b8a`
- Licence : le README amont annonce MIT et le sous-projet contient un fichier LICENSE MIT. Conserver ce fichier et les attributions avec le code repris.

## Mode d'intégration effectué
Le dépôt amont est ajouté en sous-module Git sous `vendor/hackthetrash`. Ce mécanisme référence un commit précis du dépôt original ; il ne copie pas physiquement chaque fichier dans l'historique du dépôt parent. Pour obtenir les fichiers, utiliser `git clone --recurse-submodules`.

## Fonctions de référence
1. Signalement citoyen avec photo et géolocalisation.
2. Carte publique des signalements.
3. Tableau de bord des équipes habilitées.
4. Modération et historique des décisions.
5. Parcours mobile et file d'attente hors connexion.

## Adaptation obligatoire à Djibouti
- Remplacer les données de démonstration et coordonnées de Pristina par des données djiboutiennes validées.
- Configurer Ali-Sabieh, Dikhil, Arta, Tadjourah et Obock.
- Ne pas importer les comptes, secrets, utilisateurs ou données personnelles de démonstration.
- Préserver Supabase Auth, les rôles et les politiques RLS du projet cible.
- Évaluer le portage des API et du stockage de photos vers Supabase Storage.
- Ne jamais exposer de clé service-role dans le navigateur.
- Vérifier l'effacement des métadonnées EXIF avant publication.
- Prévoir une validation humaine avant l'affichage public.

## Contrôles restant à effectuer
- Inventaire complet du code frontend, backend et mobile.
- Vérification des licences des dépendances.
- Audit des secrets, authentification, autorisations et téléversements.
- Adaptation de la configuration Next.js et du routage.
- Tests de sécurité RLS et des parcours utilisateurs.
- Build Vercel avec sous-module effectivement récupéré.
- Vérification qu'aucune donnée Pristina/Kosovo ne subsiste dans l'interface ou les graines de données.

## État
Sous-module créé dans la branche `integration/hackthetrash`. Aucun code amont n'est fusionné dans `main`. Le pilote Vercel existant n'est pas remplacé.

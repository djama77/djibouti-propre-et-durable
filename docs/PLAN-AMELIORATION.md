# Plan d'amélioration — Djibouti Propre et Durable

## Phase 0 — Reprise et sécurisation de la source

- [ ] Récupérer et versionner l'intégralité du code actuellement utilisé sur Vercel.
- [ ] Vérifier que le dépôt GitHub contient bien la version qui correspond au site public.
- [ ] Relier Vercel à `djama77/djibouti-propre-et-durable`.
- [ ] Identifier le schéma Supabase réel, les buckets, fonctions et politiques RLS.
- [ ] Vérifier les variables d'environnement sans afficher ni copier les secrets.
- [ ] Créer une sauvegarde de la base et vérifier la possibilité de restauration.

**Critère de sortie :** un commit GitHub identifiable correspond au code déployé et une procédure de retour arrière existe.

## Phase 1 — Socle citoyen

- [ ] Formulaire de signalement mobile et accessible.
- [ ] Catégories contrôlées et description limitée.
- [ ] Photo facultative, validation des formats et tailles.
- [ ] Géolocalisation facultative avec consentement et saisie manuelle.
- [ ] Numéro de suivi non prédictible.
- [ ] Messages d'erreur compréhensibles et prévention des doublons.

**Critère de sortie :** un signalement peut être créé et retrouvé sans exposer les données personnelles.

## Phase 2 — Traitement opérationnel

- [ ] Authentification des agents.
- [ ] Profils, rôles et périmètres territoriaux.
- [ ] Modération et affectation.
- [ ] Statuts documentés : reçu, à vérifier, validé, affecté, en cours, clôturé, rejeté.
- [ ] Historique des changements et journal d'audit.
- [ ] Enregistrement des interventions et pièces justificatives.

**Critère de sortie :** chaque dossier possède un responsable, un statut explicable et un historique consultable par les personnes autorisées.

## Phase 3 — Pilotage territorial

- [ ] Référentiel officiel des régions et communes, à valider.
- [ ] Cartographie avec précision adaptée au public.
- [ ] Filtres par territoire, catégorie, statut et période.
- [ ] Indicateurs calculés et documentés.
- [ ] Exports CSV/PDF réservés aux profils habilités.
- [ ] Affichage de la date de mise à jour et du périmètre de chaque indicateur.

**Critère de sortie :** les chiffres du tableau de bord sont reproductibles à partir des dossiers validés.

## Phase 4 — Qualité et mise en production

- [ ] Tests unitaires et tests des politiques RLS.
- [ ] Tests de parcours citoyen et agent.
- [ ] Tests mobiles et accessibilité.
- [ ] Analyse des dépendances et contrôle des secrets.
- [ ] Limitation de fréquence et journalisation.
- [ ] Environnements Preview/Production distincts.
- [ ] Procédure de sauvegarde, restauration et retour arrière.
- [ ] Validation métier et institutionnelle avant communication comme service officiel.

## Hors périmètre tant que les données ne sont pas validées

- Fixer des objectifs chiffrés de propreté ou de délais.
- Publier des classements de régions ou communes.
- Présenter des estimations comme des réalisations.
- Déclarer une intervention terminée sans preuve ou validation.

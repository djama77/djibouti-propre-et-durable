# Sécurité et protection des données

## Règles non négociables

1. Ne jamais placer une clé Supabase `service_role`, un secret ou un jeton privé dans le code frontend.
2. Considérer la clé `anon` comme publique : elle n'est acceptable que si les politiques RLS protègent réellement toutes les données.
3. Activer et tester RLS sur chaque table exposée par l'API.
4. Refuser par défaut tout accès non explicitement autorisé.
5. Limiter les agents à leurs régions/communes et aux dossiers qui leur sont attribués.
6. Garder les photos originales dans un bucket privé ; générer une copie publique uniquement après modération et suppression des métadonnées sensibles.
7. Ne jamais exposer publiquement le nom, le téléphone, l'adresse exacte ou les coordonnées GPS précises d'un déclarant.
8. Ne pas considérer le masquage d'un bouton dans l'interface comme une mesure de sécurité.
9. Journaliser les changements de statut, affectations, exports et actions d'administration.
10. Prévoir une durée de conservation et une procédure de suppression/rectification validées par le responsable du traitement.

## Matrice d'accès indicative

| Profil | Déposer | Voir les dossiers | Modifier | Administrer |
|---|---:|---|---:|---:|
| Visiteur/citoyen | Oui | Suivi par code limité | Non | Non |
| Agent | Non | Dossiers de son périmètre | Selon habilitation | Non |
| Superviseur régional | Non | Périmètre régional | Affectation et validation | Non |
| Administrateur | Non | Selon mandat | Oui | Oui |

Cette matrice est indicative : les profils réels et leur légitimité doivent être confirmés avant implémentation.

## Vérifications avant production

- Tester les accès anonymes et authentifiés sur chaque table.
- Vérifier qu'un agent d'une région ne peut pas lire les dossiers d'une autre région.
- Vérifier qu'un citoyen ne peut pas énumérer les signalements d'autrui.
- Vérifier les limites de taille/type des images et le contrôle des fichiers.
- Ajouter limitation de fréquence, validation serveur et protection contre les soumissions automatisées.
- Vérifier qu'aucun secret n'est présent dans l'historique Git, les journaux ou les réponses API.
- Tester les sauvegardes et une restauration réelle.
- Définir les contacts et la procédure de gestion d'incident.

## Données géographiques

La géolocalisation doit être facultative et expliquée. L'interface publique doit afficher une position approximative ou une zone agrégée, jamais les coordonnées exactes du domicile ou du déclarant. Les exports doivent appliquer les mêmes règles de confidentialité.

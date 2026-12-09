# Matrice de la vague 2

Aucune certification ne doit être revendiquée. ISO/IEC 27001:2022,
ITSG-33 et NIST SP 800-53 ne figurent ici que comme objectif en
convergence vers ces référentiels. Le statut Couvert ne doit être
utilisé que si la preuve dans le dépôt est complète. Sinon, le
statut doit être Partiel. Toutes les lignes ci-dessous sont Partiel.

Les identifiants ITSG-33 cités sont ceux de NIST SP 800-53.
Chaque section ci-dessous est une ligne de la matrice.

## Propriété du code

| Champ | Valeur |
| --- | --- |
| Contrôle | A.8.4 ; CM-5 |
| Exigence | L'écriture du code doit être restreinte. |
| Mis en œuvre | `*` vers `@gadboisjean1000-arch`. |
| Preuve | `.github/CODEOWNERS` |
| Job | Aucun job n'applique la règle. |
| Statut | Partiel |
| Écart | Protection de branche : propriétaire. |
| Propriétaire | `@gadboisjean1000-arch` |

## Archive et essai de restauration

| Champ | Valeur |
| --- | --- |
| Contrôle | A.8.13 ; CP-9 |
| Exigence | La copie doit être produite et testée. |
| Mis en œuvre | Bundle, SHA-256, essai, artefact 90 j. |
| Preuve | `.github/workflows/backup.yml` |
| Job | `sauvegarde` |
| Statut | Partiel |
| Écart | Même fournisseur, non chiffré, pas hors site. |
| Propriétaire | `@gadboisjean1000-arch` |

## Règle de sauvegarde

| Champ | Valeur |
| --- | --- |
| Contrôle | A.8.13 ; CP-9 |
| Exigence | La copie ne doit pas être dite hors site. |
| Mis en œuvre | `BACKUP.md`, formulation doit / ne doit pas. |
| Preuve | `BACKUP.md` |
| Job | `markdownlint-cli2` (forme du texte seul). |
| Statut | Partiel |
| Écart | La copie hors site reste due par le propriétaire. |
| Propriétaire | `@gadboisjean1000-arch` |

## Réserve de droits

| Champ | Valeur |
| --- | --- |
| Contrôle | A.5.32 ; CM-10 |
| Exigence | Les droits doivent être réservés, sans octroi. |
| Mis en œuvre | Avis propriétaire, français et anglais. |
| Preuve | `LICENSE` |
| Job | Aucun. Le lint Markdown ignore ce fichier. |
| Statut | Partiel |
| Écart | Défaut remplaçable. CM-10 non démontré. |
| Propriétaire | `@gadboisjean1000-arch` |

## Signalement des vulnérabilités

| Champ | Valeur |
| --- | --- |
| Contrôle | A.6.8, A.8.8 ; SI-2 |
| Exigence | Une faille doit être signalée en privé. |
| Mis en œuvre | Canal GitHub, délai visé 7 jours, aucun code. |
| Preuve | `SECURITY.md` |
| Job | `markdownlint-cli2` (forme du texte seul). |
| Statut | Partiel |
| Écart | Le délai de 7 jours n'a pas été exercé. |
| Propriétaire | `@gadboisjean1000-arch` |

## Gestion des clés

| Champ | Valeur |
| --- | --- |
| Contrôle | A.8.24 ; SC-12 |
| Exigence | Une clé privée ne doit pas être commitée. |
| Mis en œuvre | Interdiction écrite. Aucune clé présente. |
| Preuve | `KEY_MANAGEMENT.md` |
| Job | `markdownlint-cli2` (forme du texte seul). |
| Statut | Partiel |
| Écart | Pas de gestion de clés. Pas de contrôle technique. |
| Propriétaire | `@gadboisjean1000-arch` |

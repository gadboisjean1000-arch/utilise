# Sauvegarde

## Obligation

Le dépôt doit faire l'objet d'une archive Git hebdomadaire. Cette
archive doit être un `git bundle` de toutes les références
disponibles, avec une somme SHA-256. Le même job doit tester la
restauration : contrôle de la somme, `git bundle verify`, clone depuis
l'archive, et comparaison du SHA du HEAD avec celui du dépôt
d'origine. L'archive et la somme doivent être publiées comme artefact
GitHub et conservées 90 jours. Le workflow est
`.github/workflows/backup.yml`, job `sauvegarde`. Il doit aussi
pouvoir être lancé à la main.

## Interdiction

Cette copie ne doit pas être présentée comme une sauvegarde chiffrée
hors site. Elle doit rester décrite pour ce qu'elle est : une copie
sur l'infrastructure GitHub, chez le même fournisseur que le dépôt.
Une copie hors site ne doit pas être tenue pour réalisée.

## Écart

La copie hors site, chiffrée, chez un autre fournisseur, doit rester
à la charge du propriétaire. ISO/IEC 27001:2022 A.8.13 et CP-9
(ITSG-33 / NIST SP 800-53) ne doivent être cités que comme objectif
en convergence vers ces contrôles. Aucune certification ne doit être
revendiquée, ni ISO/IEC 27001, ni ITSG-33, ni FIPS.

## Hors périmètre

Le workflow ne doit pas être lu comme une copie des issues, des
demandes de tirage, des réglages ou des secrets. Seul l'historique
Git empaqueté est couvert. L'artefact expire après 90 jours. L'archive
ne doit pas être tenue pour chiffrée.

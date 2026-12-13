# Gestion des clés

## Constat

Ce dépôt ne contient pas de clé cryptographique, de secret, ni de
mécanisme de chiffrement. Aucun système de gestion de clés n'y est
mis en œuvre.

## Obligation

Une clé privée, un jeton ou un secret ne doit pas être commité. Le
dépôt ne doit pas définir d'algorithme, de longueur de clé, ni de
module cryptographique. FIPS, ISO/IEC 27001 et ITSG-33 ne doivent pas
être revendiqués. S'ils sont cités, ils ne doivent décrire qu'un
objectif en convergence vers eux.

## Écart

La définition opérationnelle et la mise en œuvre d'une gestion de
clés doivent rester à la charge du propriétaire, et seulement pour un
système qui aurait réellement de la cryptographie. Ce fichier ne doit
pas être lu comme cette mise en œuvre. ISO/IEC 27001:2022 A.8.24 et
SC-12 (ITSG-33 / NIST SP 800-53) ne doivent être cités que comme
objectif en convergence vers ces contrôles. Aucune certification ne
doit être revendiquée.

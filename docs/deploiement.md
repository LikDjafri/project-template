# Mise en ligne

Ce qu'il faut pour faire tourner le projet en production, et le refaire si besoin. Aucun secret ici : seulement où il se trouve.

## Les services
| Rôle | Service | Région | Contrat de sous-traitance (RGPD) |
|---|---|---|---|
| [Hébergement] | [...] | [...] | [oui / non] |
| [Base de données] | [...] | [...] | [...] |
| [E-mails] | [...] | [...] | [...] |
| [Nom de domaine] | [...] | — | — |

Vérifier le contrat avant de choisir un service : une offre gratuite n'en a pas toujours.

## Les secrets
| Secret | Où il est rangé | Qui l'utilise |
|---|---|---|
| [Clé de déploiement] | [Secrets GitHub] | [Workflow de déploiement] |

Un secret se saisit directement dans la console qui le reçoit, jamais dans le code ni dans une conversation.

## La livraison
[Comment une fusion sur `main` arrive en production, et comment vérifier que la nouvelle version est servie.]

## La base de données
[Comment une migration est appliquée en production, à la main ou automatiquement, avec la commande exacte.]

## Réglages hors du code
Ce qui se configure dans une console et ne vit dans aucun fichier du dépôt. À refaire à la main si l'environnement est recréé.
- [Réglage : où, valeur, pourquoi]

## Le nom de domaine
[Les enregistrements DNS et leur rôle.]

## À renouveler
| Quoi | Expire le | Où le renouveler |
|---|---|---|
| [Clé d'API] | [AAAA-MM-JJ] | [...] |
| [Nom de domaine] | [AAAA-MM-JJ] | [...] |

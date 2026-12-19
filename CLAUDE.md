# [Nom du projet]

## Le produit
- **Promesse :** [en une phrase, ce que l'appli permet]
- **Utilisateur cible :** [qui, précisément]
- **Statut :** [discovery | prototype | V1 en cours | en production]

Le cadrage complet est dans `docs/brief.md`. Lis-le avant toute décision fonctionnelle.

## Stack
[À compléter après le choix technique. Exemple : framework, base de données, hébergement.]

## Commandes
[À compléter. Exemple :]
- Lancer en local : `...`
- Lancer les tests : `...`
- Construire pour la production : `...`

## Structure du projet
[À compléter quand le code existe : où se trouve quoi.]

## Règles propres à ce projet
- Toute décision technique ou produit importante est consignée dans `docs/adr/`, un fichier par décision, selon le modèle de `docs/adr/README.md`.
- À la fin d'une session de travail, propose une entrée pour `docs/journal.md` en suivant son modèle. Attends ma validation avant de l'enregistrer.
- Les droits d'accès sont vérifiés côté serveur ou dans la base, jamais seulement dans l'écran.
- Aucune donnée réelle de personne (nom, e-mail, photo...) dans le dépôt, les tests ou la démo : utiliser des données fictives.
- Ne jamais écrire de données personnelles dans les journaux techniques.
- Tout réglage fait dans une console, hors du code, est noté dans `docs/deploiement.md`.
- [Ajouter ici les conventions spécifiques au projet.]

## Agent skills

### Issue tracker

Les issues et les specs sont suivies dans GitHub Issues, via la CLI `gh`. Voir `docs/agents/issue-tracker.md`.

### Triage labels

Les cinq labels par défaut : `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. Voir `docs/agents/triage-labels.md`.

### Domain docs

Contexte unique : `GLOSSARY.md` à la racine et décisions dans `docs/adr/`. Voir `docs/agents/domain.md`.

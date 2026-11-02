# Relais BMW CarData pour Chargenda

Petit relais personnel et gratuit qui lit la batterie de votre BMW (API officielle BMW CarData, avec votre accord) et la transmet à l'application [Chargenda](https://chargenda.app/). Il tourne sur **votre propre compte Cloudflare** : vos accès BMW restent chez vous, l'éditeur de Chargenda n'y a pas accès.

**Mise en place : suivez le tutoriel « Batterie automatique BMW CarData » dans l'appli** (Réglages › Aide et tutoriels). Il explique la partie BMW, le déploiement de ce relais, puis la connexion dans l'appli.

Ce dépôt contient :

| Fichier | Rôle |
| --- | --- |
| `src/index.js` | le relais (identique au code proposé dans l'appli) |
| `wrangler.jsonc` | sa configuration : espace de stockage `CARDATA` (créé automatiquement) et déclencheur toutes les 5 minutes |
| `.dev.vars.example` | les deux secrets à fournir au déploiement : `CLIENT_ID` et `RELAY_KEY` |

---

# BMW CarData relay for Chargenda

A small personal, free relay that reads your BMW's battery through BMW's official CarData API, with your consent, and passes it to the [Chargenda](https://chargenda.app/) app. It runs on **your own Cloudflare account**: your BMW access stays with you and the publisher of Chargenda has no access to it.

**Set-up: follow the "BMW CarData automatic battery" tutorial inside the app.** It covers the BMW side, deploying this relay and connecting it in the app.

---

© 2026 Nortier Simon. Tous droits réservés. / All rights reserved. Ce dépôt est publié pour permettre le déploiement du relais par les utilisateurs de Chargenda sur leur propre compte Cloudflare. / This repository is published so that Chargenda users can deploy the relay on their own Cloudflare account.

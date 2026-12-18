# Règles du dépôt — WarLike Visual Code

## Ce dépôt

Un éditeur de code autonome dans le navigateur : projets et fichiers gardés localement, complétion calculée sur place, Monaco en option avec repli sur un éditeur texte natif, et un pont facultatif vers WarLike Engine (fenêtre ouverte avec accord de l'utilisateur, protocole `postMessage`). Site statique ; `npm run build` assemble `dist/`.

## Avant de proposer un changement

```sh
npm run check
npm test
npm run build
```

## Interdit ici

- Envoyer le projet, un fichier ou une frappe vers un service externe ; exécuter le code de l'utilisateur pour calculer une suggestion (WL-LOCAL-001). La politique est `connect-src 'self'`.
- Rendre Monaco obligatoire : l'éditeur texte natif doit toujours permettre d'écrire et d'enregistrer.
- Assouplir le pont vers Engine : origine exacte, fenêtre ouverte par l'utilisateur, version de protocole, identifiant de session, limites de taille et de types. Pas d'envoi sans accord explicite.
- Annoncer la connexion à Engine comme fonctionnelle tant qu'Engine n'a pas déployé sa partie (WL-HONEST-001).
- Casser la relecture d'un projet déjà enregistré dans le navigateur sans migration (WL-DATA-001).
- Recharger Monaco ou une autre bibliothèque depuis un CDN, ou modifier les fichiers de `vendor/monaco` : on remplace le dossier entier depuis npm et on met `THIRD_PARTY_NOTICES.md` à jour.
- Un script écrit dans une page, un `onclick="…"` ou un script d'un autre site : la politique est `script-src 'self'` (WL-WEB-004).

## Autorisations

- Travail sur branche dédiée ; cinq pull requests ouvertes au plus (WL-PR-005).
- Ouvrir une PR, fusionner, modifier `main`, déployer ou toucher à Cloudflare : autorisation explicite du propriétaire (WL-PR-006).

## Règles communes

Ce dépôt suit la bible de production WarLike (dépôt `WarLike-Bible-`). Quand les capacités changent, le README et la version changent dans la même PR (WL-WORK-004).

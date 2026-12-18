# WarLike Visual Code (W Visual Code)

Éditeur de code **autonome**, accessible depuis un navigateur, pour les projets WarLike et les autres projets de programmation. Le dépôt est indépendant de WarLike Engine ; aucune connexion n’est requise pour écrire ou organiser des fichiers.

## Première version
- Interface à trois panneaux : explorateur de fichiers et projets, onglets de code au centre, plan de fichier sur la droite.
- WarScript (`.wls`), C#, JS/TS, Python, C/C++, JSON, HTML, CSS et Markdown.
- Monaco Editor chargé de manière facultative ; repli sur un éditeur texte natif s'il ne se charge pas.
- Création, renommage et suppression de fichiers, import de plusieurs fichiers, recherche par nom ou contenu.
- Sauvegarde locale avec `localStorage`, téléchargement de fichier, export/import de projet `.wvc.json` (v1, pas de ZIP ni synchronisation cloud).
- Analyse légère des délimiteurs/chaînes et du JSON ; **pas de compilation complète** dans l’éditeur autonome.
- Aucun script importé n’est exécuté automatiquement.

## Autocomplétion contextuelle v0.2

- **WarScript** : suggestions des appels réellement documentés par Engine (`transform.Translate`, `Animator.Play`, `Input.GetKey`, `Time.deltaTime`, etc.), propriétés et huit callbacks de cycle de vie MonoBehaviour.
- **C# / JS / TS / Python / C/C++** : mots-clés et symboles déclarés dans les autres fichiers du projet. Ceci est une aide à la saisie, **pas un LSP ni un compilateur**.
- **Monaco** : suggestions contextuelles au clavier et après un point, sur la base du fichier actif.
- **Éditeur de secours hors ligne** : suggestions dès deux caractères ou `Ctrl+Espace`, navigation avec flèches, validation avec Entrée/Tab, fermeture avec Échap ; snippets avec positionnement du curseur.
- Les suggestions sont calculées **en local**, sans exécuter de scripts ni transmettre le projet à un service externe. Monaco lui-même reste optionnel ; il est rangé dans `vendor/monaco` et n'est plus récupéré d'un CDN.
- Les API qui n'appartiennent qu'au C# natif, telles que `GetComponent<T>()`, ne sont pas présentées comme étant exécutables dans WarScript `.wls`.

## Intégration facultative avec WarLike Engine
1. Depuis W Visual Code : **Connecter Engine** puis ouvrir Script Studio.
2. Dans l’onglet Engine, confirmer l'autorisation demandée pour l’origine WVC.
3. Revenir à W Visual Code et utiliser **Envoyer vers Engine** sur un fichier `.wls`, `.cs`, `.js` ou `.ts`, ou **Envoyer les scripts du projet** pour un transfert manuel séquentiel (63 fichiers maximum par lot, accusé de réception et arrêt en cas d'erreur).
4. Le script apparaît comme un document **dans Script Studio**. Il n’est pas automatiquement attaché à une scène, exécuté ou compilé.

Le protocole `postMessage` vérifie l’origine exacte, la fenêtre ouverte, la version de protocole, un identifiant de session et des limites strictes de taille/types. Engine doit déployer sa propre PR d’intégration avant que la connexion fonctionne sur le site public. Aucun accès direct aux autres onglets, projets, fichiers locaux ni à la base de données d’Engine n’est accordé.

**Limites v1 :** les dossiers des fichiers envoyés sont conservés dans W Visual Code mais Script Studio importe les noms de fichiers seulement ; en cas de conflit de nom, il crée une copie suffixée. Les scripts envoyés ne sont pas automatiquement liés à la scène 3D. La validation bout-en-bout doit être effectuée avec les deux sites déployés.\n\n**Limites v1 :** pas de LSP C# opérationnel, pas de debugging/points d’arrêt distants, pas de synchro multi-fichiers bidirectionnelle ni compilation C# dans le navigateur. Le pont natif C# reste géré séparément par Engine. L’utilisateur doit confirmer les scripts et leurs permissions avant exécution.

## Développement et déploiement
```bash
npm run check
npm test
npm run build
```
Cloudflare Pages : répertoire de sortie `dist` ; build `npm run build`. Application statique, sans secret, cookie serveur, compte ou installation sur l'ordinateur.

## Roadmap
Projets multi-dossiers et restauration robuste via IndexedDB, monorepo TS/C#, navigation symbolique et diagnostics WarScript provenant du compilateur réel, synchronisation bidirectionnelle sur demande avec révisions/conflits, LSP local/cloud selon consentement, gestionnaire de packages, Git intégré, diff et débogage distant dans Engine. Les fonctions nécessitant le runtime natif doivent préserver le modèle de confiance d’Engine.

## Sécurité et vérification — version 0.3.0

- Monaco Editor 0.52.2 est copié du paquet npm dans `vendor/monaco` (14 Mo, licence MIT, `THIRD_PARTY_NOTICES.md`) : l'éditeur complet, coloration et diagnostics compris, fonctionne sans connexion.
- Politique de sécurité dans `_headers` : seul le code de ce dépôt s'exécute, aucune requête ne part vers un autre site. `npm run build` copie `vendor/` et `_headers` dans `dist/`.
- `npm test` vérifie aussi cette politique (`tests/policy.test.mjs`).
- Les règles du dépôt sont dans `AGENTS.md`.

# Patrimoine — Atlas des monuments historiques

Application statique en HTML, CSS et JavaScript natif, sans framework, compte utilisateur, clé API, serveur applicatif ni dépendance npm. Leaflet 1.9.4 est livré localement avec sa licence BSD. Design system maison « Atlas » : bleu nuit, vert minéral, cuivre, titres éditoriaux, panneaux et composants communs ; adaptation aux écrans mobiles.

## Démarrer en local

Avec Node.js 22 ou supérieur :

```sh
npm run dev
```

Ouvrir http://127.0.0.1:3000. Aucun `npm install` nécessaire. Il faut un serveur HTTP, pas un double-clic sur `index.html`, car la recherche utilise un Web Worker et des fichiers de données.

L’archive contient l’index attributaire complet extrait le 1er décembre 2026 : **66 951 emprises** (66 847 surfaces, 41 lignes, 63 points), regroupées en **47 078 fiches** par référence POP ou identifiant métier. Ce ne sont pas 66 951 monuments distincts. Les attributs sont conservés sans correction éditoriale.

## Déployer sur GitHub Pages

1. Créer un dépôt, et y déposer **le contenu** de ce dossier à la racine, en conservant `.github/workflows/pages.yml`, `data/`, `photos/` et `vendor/`.
2. Dans **Settings → Pages → Build and deployment**, sélectionner **GitHub Actions**.
3. Pousser sur la branche `main` ou lancer le workflow « Préparer les photographies et publier l’atlas » dans l’onglet **Actions**.
4. Attendre la fin du workflow. L’URL GitHub Pages sera affichée dans le job de publication.

Les chemins sont relatifs : le site fonctionne aussi sous `https://compte.github.io/nom-du-depot/`. Aucune configuration de domaine ni compilation du front nécessaire. Si votre branche principale a un autre nom, adapter `branches: [main]` dans le workflow.

### Pourquoi une préparation des manifests ?

L’API POP répond aux requêtes serveur, mais son manifest n’accordait pas l’accès CORS à notre origine de test. Un site statique externe ne peut donc pas compter sur une lecture directe fiable de cette API. **Le workflow lit les manifests côté GitHub Actions et publie leurs métadonnées utiles avec le site** : URLs originales, aperçus, légendes, crédits, droits. Les images restent hébergées par le serveur IIIF ; elles ne sont jamais copiées.

**Le cache de l’archive est partiel** : l’exemple PA41000026 est inclus et testé (9 photographies), avec quelques notices de validation. Toute la recherche et la carte fonctionnent immédiatement ; les autres galeries deviennent disponibles après la préparation complète des manifests. Un accès direct à POP est tenté si un cache manque, avec un message explicite en cas d’échec.

La première préparation complète peut prendre **plusieurs heures**, selon la réponse de POP. Elle répartit les références entre 8 lots, avec au maximum 4 lots simultanés et 2 requêtes par lot (8 simultanées au total). Les exécutions suivantes réutilisent un cache de 30 jours. Les réponses 404/410 sont mémorisées comme absence de manifest ; les erreurs transitoires sont réessayées. Un lot qui conserve des erreurs fait échouer la publication pour ne pas annoncer un cache complet à tort. Les caches des lots réussis sont réutilisables à la relance. Le workflow complet n’a pas été exécuté sur votre compte GitHub.

Pour préparer toutes les photographies localement :

```sh
npm run photos
```

Pour un petit test (shell POSIX) : `LIMIT=5 npm run photos`. Sous PowerShell : `$env:LIMIT="5"; npm run photos; Remove-Item Env:LIMIT`.

## Fonctionnalités

- Recherche plein texte dans **tous les attributs non géométriques** des trois couches, valeurs numériques incluses ; accents et casse ignorés ; les mots saisis sont combinés par ET.
- Suggestions de valeurs présentes dans les résultats, navigables avec Haut/Bas/Entrée ; raccourci `/` pour la recherche.
- Filtres croisés : région, département, protection, catégorie, commune, type de géométrie ; recherche ciblée sur un champ qualifié.
- Les listes de filtres se recalculent à partir des autres critères. La commune est un filtre exact assisté par une liste (2 000 propositions maximum) ; la recherche générale permet aussi une commune partielle.
- Recherche limitée à la zone visible ; pagination de 50 fiches ; cadrage des résultats.
- Regroupements de centres à petite échelle ; choix d’un monument, contours réels en direct, accès à tous ses attributs et lien POP.
- Galerie IIIF v2/v3, toutes les images du manifest, légendes et crédits par image, agrandissement et URL originale `default.jpg`.
- Liens partageables sur une fiche et le texte de recherche (les filtres et la position de carte ne sont pas sérialisés).
- Territoires ultramarins, opacité WMS et fond neutre sans fournisseur supplémentaire.

## Sources et correspondance des couches

Service WMS demandé :
https://bpr-sig.culture.gouv.fr/server/services/Monuments_Historiques_ext/MapServer/WMSServer

API attributaire **du même service** :
https://bpr-sig.culture.gouv.fr/server/rest/services/Monuments_Historiques_ext/MapServer

| Couche | Nom WMS | Identifiant REST |
| --- | --- | --- |
| Surfaces | `0` | `5` |
| Lignes | `1` | `1` |
| Points | `2` | `4` |

Le service n’annonce ni pagination, ni tri, ni valeurs distinctes côté API. L’extraction récupère donc les identifiants puis les objets par lots, en vérifiant les volumes. Les trois index sont compressés (environ 7 Mo au total), décompressés et interrogés dans un Web Worker.

Les attributs `xcentre` et `ycentre` des surfaces sont en Web Mercator et sont convertis en longitude/latitude. Pour les lignes, le repère est une moyenne des sommets : il peut être extérieur à la géométrie. Ces repères servent à la découverte ; les contours de la fiche sont les géométries publiées par le service, rechargées en direct.

**Le WMS est un contexte non filtré**, activé à partir du zoom 9 et soumis aux règles d’échelle du serveur. Seuls les marqueurs suivent les filtres locaux. Le WMS peut être masqué. Aucun fond OSM, IGN ou autre flux géographique n’est ajouté. À l’échelle nationale, le WMS seul serait invisible : les regroupements issus de ses données attributaires assurent la navigation.

Les dates de l’index et des manifests peuvent différer de l’état du WMS live. La source contient aussi des valeurs historiques ou des variantes : elles restent consultables telles quelles. Cette application ne vaut pas document réglementaire et n’est pas un site officiel du ministère.

## Actualiser l’index

```sh
npm run refresh
npm test
npm run photos
```

`refresh` interroge uniquement l’API du service BPR, avec trois requêtes parallèles maximum. Il vérifie la présence de chaque objet et conserve le précédent index si un lot échoue avant finalisation. Committer ensuite les trois fichiers `data/layer-*.json.gz` pour actualiser GitHub Pages. L’actualisation n’est pas programmée automatiquement. Pour renouveler les caches IIIF avant 30 jours, utiliser `REFRESH=true npm run photos`.

## Organisation

- `index.html`, `style.css` : interface et design system.
- `app.js` : carte, interactions, fiches, galerie.
- `search-worker.js` : index, recherche, facettes, regroupements spatiaux.
- `core.js` : normalisation, identifiants, projection et lecture IIIF.
- `data/` : index complet, avec champs source qualifiés.
- `photos/` : métadonnées IIIF préparées, sans fichiers image.
- `scripts/` : serveur local, actualisation, préparation des manifests.
- `.github/workflows/pages.yml` : préparation et déploiement.
- `tests/` : contrôles de l’index et des transformations.

## Vérifications et limites

Tests automatisés : `npm test`. Recherche de PA41000026, regroupement des 2 emprises, contours live et galerie de 9 images contrôlés dans Chrome. Filtre combiné Centre-Val de Loire / 41 / « usine » : 2 fiches. Le déploiement réel sur votre compte, les dizaines de milliers de manifests et un audit d’accessibilité complet restent à vérifier à l’exécution du workflow. Interface responsive prévue, sans certification RGAA.

Navigateurs récents requis : modules ES, Web Workers, `DecompressionStream`, `AbortSignal.timeout` et `AbortSignal.any`. Aucun suivi utilisateur ni cookie applicatif. Les contenus distants sont échappés avant affichage. Les conditions de réutilisation des données et des photographies restent celles de leurs sources ; les crédits disponibles sont affichés.

# Plateforme DMISSA – plans de lotissement par localité

Lancer : double-cliquer `demarrer.bat` (ou `node server.js`), puis ouvrir http://localhost:3000.
Les collègues du même réseau y accèdent via http://<IP-de-ce-poste>:3000 (commentaires partagés, base `collab.db`).

Fenêtres : Vue d'ensemble (recherche, type, n° d'arrêté) · Direction (DU / DTC / non renseigné) · Chevauchement (zones, lots en conflit au zoom).
Aucune superficie n'est exposée.

## Localités
Chaque localité a son dossier `data/<id>/` avec les trois mêmes fichiers : `lots.geojson`, `zones.geojson`
(zones de chevauchement produites par le cartographe dans QGIS) et `plans.json`.
La liste des localités est dans `data/localites.json` ; `defaut` indique celle qui s'ouvre en premier (Bingerville).
Un menu en haut de la carte permet de changer de localité (il n'apparaît qu'à partir de deux localités).
Lien direct vers une localité : `https://amaude.github.io/DMISSA/?loc=<id>`.

Ajouter une localité (en attendant l'Espace cartographe) :
1. Exporter ses trois fichiers dans `data/<id>/` (`<id>` en minuscules, sans espace ni accent, ex. `cocody`).
2. Ajouter une entrée dans `data/localites.json` : `{ "id": "cocody", "nom": "Cocody", "dossier": "cocody" }`.
3. Lancer `node build-pages.js` puis publier.

Bingerville (`data/bingerville/`) est exportée depuis QGIS par `export_data.py` : `lots.geojson` (couche Bingerville_plans_liste_excel),
`zones.geojson` (chevauchement_bon), `plans.json` (un enregistrement par plan + emprise utilisée pour le zoom).
Les commentaires de Bingerville gardent leurs anciennes références (`commentaires_sans_prefixe`) ; ceux des autres localités sont préfixés par leur id.

## Configuration d'une localité (`data/<id>/config.json`, facultatif)
Sans ce fichier, la localité reprend les réglages de Bingerville. Voir `data/bingerville/config.json` comme modèle.

- `categories` : pour `type`, `direction` et `conformite`, le `titre`, une `note` facultative et trois `valeurs`
  (dans l'ordre : valeur 0, valeur 1, « non renseigné »). Chaque valeur a un `libelle`, une `couleur`
  et, pour les deux premières, la `source` : la valeur telle qu'elle figure dans `plans.json`.
- `couches` : couches thématiques affichées sur la carte. Le panneau « Couches » les range par groupe :
  le groupe « Lotissements » (lots, contours des lots, noms, zones de chevauchement) est toujours présent,
  puis un groupe repliable par valeur de `groupe` (ex. « Limites », « Voirie », « Foncier »).
  Chaque couche : `id`, `nom`, `fichier` (GeoJSON en WGS84 posé dans le dossier de la localité),
  `groupe` (« Autres couches » par défaut), `ordre` (rang dans le panneau, du plus petit au plus grand),
  `type` (`polygone`, `ligne` ou `point`), `couleur`, et en option `opacite`, `epaisseur`, `taille`,
  `visible` (affichée à l'ouverture, oui par défaut), `champ_etiquette`, `zoom_etiquette`,
  `champs_info` (champs montrés au clic).

Exemple de couche :
```json
{ "id": "voirie", "nom": "Voirie", "groupe": "Réseaux", "ordre": 2, "fichier": "voirie.geojson", "type": "ligne", "couleur": "#555555", "champs_info": ["nom", "largeur"] }
```

## Mise en ligne (GitHub Pages)
`node build-pages.js` génère le dossier `docs/` (site statique). Dans GitHub : Settings → Pages → Source « Deploy from a branch » → branche `main`, dossier `/docs`.
Adresse du site : https://amaude.github.io/DMISSA/
Sans serveur, les commentaires sont enregistrés localement dans le navigateur ; pour des commentaires partagés, lancer `node server.js`.

## Plateforme Grand-Bassam seule (`bassam/`)
Adresse : https://amaude.github.io/ANKO/bassam/ — même application, limitée à la localité `bassam`
(`window.ANKO_LOCALITE` dans `public/bassam/index.html`), avec une cinquième vue **Actes** (`window.ANKO_ACTES`).

Vue Actes : lots cités dans les ACD signés transmis à la Conservation foncière, colorés selon le rattachement
(un ACD ; plusieurs ACD même titulaire ; plusieurs ACD titulaires différents ; rattachement incertain), chiffres par lotissement.
Fichiers : `data/bassam/actes.json` (synthèse) et `data/bassam/actes_lots.geojson` (un objet par lot de la carte).
Ils sont produits sur le poste par `outils/export_actes_bassam.py <GRAND_BASSAM_COMPLET> data/bassam --noms --numeros`
depuis l'Excel de saisie des ACD et la carte de rattachement. `--noms` publie le nom du demandeur au clic, `--numeros` le n° d'arrêté ACD et le n° de titre foncier
(choix validé le 07/12/2026). Les contacts ne sont jamais publiés. Aucune superficie n'est calculée.

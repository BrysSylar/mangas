# mangas

Dashboard statique de suivi de lecture manga (chapitres lus / restants) pour
demonicscans.org.

➡️ **Page : <https://bryssylar.github.io/mangas/>**

## Comment ça marche

- L'état de lecture vit dans `~/.hermes/scripts/manga_state.json` (source de vérité,
  écrite par `manga_checker.py`).
- `manga_publish.py` génère `index.html` (100 % autonome : CSS inline, aucune
  ressource externe, aucun JavaScript) et le publie dans ce dépôt via l'API GitHub.
- `manga_mark_read.py` met à jour les chapitres lus (JSON) puis republie la page.
- La page est **générée automatiquement par Hermes** à chaque passage du cron
  « Manga tracker » — ce dépôt ne contient que le résultat publié
  (`index.html`, `apple-touch-icon.png`, ce README).

## Contenu de la page

Pour chaque manga : chapitre le plus récent, chapitre lu, badge « ✔️ à jour » ou
« N en retard », barre de progression et liens directs vers les chapitres non lus.

_Ne pas éditer `index.html` à la main : il est écrasé à la publication suivante._

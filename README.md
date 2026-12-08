# Plaquette All-Inclusive

Catalogue des outils et ressources d'All-Inclusive, publié sous forme d'application web installable (PWA).

**En ligne :** https://all-inclusives.github.io/All_Inclusive_Plaquette-Accessible/

## Pour les lecteurs

- L'application s'installe depuis le navigateur (« Installer », ou « Ajouter à l'écran d'accueil »).
- Elle fonctionne hors ligne : pages, images et pictogrammes sont mis en cache à la première visite.
- Le catalogue se met à jour tout seul à chaque ouverture, dès qu'une connexion est disponible.
- Accessibilité : texte réel lisible par les lecteurs d'écran, navigation clavier, sommaire, zoom, mode confort de lecture.

## Pour mettre à jour le catalogue

Le site ne se modifie pas à la main : il est généré par l'atelier local (`Plaquette-All-Inclusive.html`).

1. Ouvrir l'atelier, modifier les fiches.
2. Cliquer sur **Publier** : une archive `all-inclusive-site.zip` se télécharge.
3. Remplacer les fichiers de ce dépôt par ceux de l'archive (mêmes noms), puis valider le commit.
4. Le site bascule dans la minute ; les lecteurs déjà installés reçoivent la nouvelle version à leur prochaine ouverture.

## Structure

| Fichier | Rôle |
|---|---|
| `index.html` | L'application (autonome, polices et pictos embarqués) |
| `data/catalogue.json` | Les fiches, en texte |
| `media/` | Images et pictogrammes, nommés par empreinte de contenu |
| `manifest.webmanifest` | Identité de l'application (nom, icônes, couleurs) |
| `sw.js` | Service worker : hors ligne et mise à jour |
| `icons/` | Icônes d'installation |
| `.nojekyll` | Empêche GitHub de retraiter le site avec Jekyll |

Les fichiers sont générés : ne pas les modifier à la main, la prochaine publication les écraserait.

## Technique

- Pages servies telles quelles par GitHub Pages (branche `main`, racine).
- Service worker : réseau d'abord pour la page et le catalogue, cache d'abord pour `media/`.
- Aucun serveur, aucune base de données : le catalogue est un fichier JSON statique.

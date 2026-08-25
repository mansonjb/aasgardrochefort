# Aäsgard Rochefort · Arbitrage des sujets

Page statique d'arbitrage des **40 sujets social media** retenus pour la saison
de chauffe 2026 (septembre → décembre). Chaque sujet se valide, se met en
attente ou s'écarte, avec une note libre.

Formats : **Post**, **Carrousel**, **Reel**. Pas de sujets blog : le blog est
géré au national.

## Mise en ligne sur GitHub Pages

```bash
git clone https://github.com/mansonjb/aasgardrochefort.git
cd aasgardrochefort
# copier index.html (et ce README) à la racine du dépôt
git add index.html README.md
git commit -m "Page d'arbitrage des sujets, saison de chauffe 2026"
git push
```

Puis dans le dépôt sur GitHub : **Settings → Pages → Build and deployment**,
source **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis
**Save**. La page est en ligne une à deux minutes plus tard :

```
https://mansonjb.github.io/aasgardrochefort/
```

## Direction artistique

Conforme au brand book Aäsgard. Les valeurs exactes sont déclarées en haut du
bloc `<style>`, dans `:root` :

| Rôle | Nom charte | Hex |
|---|---|---|
| Primaire (CTA, aplats, filets) | Pencil Me In | `#FE9C02` |
| Texte | Armour Wash | `#040202` |
| Surface | White | `#FDFDFD` |
| Noir | Black | `#111111` |
| Gris foncé | Dark Grey | `#525252` |
| Gris | Grey | `#767676` |
| Blanc cassé | Off White | `#EDEBEE` |

**Une règle à ne pas casser :** l'orange de marque plafonne à **2,07:1** de
contraste sur blanc. Il ne peut donc jamais porter du texte sur fond clair, et
on n'écrit jamais en blanc dessus. Sur un aplat orange, on écrit **en noir**
(9,8:1), c'est exactement ce que fait le logo. En thème sombre l'orange
redevient lisible comme texte (9,4:1). Tout le reste en découle : le bouton
« Copier mes réponses » et l'état « Oui » sont orange à texte noir, les filets
et la jauge sont des aplats orange sans texte.

Les quatre états (Oui / Peut-être / Non / À arbitrer) restent dans la palette de
marque et se distinguent par la **clarté** : orange, gris, noir, gris clair.
C'est volontaire : ça reste lisible en vision des couleurs déficiente, et chaque
état porte de toute façon un pictogramme et un mot.

### Typographie

**Jost** pour les titres et l'interface, **Gotham** pour le texte courant, comme
la charte. Échelle respectée : Display 48 / H1 40 / H2 32 / H3 24 / Body 16 /
Caption 12. Un seul pas a été ajouté, **18 px pour les titres de carte** : à
24 px la grille de 60 cartes devenait deux fois plus longue à parcourir.

**Gotham est sous licence Hoefler&Co** et ne peut pas être servie depuis un CDN
gratuit. La pile est donc `"Gotham", "Montserrat", …` : Gotham si elle est
installée sur la machine du lecteur, Montserrat sinon. Pour servir la vraie
Gotham, avec votre kit webfont sous licence :

1. créer un dossier `fonts/` à la racine du dépôt ;
2. y déposer `Gotham-Book.woff2`, `Gotham-Medium.woff2`, `Gotham-Bold.woff2` ;
3. décommenter le bloc `@font-face` en haut du `<style>` dans `index.html`.

Rien d'autre à changer. Jost, elle, vient de Google Fonts et se charge seule.

Le logo est le **SVG officiel de la marque**, inliné dans `index.html` (classe
`.logo`) et versionné à part dans `logo-aasgard.svg`. Il est inliné, et non
chargé en `<img>`, pour une seule raison : la baseline « LA VIE AU COIN DU FEU »
est passée en `currentColor`, ce qui la rend lisible en thème sombre. Le bloc
noir et le tréma orange gardent les valeurs de la charte (`#111111`, `#FE9C02`).
Pour mettre le logo à jour, remplacer le `<svg class="logo">…</svg>` en haut du
`<body>` et refaire les deux ajustements ci-dessus.

## Comment ça marche

- **Un seul fichier.** `index.html` contient tout : structure, styles, données
  et logique. Aucune dépendance, aucun build, aucun serveur.
- **Les réponses restent dans le navigateur** de la personne qui arbitre
  (`localStorage`). Rien n'est envoyé nulle part : GitHub Pages ne sert que des
  fichiers statiques, il n'y a pas de base de données.
- **Trois façons de récupérer les réponses :**
  - `Copier mes réponses` : un résumé texte lisible, avec les notes, à coller
    dans un mail ou un message. C'est la voie principale.
  - `Télécharger .csv` : le tableau complet, ouvrable dans Excel.
  - `Créer un lien` : une URL qui contient les décisions (sans les notes) ; en
    l'ouvrant, les choix sont rechargés.
- **Chacun son navigateur.** Deux personnes qui arbitrent sur deux machines ne
  voient pas les réponses l'une de l'autre. Pour fusionner, comparer les deux
  exports.

## Modifier la liste des sujets

Les 40 sujets sont dans le tableau `SUJETS`, en haut du bloc `<script>` à la fin
du fichier :

```js
{ id:"a1b2c3", t:"Titre du sujet", a:"L'angle en une phrase",
  p:"P3", f:"Carrousel", r:false, w:"Nov. S45" }
```

| Champ | Sens |
|---|---|
| `id` | identifiant court et **stable**. Le changer efface l'arbitrage déjà fait sur ce sujet |
| `t` | titre affiché |
| `a` | angle : ce que dit le contenu, ou comment il est construit |
| `p` | pilier éditorial, de `P1` à `P8` |
| `f` | format : `Post`, `Carrousel` ou `Reel` |
| `r` | `true` affiche un badge « Suggestion » ; tous les sujets actuels sont à `false` |
| `w` | fenêtre de publication envisagée |

Pour ajouter un sujet, copier une ligne et lui donner un `id` qui n'existe pas
encore.

## Les huit piliers

| Code | Pilier | Ce qu'il doit faire |
|---|---|---|
| P1 | Aides & réglementation | Statut mouvant : vérifier avant chaque publication |
| P2 | Argent & énergies | Transformer une inquiétude de facture en décision |
| P3 | Qualité de l'air | Répondre franchement à l'objection que la concurrence évite |
| P4 | Bien choisir | Guider l'arbitrage, éviter le surdimensionnement |
| P5 | Vivre avec son poêle | Fidéliser et vendre les contrats d'entretien |
| P6 | Produits & nouveautés | Faire venir en magasin |
| P7 | Terrain & preuve | L'actif local que les comparateurs ne peuvent pas fabriquer |
| P8 | Confiance | Désamorcer la peur de se faire avoir |

## À faire ensuite

Le calendrier de production (semaines, opérations commerciales, partenariats,
shootings photo) n'est volontairement pas dans cette page : il se construit une
fois les sujets arbitrés.

# Street Food DZ — site vitrine (indépendant d'Ostorya)

Site **statique** d'une seule page : le client consulte le menu et les prix, puis
appelle le restaurant ou lui écrit sur WhatsApp pour commander. Pas de panier, pas de
paiement en ligne, pas de base de données, pas de backend, pas de compte client.

Design, typographie, couleurs, animations et anneau 3D : identiques à la version
d'origine. Ont été ajoutés : la zone de contact, les liens d'appel/WhatsApp, les
balises SEO, quatre photos de plats et le choix **français / arabe** (voir
« Ce qui a changé » plus bas).

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Le site complet (HTML + CSS + JS). Le seul fichier à modifier. |
| `img/` | Les 4 photos des plats (JPEG 1024×1024). Facultatives : le site fonctionne sans. |
| `README.md` | Ce guide. |

Le favicon et les polices sont chargés par lien ; aucune autre dépendance.

## Lancer le site

**Le plus simple :** double-cliquer sur `index.html`.

**Avec un serveur local (optionnel) :**

```powershell
py -m http.server 8080     # Python
npx serve .                # Node.js
```

Puis ouvrir `http://localhost:8080`.

## Mettre le site en ligne

N'importe quel hébergement statique suffit (Netlify Drop, Cloudflare Pages,
GitHub Pages, OVH, un simple dossier FTP…). Il suffit d'envoyer `index.html` et le
dossier `img/` (en conservant l'arborescence).
Une seule contrainte : le site doit être servi en **HTTPS** pour que les liens
`tel:` et `wa.me` s'ouvrent proprement sur mobile.

---

# Personnalisation

Tout est dans `index.html`. Chaque zone modifiable est signalée par un commentaire
`✏️` suivi du mot-clé de la section. Utiliser Ctrl+F dans l'éditeur.

## 1. Nom du restaurant

Le nom apparaît à **6 endroits**. Remplacer « Street Food DZ » partout :

| Emplacement | Repère |
|---|---|
| Titre de l'onglet | `<title>` |
| Partage réseaux sociaux | `og:title`, `og:site_name`, `twitter:title` |
| En-tête | `<header>` → `<div>Street Food DZ</div>` |
| Grand titre animé | `<h1 aria-label="...">` + les deux lignes `<i>` |
| Footer | `<div class="big">` et `© 2026 ...` |
| Description / SEO | `<meta name="description">`, `og:description` |

Le `<h1>` est volontairement découpé en **deux lignes animées**. Pour un autre nom,
répartir les mots, par exemple :

```html
<h1 aria-label="Chez Karim"><span><i>Chez</i></span><span><i>Karim</i></span></h1>
```

L'anneau 3D utilise les mots du script, en bas du fichier :

```js
var words=['Street','Food','DZ','Street','Food','DZ'],n=words.length,panels=[];
```

Remplacer par six mots courts (le rythme de rotation s'adapte automatiquement) :

```js
var words=['Chez','Karim','Chez','Karim','Chez','Karim'],n=words.length,panels=[];
```

## 2. Téléphone et WhatsApp

Version démo : **aucun numéro n'est enregistré dans la page**. Les boutons
« Appeler » et « WhatsApp » restent visibles mais désactivés, avec la mention
« Bientôt disponible » (traduite automatiquement en arabe).

**Pour activer les deux boutons**, un seul endroit à modifier — le bloc
`✏️ CONFIGURATION`, juste après la section « Commander » :

```js
var SFDZ_PHONE="";
```

Écrire le numéro réel entre les guillemets, **indicatif + numéro**, sans `+`,
sans espaces ni tirets :

```js
var SFDZ_PHONE="213555123456";
```

C'est tout : le site génère `tel:+213555123456` et
`https://wa.me/213555123456?text=…` (message pré-rempli), et la mention
« Bientôt disponible » disparaît. Une valeur vide ou invalide laisse les boutons
désactivés (version démo).

| Besoin | Valeur |
|---|---|
| Numéro réel | `213555123456` (chiffres seulement, 8 à 15) |
| Revenir en démo | `""` |

Le message pré-rempli de WhatsApp est encodé dans l'URL : `%2C` = virgule,
`%20` = espace. Il peut être remplacé par n'importe quel texte encodé.

## 3. Adresse

Section `✏️ ADRESSE` :

```html
<div><h3>Adresse</h3><p>Alger, Algérie</p></div>
```

Ajouter la rue / le quartier sous la ville. **Lien Google Maps (optionnel) :**
une fois l'adresse réelle connue, remplacer la ligne par :

```html
<div><h3>Adresse</h3>
<a href="https://maps.google.com/?q=ADRESSE+ENCODEE" target="_blank" rel="noopener"><p>12 rue Didouche Mourad</p><p>Alger, Algérie</p></a></div>
```

## 4. Horaires

Section `✏️ HORAIRES` — une ligne `.t` par plage :

```html
<div class="t"><span>Dim – Jeu</span><span>11h – 00h</span></div>
```

Copier/coller la ligne et changer les deux `<span>`. Supprimer une ligne pour un jour
de fermeture, ou écrire `Fermé` à droite.

## 5. Menu et prix

Le menu contient **4 plats**, tous photographiés : Burger grillé (500 DA), Pizza au
fromage (600 DA), Tacos épicé (600 DA), Poulet frit et frites (700 DA).

Section `✏️ MENU` — une ligne `.row` = un plat :

```html
<div class="row"><h3>Nom du plat</h3><p class="d">Description courte.</p><div class="p">500 <small>DA</small></div></div>
```

- Prix : nombre entier en dinars, `<small>DA</small>` reste inchangé.
- Ajouter un plat : copier une ligne complète et la coller dans le bloc `.menu`.
- Supprimer un plat : supprimer la ligne entière.
- L'ordre d'affichage est l'ordre des lignes.
- Ne pas modifier les classes (`row`, `d`, `p`) : c'est la mise en page.

Le texte d'introduction du menu (au-dessus de la liste) est dans
`<div class="sec-head">` : « Tout est fait à la commande… ».

## 6. Photos des plats

Quatre plats ont une photo : **Burger grillé**, **Pizza au fromage**, **Tacos épicé**
et **Poulet frit et frites**. Les fichiers sont dans `img/` :

| Plat | Fichier |
|---|---|
| Burger grillé | `img/burger-grille.jpg` |
| Pizza au fromage | `img/pizza-fromage.jpg` |
| Tacos épicé | `img/tacos-epice.jpg` |
| Poulet frit et frites | `img/poulet-frit.jpg` |

Dans une ligne du menu, la photo se place **au-dessus du nom**, dans un bloc `.dish` :

```html
<div class="row"><div class="dish"><img class="ph" src="img/mon-plat.jpg" alt="" width="1024" height="1024" loading="lazy" decoding="async"><h3>Nom du plat</h3></div><p class="d">Description.</p><div class="p">500 <small>DA</small></div></div>
```

Règles :

- **Sans photo**, laisser simplement `<h3>Nom du plat</h3>` : la mise en page reste
  identique (utile si vous ajoutez un plat sans photo).
- Le fichier va dans `img/`, en **JPEG carré** (1024×1024 conseillé). La vignette est
  affichée en carré, largeur `240 px` maximum, et s'adapte à l'écran ; l'image n'est
  ni recadrée ni recompressée par le site.
- `width` / `height` indiquent les dimensions réelles : ils réservent la place et
  évitent que la page « saute » pendant le chargement.
- `alt=""` est volontaire : le nom du plat est juste en dessous, l'annoncer deux fois
  serait redondant pour les lecteurs d'écran.
- `loading="lazy"` : les photos ne se téléchargent qu'à l'approche du menu.
- Remplacer une photo : écraser le fichier dans `img/` en gardant le même nom.

## 7. Langue : français / arabe

Le site est **en français par défaut**, avec un bouton **FR / ع** dans l'en-tête.
Le passage à l'arabe est instantané (pas de rechargement), bascule la page en
**RTL** (droite à gauche), et le choix est mémorisé dans le navigateur
(`localStorage`, clé `sfdz-lang`).

Chaque texte visible possède son équivalent arabe dans un attribut `data-ar`, juste
à côté :

```html
<h3 data-ar="برغر مشوي">Burger grillé</h3>
```

Pour modifier une traduction : changer la valeur de `data-ar`. Pour un nouveau texte :
ajouter `data-ar="…"` sur l'élément (le texte français reste le contenu de la balise).

Cas particuliers :

- **Titres et métadonnées** (`<title>`, `description`, `og:*`, `twitter:*`) : les deux
  versions sont dans le script, objet `meta` (début du `<script>` de langue).
- **Libellés de navigation / langue / anneau 3D** (`aria-label`) : même objet `meta`.
- **Horaires** : les heures portent `dir="ltr"` pour rester dans le bon ordre en arabe
  (`11:00 – 00:00` et non `00:00 – 11:00`).
- **Nom du restaurant** : « Street Food DZ » reste en latin dans les deux langues
  (logo), y compris dans le grand titre et le footer.
- **Police arabe** : Cairo est chargée avec les autres polices et prend le relais
  automatiquement en arabe.

## 8. Couleurs, polices, animations

Les couleurs sont centralisées tout en haut du CSS :

```css
:root{--bg:#000;--ink:#ECE6D6;--dim:#8d887b;--acc:#F2B705;--line:#ECE6D6;...}
```

`--acc` est le jaune (boutons, titre, survol du menu), `--bg` le fond, `--ink` le texte.
Changer ces variables recolore tout le site sans toucher au reste.

L'animation d'entrée du titre (`.9s`) et la rotation de l'anneau 3D sont dans le
`<script>` final ; elles respectent déjà `prefers-reduced-motion`.

---

# Réutiliser ce site pour un autre restaurant

Le fichier est un modèle complet. Pour un nouveau projet :

1. Copier le dossier `street-food-dz-vitrine/` et le renommer.
2. Changer le nom (6 endroits, section 1) et les mots de l'anneau 3D.
3. Remplacer le menu (section 5) — garder les mêmes classes.
4. Remplacer ou supprimer les photos (section 6) et leurs `src`.
5. Mettre le téléphone réel dans `SFDZ_PHONE` (section 2) — les deux boutons s'activent.
6. Mettre l'adresse et les horaires (sections 3 et 4).
7. Mettre à jour `<title>`, `<meta name="description">`, `og:*` et le `©`.
8. Vérifier les traductions arabes (`data-ar`) et l'objet `meta` du script.
9. Facultatif : changer `--acc` pour une autre couleur d'accent.

Aucune installation, aucun build, aucune dépendance à mettre à jour.

---

# Ce qui a changé par rapport à l'export Ostorya

**Supprimé**
- Le shim `window.Ostorya` / `Ostorya.whatsapp()` (seule dépendance JavaScript à la plateforme).
- Le dossier `ostorya-theme/` (métadonnées de thème inutilisables hors plateforme).
- Les copies de travail `src/custom_code_*.html` / `.js` (mêmes lignes que `index.html`).
- `.env.example` (aucune variable, aucun backend).
- La règle CSS `#wa{display:none}` qui cachait le bouton WhatsApp.

**Ajouté**
- Bouton **Appeler** — jaune, primaire.
- Bouton **WhatsApp** — contour crème, secondaire, avec message pré-rempli.
- Mention « Bientôt disponible » en version démo (boutons désactivés, aucun numéro).
- `meta description`, Open Graph, Twitter Card, `theme-color`, favicon SVG intégré.
- Commentaires `✏️` de personnalisation.
- Quatre photos de plats dans `img/` (vignette carrée au-dessus du nom, chargement différé).
- Interrupteur **FR / ع** : arabe RTL instantané, traductions `data-ar`, choix mémorisé,
  police Cairo, métadonnées et libellés ARIA traduits.

**Inchangé**
- Toutes les couleurs, les polices, les tailles `clamp()`, les filets 2/4 px, les grilles,
  le point de rupture 760 px, les animations du titre, l'anneau 3D (géométrie, inertie,
  glisser, redimensionnement, `prefers-reduced-motion`), les 4 plats restants et leurs
  prix, le manifeste, le footer.

**Retiré du menu**
- Garantita (200), Tacos (550), Chawarma (450), Mhajeb (120), Bourek (150), Hmiss (250) :
  seuls les 4 plats photographiés sont conservés.

---

# Checklist avant mise en ligne

- [ ] Nom réel partout (titre, header, h1, footer, og).
- [ ] Numéro réel saisi dans `SFDZ_PHONE` (sinon les boutons restent désactivés).
- [ ] Rue et quartier ajoutés sous « Alger, Algérie » (ou lien Google Maps).
- [ ] Horaires à jour.
- [ ] Menu et prix à jour.
- [ ] Photos des plats : chemins `img/…` valides, ou lignes `.dish` retirées.
- [ ] Bouton FR / ع testé sur mobile et ordinateur (texte arabe, sens RTL, horaires).
- [ ] Test appel + WhatsApp sur un vrai téléphone.
- [ ] `og:url` et `og:image` ajoutés si le site a un domaine et une photo.
- [ ] Site en HTTPS.

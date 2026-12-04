# Saveurs de Corée — site web du restaurant

Site vitrine statique (HTML / CSS / JavaScript, **aucune dépendance externe**) prêt à être publié
sur **GitHub Pages**. Deux mises en page sont générées automatiquement selon l'appareil qui se
connecte : une pour ordinateur, une pour smartphone / tablette.

---

## 1. Ce que contient le site

| Fichier | Contenu |
| --- | --- |
| `index.html` | Page d'accueil : visuel `accueil.png`, bouton **Découvrir nos menus**, points forts, plats incontournables, sur place / à emporter, avis, horaires et adresse |
| `carte.html` | La carte complète (entrées, soupes, ramen, plats végétariens, plats traditionnels, boissons, desserts) avec navigation par catégorie |
| `restaurant.html` | Présentation du restaurant, valeurs, galerie photos |
| `contact.html` | Adresse, horaires, téléphone, itinéraire, accès et stationnement |
| `mentions-legales.html` | Mentions légales (à compléter : SIRET / TVA) |
| `assets/css/style.css` | Toute la charte graphique + les deux mises en page |
| `assets/data/prix.json` | **Toutes les données de prix** (28 plats) : prix sur place, prix livré Deliveroo, option végane. Source unique, lue par le site au chargement |
| `.pages.yml` | Configuration du formulaire d'édition **Pages CMS** (écran « Prix de la carte »). Ne s'affiche pas sur le site |
| `assets/js/site.js` | Détection de l'appareil, menu mobile, horaires « ouvert / fermé » en direct, navigation de la carte, **injection des prix** depuis `prix.json` |
| `assets/img/` | Visuel d'accueil optimisé, image de partage (Open Graph), favicon et 19 photos de plats |
| `.nojekyll` | Nécessaire pour que GitHub Pages serve tous les fichiers tel quel |
| `robots.txt`, `sitemap.xml` | Référencement (à mettre à jour avec votre nom de domaine) |

### Deux mises en page automatiques

> Astuce : pour voir la version « smartphone » depuis un ordinateur, réduisez la fenêtre sous
> 900 px de large — la bascule est automatique.

`assets/js/site.js` détecte l'appareil (largeur d'écran + pointeur tactile) et pose
`data-layout="mobile"` ou `data-layout="desktop"` sur la balise `<html>`.
Le CSS en tire deux interfaces réellement différentes :

| Ordinateur | Smartphone / tablette |
| --- | --- |
| En-tête collant + navigation horizontale + bouton « Commander » | En-tête compact + menu plein écran (tiroir) |
| Accueil sur toute la largeur avec marges latérales : accroche à gauche, affiche d'accueil **entière** à droite (aucun recadrage) | Visuel en 3/2 + carte d'accroche qui chevauche l'image, boutons pleine largeur |
| Grilles de 4 plats, sections en 2 colonnes | Cartes en carrousel horizontal, tout en une colonne |
| — | Barre d'actions fixe en bas : La carte · Appeler · Commander |

Les media queries servent de repli : le site reste impeccable même si JavaScript est désactivé.

La largeur du contenu est réglée par `--max` (`1280 px`) : au-delà, les marges s'élargissent
symétriquement et le contenu reste centré, sans colonne tassée d'un côté.

---

## 2. Mise en ligne sur GitHub Pages

1. Créez un dépôt (public ou privé, peu importe) sur GitHub, par exemple `saveurs-de-coree`.
2. Envoyez **le contenu de ce dossier** à la racine du dépôt (pas le dossier lui-même) :

   ```bash
   cd site
   git init
   git add .
   git commit -m "Site Saveurs de Corée"
   git branch -M main
   git remote add origin https://github.com/UTILISATEUR/saveurs-de-coree.git
   git push -u origin main
   ```

3. Sur GitHub : **Settings → Pages → Build and deployment**
   - Source : *Deploy from a branch*
   - Branch : `main`, dossier `/ (root)` → **Save**
4. Après 1 à 2 minutes, le site est en ligne à l'adresse
   `https://UTILISATEUR.github.io/saveurs-de-coree/`.

Tous les liens du site sont **relatifs** : il fonctionne aussi bien à la racine d'un domaine que
dans un sous-dossier `/nom-du-depot/`. Aucune configuration de chemin n'est nécessaire.

### Nom de domaine personnalisé (facultatif)

Ajoutez un fichier `CNAME` contenant votre domaine (`saveurs-de-coree.fr`), puis créez chez votre
hébergeur DNS un enregistrement `CNAME` vers `UTILISATEUR.github.io`.
Pensez ensuite à remplacer les URL `https://saveurs-de-coree.fr/...` dans les balises
`canonical`, `og:url`, `robots.txt` et `sitemap.xml`.

---

## 3. Modifier le site

### Coordonnées, téléphone, lien de commande, horaires

Un seul endroit centralise les réglages : le début de `assets/js/site.js`

```js
var SITE = {
  name: "Saveurs de Corée",
  phone: "+33783334997",
  phoneDisplay: "07 83 33 49 97",
  orderUrl: "https://deliveroo.fr/fr/menu/strasbourg/schiltigheim/saveurs-de-coree/",  // lien du bouton "Commander"
  orderingOpen: true,                                     // true = commande active · false = suspendue
  orderingClosedMessage: "La commande en ligne est momentanément suspendue…",
  instagram: "https://www.instagram.com/saveursdecoree/",
  hours: { /* 0 = dimanche … 6 = samedi, minutes depuis minuit */ }
};
```

Le badge « Ouvert · jusqu'à 21h » de l'accueil et de la page contact se calcule tout seul à partir
de ces horaires (heure de Paris), et la ligne du jour est surlignée.

> ⚠️ Le téléphone, l'adresse et les horaires figurent aussi en clair dans le pied de page de chaque
> page (utile pour le référencement local). Si vous déménagez ou changez de numéro, faites un
> rechercher/remplacer sur les 5 fichiers `.html` :
> `07 83 33 49 97`, `+33783334997`, `122 route de Bischwiller`, `67300 Schiltigheim`.

### Suspendre la commande en ligne (temporairement)

Une seule valeur suffit, dans `assets/js/site.js` :

```js
orderingOpen: false,   // à remettre à true pour réactiver
```

Tous les boutons et liens « Commander » des 5 pages (en-tête, menu mobile, accueil, carte, contact,
restaurant, mentions légales, barre fixe du bas) sont alors **grisés et non cliquables**, et un bandeau
expliquant la suspension s'affiche sous l'en-tête de chaque page, avec le téléphone cliquable. Le reste
du site continue de fonctionner normalement.

- Le texte du bandeau se règle dans `orderingClosedMessage` (juste en dessous de l'interrupteur).
- Rien à modifier dans les pages HTML : les boutons gardent leur place et leur mise en page.
- Suspendre le site ne ferme pas la page Deliveroo elle-même : si besoin, mettez aussi le restaurant en
  pause dans votre espace partenaire Deliveroo.

### Prix — le fichier unique `assets/data/prix.json`

Les prix ne sont **plus écrits dans les pages HTML** : ils sont regroupés dans un seul fichier,
`assets/data/prix.json`, que le site lit au chargement (`assets/js/site.js`, bloc « 3 bis. Prix »).
Modifier ce fichier met à jour le prix partout : carte, accueil, version ordinateur et version mobile.

```json
{
  "maj": "2026-11-27",
  "plats": [
    { "id": "bibimbap-vege", "nom": "Bi-bim-bap végé", "salle": 12.5, "livre": 16.0, "vegan": 12.0 },
    { "id": "soupe-poulet",  "nom": "Soupe aux raviolis coréens au poulet", "salle": 10.0 }
  ]
}
```

| Champ | Rôle |
| --- | --- |
| `id` | Identifiant interne, **ne jamais le changer** : c'est lui qui relie la ligne au plat de la carte (`data-prix="…"`) |
| `nom` | Nom affiché dans le formulaire d'édition (contrôle visuel) |
| `salle` | Prix sur place / à emporter. `0` = prix pas encore connu |
| `livre` | Prix sur Deliveroo (facultatif : absent pour les soupes, ramen, desserts servis sur place) |
| `vegan` | Prix de l'option végane (facultatif) |

Côté HTML, chaque prix porte son identifiant et jusqu'à trois emplacements :

```html
<p class="dish__price" data-prix="bibimbap-vege">
  <span class="prix-salle">12,50 €</span>
  <small>4 pièces · livré <span class="prix-livre">16,00 €</span></small>
</p>
```

Les valeurs écrites dans le HTML ne servent que de **secours si JavaScript est désactivé** : elles ne
sont pas à maintenir, mais autant les aligner lors d'une hausse générale.

**Cinq plats sont affichés à 0,00 €** (prix sur place pas encore connu, tarif Deliveroo conservé) :
Menu déjeuner, Raviolis coréens végétariens, Bi-bim-bap végan, Nouilles au tofu, Assortiment de 3 mochis.
Il suffit de remplacer la valeur `salle` par le vrai prix pour que le site se mette à jour.

#### Édition des prix par Pages CMS (recommandé pour une personne non technicienne)

1. **Une seule fois** : sur [app.pagescms.org](https://app.pagescms.org), se connecter avec le compte
   GitHub propriétaire du dépôt, installer l'application GitHub sur ce dépôt, puis ouvrir le dépôt.
2. L'écran **« Prix de la carte »** apparaît : une ligne par plat, deux ou trois champs numériques.
3. Corriger le chiffre, cliquer sur **Save**. GitHub Pages republie le site en une à deux minutes.
4. Pour donner l'accès à quelqu'un qui n'a pas de compte GitHub : **Settings → Collaborators**, saisir
   son **adresse e-mail**. Elle ne voit que cet écran et ne peut pas modifier la configuration.

Le formulaire est décrit par `.pages.yml` (nom des champs, valeurs minimales). Pages CMS fonctionne
avec les fichiers du dépôt : la personne qui édite n'a jamais besoin d'ouvrir un fichier.

#### Prix restés hors du fichier

- Mentions de description dans `carte.html` : « Également en 150 g pour 5,50 € » (kimchi) et
  « Supplément viande : +0,50 € » (carte + une fiche de l'accueil).
- Annotations de quantité : `4 pièces`, `100 g`, `(6 pièces)`.
- `priceRange` du JSON-LD dans `index.html` (`10–20 €`).

#### Deux prix, deux canaux

Le prix `salle` est celui de la restauration sur place et de la vente à emporter ; le prix `livre` est
le tarif du même plat sur Deliveroo (commission incluse, hors frais de livraison), repris de votre
espace partenaire (novembre 2026). Ils peuvent évoluer avec les zones de livraison.

Les plats absents de la carte Deliveroo (soupes, ramen, Du-bu deop-bap, Dak-gal-bi, salade de fruits,
dessert du jour) n'ont volontairement pas de prix `livre` — la légende en haut de `carte.html`
l'explique aux clients. Le Dak-gang-jeong est vendu sous le nom « Poulet sauce piquante » sur
Deliveroo (14,50 €) : même plat, autre nom.

#### Plats et photos

Étiquettes disponibles : `tag--veg`, `tag--vegan`, `tag--hot` (épicé), `tag--halal`.

Pour ajouter une photo à un plat, placez `assets/img/plats/nom.jpg` puis ajoutez la classe
`dish--photo` à l'article et l'image en premier enfant :

```html
<article class="dish dish--photo">
  <img class="dish__photo" src="assets/img/plats/nom.jpg" width="490" height="314" loading="lazy" alt="Description">
  <h3 class="dish__name">Nom <span class="kr">한글</span></h3>
  <p class="dish__price" data-prix="identifiant">…</p>
  <p class="dish__desc">Description.</p>
</article>
```

### Couleurs et typographie

Tout est piloté par les variables CSS en haut de `assets/css/style.css` :

```css
:root{
  --ink: #17120f;      /* texte / fonds sombres */
  --paper: #fdf9f3;    /* fond crème */
  --red: #c93f34;      /* rouge coréen (boutons, accents) */
  --blue: #1f4f9e;     /* bleu taegeuk */
  --gold: #c39a4f;     /* doré (bandeau sombre) */
  --serif: ...; --sans: ...; --kr: ...;  /* polices système, aucun chargement externe */
}
```

Les polices sont celles du système (aucune requête vers Google Fonts) : le site est très rapide et
fonctionne hors ligne. Pour changer de caractère, modifiez `--serif` / `--sans`.

---

## 4. Choix éditoriaux faits pour cette version

- **Prix** : la version la plus récente de la carte a été retenue (celle de la page de commande en
  ligne) — Bi-bim-bap végé 12,50 €, Bi-bim-bap de temple 13,50 €, Kimbap végé 11,50 €,
  Du-bu deop-bap 11,50 €. Les captures montraient une version antérieure à 11,50 €.
- **Produits Deliveroo ajoutés** (version du 27/11/2026) : les items vendus sur la page Deliveroo mais
  absents de la carte ont été intégrés — Menu déjeuner (nouvelle section « Formules »), Raviolis
  coréens végétariens, Bi-bim-bap végan, Nouilles au tofu, Assortiment de 3 mochis. Leur prix sur
  place n'étant pas connu, il est laissé à **0,00 €** ; le tarif Deliveroo relevé sur vos captures est
  conservé en mention « livré ». Aucun prix n'a été inventé.
- **Photos** : les 19 photos de plats sont extraites de **vos propres photos de menu** (les doublons
  de pages ont été supprimés). Elles pèsent 30 à 45 Ko chacune, en JPEG progressif.
- **Visuels** : `accueil.png` a été reconverti en JPEG optimisé (285 Ko au lieu de 2,2 Mo).
  Sur ordinateur, l'affiche est affichée **en entier** (aucun recadrage, ni en haut ni sur les
  côtés) dans la partie droite de la page, avec de larges marges latérales ; le texte d'accroche,
  le bouton « Découvrir nos menus » et les informations pratiques sont à gauche, sur fond crème.
  La largeur de l'affiche se règle dans `assets/css/style.css`, section `5. Accueil — hero`
  (`grid-template-columns` : 62 % au-delà de 1500 px, 56 % entre 1500 et 1200 px, 54 % en dessous).
  Sur mobile, l'affiche est recadrée en 3/2 pour rester compacte (le titre reste lisible) et la
  carte d'accroche chevauche son bas.
- **Commande** : le bouton « Commander » pointe vers votre page de commande actuelle
  (`https://deliveroo.fr/fr/menu/strasbourg/schiltigheim/saveurs-de-coree/`).
- **Avis** : trois courts extraits d'avis Google existants (Wanderlust, Joris T., Veil S.) et la
  note 4,8/5 sur 197 avis. À remplacer par des avis plus récents quand vous le souhaitez.
- **Textes** : rédigés à partir de votre carte et de vos descriptions ; relisez-les, notamment
  « une vingtaine de couverts » et « service continu le midi » sur la page contact.

### À vérifier avant publication

- [ ] Numéro SIRET / TVA dans `mentions-legales.html`
- [ ] Lien de commande (`orderUrl`) si vous changez de plateforme
- [ ] Prix sur place des 5 fiches à 0,00 € (Menu déjeuner, Raviolis végé, Bi-bim-bap végan, Nouilles au tofu, Mochis)
- [ ] Horaires exacts (11h–14h / 18h–21h, fermé le dimanche)
- [ ] Mention « sur place » : la salle est bien ouverte à la restauration sur place
- [ ] Photos : vous pouvez ajouter d'autres prises de vue dans `assets/img/plats/`
- [ ] Éventuel nom de domaine + fichier `CNAME`

---

## 5. Technique

- 100 % statique, aucune dépendance, aucun cookie, aucun script de mesure d'audience.
- Accessibilité : lien d'évitement, contrastes vérifiés, `aria-*` sur le menu et la navigation,
  respect de `prefers-reduced-motion`, navigation clavier complète.
- Référencement : balises `title`/`description` uniques, Open Graph, données structurées
  Schema.org `Restaurant` et `Menu`, sitemap.
- Compatibilité : Chrome, Safari, Firefox, Edge (versions récentes), iOS et Android.
- Poids total du site : environ 1,5 Mo, images incluses.

Bon service, et bon appétit ! 🇰🇷

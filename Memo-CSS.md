# Memo CSS

## Informations Importantes

Ce document ne comprend pas toutes les propriétés CSS, mais uniquement une sélection des plus importantes. Si vous voulez avoir accès à toutes les propriétés, vous pouvez vous rendre sur le site de [Mozilla Developer](https://developer.mozilla.org/fr/docs/Web/CSS).

Quelques liens utiles :

- [Les Unités CSS](https://www.w3schools.com/css/css_units.asp)
- [Les Flexbox en CSS](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Les Grid en CSS](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Les Animations en CSS](https://css-tricks.com/almanac/properties/a/animation/)
- [Valeur par défaut des balises HTML](https://www.w3schools.com/cssref/css_default_values.php)

## Les Sélecteurs CSS

### Le sélecteur d'éléments

> ```css
> p {
>   text-align: center;
>   color: red;
> }
> ```
>
> Sélectionne tous les éléments `<p>`

### Le sélecteur de classe

> ```css
> .center {
>   text-align: center;
>   color: red;
> }
> ```
>
> Sélectionne tous les éléments avec la classe `center`

> ```css
> p.center {
>   text-align: center;
>   color: red;
> }
> ```
>
> Sélectionne tous les éléments `<p>` avec la classe `center`

### Le sélecteur d'identifiant

> ```css
> #center {
>   text-align: center;
>   color: red;
> }
> ```
>
> Sélectionne l'élément avec l'identifiant `center`

### Le sélecteur d'attribut

Ce sélecteur peut être très complexe. Pour plus d'information, voir [ici](https://www.w3schools.com/css/css_attribute_selectors.asp).

> ```css
> input[type="text"] {
>   background-color: yellow;
> }
> ```
>
> Sélectionne tous les éléments `<input>` avec l'attribut `type="text"`

### Le sélecteur de pseudo-classes

> ```css
> a:hover {
>   color: red;
> }
> ```
>
> Sélectionne tous les éléments `<a>` lorsque la souris est au-dessus

#### Liste des pseudo-classes

Cette liste ne contient que les pseudo-classes principalement utilisées pour plus d'infos voir [ici](https://www.w3schools.com/css/css_pseudo_classes.asp)

| Pseudo-classe                                                        | Description                                                                                                                |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| [:hover](https://www.w3schools.com/cssref/sel_hover.asp)             | Sélectionne l'élément au survol                                                                                            |
| [:active](https://www.w3schools.com/cssref/sel_active.php)           | Sélectionne l'élément actif                                                                                                |
| [:root](https://www.w3schools.com/cssref/sel_root.asp)               | Sélectionne l'élément racine du document                                                                                   |
| [:not](https://www.w3schools.com/cssref/sel_not.asp)                 | Sélectionne l'élément qui ne correspond pas à la condition                                                                 |
| [:focus](https://www.w3schools.com/cssref/sel_focus.asp)             | Sélectionne l'élément au focus (input)                                                                                     |
| [:enabled](https://www.w3schools.com/cssref/sel_enabled.asp)         | Sélectionne l'élément activé (input)                                                                                       |
| [:disabled](https://www.w3schools.com/cssref/sel_disabled.asp)       | Sélectionne l'élément désactivé (input)                                                                                    |
| [:empty](https://www.w3schools.com/cssref/sel_empty.asp)             | Sélectionne l'élément qui n'a pas d'enfants                                                                                |
| [:first-child](https://www.w3schools.com/cssref/sel_first-child.asp) | Sélectionne le premier élément enfant                                                                                      |
| [:last-child](https://www.w3schools.com/cssref/sel_last-child.asp)   | Sélectionne le dernier élément enfant                                                                                      |
| [:nth-child(n)](https://www.w3schools.com/cssref/sel_nth-child.asp)  | Sélectionne le n<sup>ème</sup> élément enfant <br/> On peut aussi sélectionner un élément sur deux avec `:nth-child(2n+1)` |
| [:checked](https://www.w3schools.com/cssref/sel_checked.asp)         | Sélectionne les éléments cochés (checkbox)                                                                                 |

### Le sélecteur de pseudo-éléments

> ```css
> p::after {
>   content: " - fin";
> }
> ```
>
> Sélectionne les éléments `<p>` et ajoute du contenu après

#### Liste des pseudo-éléments

| Pseudo-élément                                                         | Description                                 |
| ---------------------------------------------------------------------- | ------------------------------------------- |
| [::after](https://www.w3schools.com/cssref/sel_after.php)              | Ajoute du contenu après l'élément           |
| [::before](https://www.w3schools.com/cssref/sel_before.php)            | Ajoute du contenu avant l'élément           |
| [::first-letter](https://www.w3schools.com/cssref/sel_firstletter.asp) | Sélectionne la première lettre de l'élément |
| [::first-line](https://www.w3schools.com/cssref/sel_firstline.asp)     | Sélectionne la première ligne de l'élément  |
| [::marker](https://www.w3schools.com/cssref/sel_marker.asp)            | Sélectionne le marqueur d'une liste         |
| [::selection](https://www.w3schools.com/cssref/sel_selection.asp)      | Sélectionne le texte sélectionné            |

### Sélecteurs combinés

#### Sélection de plusieurs éléments

> ```css
> h1, h2, h3 {
>   text-align: center;
>   color: red;
> }
> ```
>
> Sélectionne tous les éléments `<h1>`, `<h2>` et `<h3>`

#### Sélection d'éléments enfants

> ```css
> div p {
>   text-align: center;
>   color: red;
> }
> ```
>
> Sélectionne tous les éléments `<p>` qui sont enfants d'un élément `<div>`

#### Sélection d'éléments descendants

> ```css
> div > p {
>   text-align: center;
>   color: red;
> }
> ```
>
> Sélectionne tous les éléments `<p>` qui sont descendants d'un élément `<div>`

#### Sélection éléments adjacents

> ```css
> div + p {
>   text-align: center;
>   color: red;
> }
> ```
>
> Sélectionne tous les éléments `<p>` qui sont directement suivis d'un élément `<div>`

## Les Propriétés CSS

### Les propriétés de couleur et de fond

| Propriété                                                                                    | Valeurs possibles                                                                      | Description                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [color](https://developer.mozilla.org/fr/docs/Web/CSS/color)                                 | `#000`, <br/> `#000000`, <br/> `rgb(0, 0, 0)`, <br/> `rgba(0, 0, 0, 1)`, <br/> `black` | Couleur du texte                                                                                                                                                                                   |
| [background](https://developer.mozilla.org/fr/docs/Web/CSS/background)                       | -                                                                                      | Super propriété qui combine `background-color`, `background-image`, `background-position`, `background-repeat`, `background-attachment`, `background-size`, `background-origin`, `background-clip` |
| [background-color](https://developer.mozilla.org/fr/docs/Web/CSS/background-color)           | `#000`, <br/> `#000000`, <br/> `rgb(0, 0, 0)`, <br/> `rgba(0, 0, 0, 1)`, <br/> `black` | Couleur de fond                                                                                                                                                                                    |
| [background-image](https://developer.mozilla.org/fr/docs/Web/CSS/background-image)           | `url('image.png')`, <br/> `linear-gradient(#e66465, #9198e5)`, <br/> `none`            | Image de fond                                                                                                                                                                                      |
| [background-position](https://developer.mozilla.org/fr/docs/Web/CSS/background-position)     | `top`, <br/> `bottom`, <br/> `left`, <br/> `right`, <br/> `center`,<br/> `(x,y)`       | Position de l'image de fond                                                                                                                                                                        |
| [background-repeat](https://developer.mozilla.org/fr/docs/Web/CSS/background-repeat)         | `repeat`, <br/> `repeat-x`, <br/> `repeat-y`, <br/> `no-repeat`                        | Répétition de l'image de fond                                                                                                                                                                      |
| [background-attachment](https://developer.mozilla.org/fr/docs/Web/CSS/background-attachment) | `scroll`, <br/> `fixed`                                                                | Fond fixe                                                                                                                                                                                          |
| [background-size](https://developer.mozilla.org/fr/docs/Web/CSS/background-size)             | `auto`, <br/> `cover`, <br/> `contain`, <br/> `100% 100%`                              | Taille de l'image de fond                                                                                                                                                                          |
| [background-origin](https://developer.mozilla.org/fr/docs/Web/CSS/background-origin)         | `border-box`, <br/> `padding-box`, <br/> `content-box`, <br/> `inherit`                | Zone de positionnement du fond                                                                                                                                                                     |
| [background-clip](https://developer.mozilla.org/fr/docs/Web/CSS/background-clip)             | `border-box`, <br/> `padding-box`, <br/> `content-box`, <br/> `text`                   | Zone de remplissage du fond                                                                                                                                                                        |
| [opacity](https://developer.mozilla.org/fr/docs/Web/CSS/opacity)                             | `0.5`                                                                                  | Opacité de l'élément                                                                                                                                                                               |

### Les propriétés de boîtes

| Propriété                                                                                                                                                                                     | Valeurs possibles                                               | Description                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| [width](https://developer.mozilla.org/fr/docs/Web/CSS/width), <br/> min-width, <br/> max-width                                                                                                | `100px`, <br/> `100%`, <br/> `auto`                             | Largeur de l'élément                                                                    |
| [height](https://developer.mozilla.org/fr/docs/Web/CSS/height), <br/> min-height, <br/> max-height                                                                                            | `100px`, <br/> `100%`, <br/> `auto`                             | Hauteur de l'élément                                                                    |
| [margin](https://developer.mozilla.org/fr/docs/Web/CSS/margin), <br/> margin-top, <br/> margin-right, <br/> margin-bottom, <br/> margin-left, <br/> margin-inline, <br/> margin-block         | `10px`, <br/> `10px 20px`, <br/> `auto`                         | Marges extérieurs de la boîte                                                           |
| [padding](https://developer.mozilla.org/fr/docs/Web/CSS/padding), <br/> padding-top, <br/> padding-right, <br/> padding-bottom, <br/> padding-left, <br/> padding-inline, <br/> padding-block | `10px`, <br/> `10px 20px`, <br/> `auto`                         | Marges intérieurs de la boîte                                                           |
| [border](https://developer.mozilla.org/fr/docs/Web/CSS/border), <br/> border-top, <br/> border-right, <br/> border-bottom, <br/> border-left                                                  | `1px solid #000`, <br/> `none`                                  | Super-propriété de bordure qui combine : `border-width`, `border-color`, `border-style` |
| [border-width](https://developer.mozilla.org/fr/docs/Web/CSS/border-width)                                                                                                                    | `1px`, <br/> `thin`, <br/> `medium`, <br/> `thick`              | Largeur de la bordure                                                                   |
| [border-color](https://developer.mozilla.org/fr/docs/Web/CSS/border-color)                                                                                                                    | `#000`, <br/> `#000000`, <br/> `rgb(0, 0, 0)`, <br/> `black`    | Couleur de la bordure                                                                   |
| [border-style](https://developer.mozilla.org/fr/docs/Web/CSS/border-style)                                                                                                                    | `solid`, <br/> `dotted`, <br/> `dashed`, <br/> `double`         | Style de la bordure                                                                     |
| [border-radius](https://developer.mozilla.org/fr/docs/Web/CSS/border-radius)                                                                                                                  | `10px`, <br/> `50%`                                             | Arrondi des angles de la boîte                                                          |
| [box-shadow](https://developer.mozilla.org/fr/docs/Web/CSS/box-shadow)                                                                                                                        | `1px 1px 1px #000` <br/> (horizontal, vertical, fondu, couleur) | Ombre de la boîte                                                                       |

### Les propriétés de positionnement

Pour plus d'informations sur le positionnement, voir les guides [flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/), [grid](https://css-tricks.com/snippets/css/complete-guide-grid/) et [position](https://developer.mozilla.org/fr/docs/Web/CSS/position).

| Propriété                                                              | Valeurs possibles                                                           | Description                                      |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------ |
| [display](https://developer.mozilla.org/fr/docs/Web/CSS/display)       | `block`, <br/> `inline`, <br/> `inline-block`, <br/> `flex`, <br/> `grid`   | Type d'affichage                                 |
| [position](https://developer.mozilla.org/fr/docs/Web/CSS/position)     | `static`, <br/> `relative`, <br/> `absolute`, <br/> `fixed`, <br/> `sticky` | Positionnement de l'élément                      |
| [visibility](https://developer.mozilla.org/fr/docs/Web/CSS/visibility) | `visible`, <br/> `hidden`, <br/> `collapse`                                 | Visibilité de l'élément                          |
| [overflow](https://developer.mozilla.org/fr/docs/Web/CSS/overflow)     | `visible`, <br/> `hidden`, <br/> `scroll`, <br/> `auto`                     | Gestion du débordement                           |
| [float](https://developer.mozilla.org/fr/docs/Web/CSS/float)           | `left`, <br/> `right`, <br/> `none`                                         | Positionnement flottant                          |
| [clear](https://developer.mozilla.org/fr/docs/Web/CSS/clear)           | `left`, <br/> `right`, <br/> `both`, <br/> `none`                           | Gestion du débordement des éléments flottants    |
| [clip](https://developer.mozilla.org/fr/docs/Web/CSS/clip)             | `rect(0px, 100px, 100px, 0px)`                                              | Découpe de l'élément                             |
| [top](https://developer.mozilla.org/fr/docs/Web/CSS/top)               | `10px`, <br/> `auto`                                                        | Positionnement de l'élément par rapport au haut  |
| [right](https://developer.mozilla.org/fr/docs/Web/CSS/right)           | `10px`, <br/> `auto`                                                        | Positionnement de l'élément par rapport à droite |
| [bottom](https://developer.mozilla.org/fr/docs/Web/CSS/bottom)         | `10px`, <br/> `auto`                                                        | Positionnement de l'élément par rapport au bas   |
| [left](https://developer.mozilla.org/fr/docs/Web/CSS/left)             | `10px`, <br/> `auto`                                                        | Positionnement de l'élément par rapport à gauche |
| [z-index](https://developer.mozilla.org/fr/docs/Web/CSS/z-index)       | `1`, <br/> `auto`                                                           | Ordre d'affichage lors de superposition          |

### Les propriétés de texte

| Propriété                                                                        | Valeurs possibles                                                                   | Description                                                                                         |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [font](https://developer.mozilla.org/fr/docs/Web/CSS/font)                       | -                                                                                   | Super propriété qui combine `font-weight`, `font-style`, `font-size`, `font-variant`, `font-family` |
| [font-family](https://developer.mozilla.org/fr/docs/Web/CSS/font-family)         | `Arial`, <br/> `Helvetica`, <br/> `sans-serif`                                      | Définit la police de caractères utilisée                                                            |
| [font-size](https://developer.mozilla.org/fr/docs/Web/CSS/font-size)             | `16px`, <br/> `100%`, <br/> `1.4rem`                                                | Définit la taille de la police                                                                      |
| [font-weight](https://developer.mozilla.org/fr/docs/Web/CSS/font-weight)         | `bold`, <br/> `normal`                                                              | Définit la graisse de la police                                                                     |
| [font-style](https://developer.mozilla.org/fr/docs/Web/CSS/font-style)           | `italic`, <br/> `oblique`, <br/> `normal`                                           | Italique                                                                                            |
| [text-decoration](https://developer.mozilla.org/fr/docs/Web/CSS/text-decoration) | `underline`, <br/> `overline`, <br/> `line-through`, <br/> `blink`, <br/> `none`    | Soulignement du texte                                                                               |
| [font-variant](https://developer.mozilla.org/fr/docs/Web/CSS/font-variant)       | `small-caps`, <br/> `normal`, <br/> `common-ligatures`, <br/> `no-common-ligatures` | Variante de la police                                                                               |
| [text-transform](https://developer.mozilla.org/fr/docs/Web/CSS/text-transform)   | `uppercase`, <br/> `lowercase`, <br/> `capitalize`, <br/> `none`                    | Transformation du texte                                                                             |
| [text-align](https://developer.mozilla.org/fr/docs/Web/CSS/text-align)           | `left`, <br/> `right`, <br/> `center`, <br/> `justify`                              | Alignement du texte horizontal                                                                      |
| [vertical-align](https://developer.mozilla.org/fr/docs/Web/CSS/vertical-align)   | `baseline`, <br/> `sub`, <br/> `super`, <br/> `text-top`, <br/> `text-bottom`       | Alignement du texte vertical                                                                        |
| [line-height](https://developer.mozilla.org/fr/docs/Web/CSS/line-height)         | `14px`, <br/> `1.4em`, <br/> `140%`, <br/> `normal`                                 | Hauteur de ligne                                                                                    |
| [text-indent](https://developer.mozilla.org/fr/docs/Web/CSS/text-indent)         | `14px`                                                                              | Alinéa                                                                                              |
| [letter-spacing](https://developer.mozilla.org/fr/docs/Web/CSS/letter-spacing)   | `1px`, <br/> `0.1em`, <br/> `normal`                                                | Espacement entre les lettres                                                                        |
| [word-spacing](https://developer.mozilla.org/fr/docs/Web/CSS/word-spacing)       | `1px`, <br/> `0.1em`, <br/> `normal`                                                | Espacement entre les mots                                                                           |
| [white-space](https://developer.mozilla.org/fr/docs/Web/CSS/white-space)         | `normal`, <br/> `nowrap`, <br/> `pre`, <br/> `pre-line`, <br/> `pre-wrap`           | Gestion du retour à la ligne pour les espaces                                                       |
| [word-wrap](https://developer.mozilla.org/fr/docs/Web/CSS/word-wrap)             | `normal`, <br/> `break-word`                                                        | Retour à la ligne forcé                                                                             |
| [word-break](https://developer.mozilla.org/fr/docs/Web/CSS/word-break)           | `normal`, <br/> `break-all`, <br/> `keep-all`                                       | Gestion du retour à la ligne pour les mots                                                          |
| [text-shadow](https://developer.mozilla.org/fr/docs/Web/CSS/text-shadow)         | `1px 1px 1px #000`                                                                  | Ombre du texte                                                                                      |

### Propriétés de liste

| Propriété                                                                        | Valeurs possibles                                                                                                                                         | Description                                                                        |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [list-style](https://developer.mozilla.org/fr/docs/Web/CSS/list-style)           | -                                                                                                                                                         | Super propriété qui combine `list-style-type`, `list-style-position`, `list-image` |
| [list-style-type](https://developer.mozilla.org/fr/docs/Web/CSS/list-style-type) | `disc`, <br/> `circle`, <br/> `square`, <br/> `decimal`, <br/> `lower-roman`, <br/> `upper-roman`, <br/> `lower-alpha`, <br/> `upper-alpha`, <br/> `none` | Type de liste                                                                      |
| [list-style-position](https://developer.mozilla.org/fr/docs/Web/CSS/list-style)  | `inside`, <br/> `outside`                                                                                                                                 | Position de la liste                                                               |
| [list-style-image](https://developer.mozilla.org/fr/docs/Web/CSS/list-style)     | `url('image.png')`                                                                                                                                        | Image de la liste                                                                  |

### Propriétés de tableau

| Propriété                                                                        | Valeurs possibles            | Description                       |
| -------------------------------------------------------------------------------- | ---------------------------- | --------------------------------- |
| [border-collapse](https://developer.mozilla.org/fr/docs/Web/CSS/border-collapse) | `collapse`, <br/> `separate` | Gestion de la fusion des bordures |
| [empty-cell](https://developer.mozilla.org/fr/docs/Web/CSS/empty-cells)          | `show`, <br/> `hide`         | Gestion des cellules vides        |
| [caption-side](https://developer.mozilla.org/fr/docs/Web/CSS/caption-side)       | `top`, <br/> `bottom`        | Position du titre du tableau      |

### Propriétés des éléments interactifs

| Propriété                                                      | Valeurs possibles                        | Description          |
| -------------------------------------------------------------- | ---------------------------------------- | -------------------- |
| [cursor](https://developer.mozilla.org/fr/docs/Web/CSS/cursor) | `pointer`, <br/> `default`, <br/> `none` | Curseur de la souris |

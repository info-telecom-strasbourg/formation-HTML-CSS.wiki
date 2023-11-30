# Formation HTML / CSS

Lien du [TP](https://www.figma.com/file/gVh3cDsvhrMmp2nU3S1A9Z/Formation-HTML-%2F-CSS?type=design&node-id=1%3A2&mode=design&t=xH604VqGkrX9PToF-1)

Vous pouvez télécharger la correction et les images utilisées [ici](https://github.com/info-telecom-strasbourg/formation-HTML-CSS)

## Le langage HTML

- Définit la structure du document : il ne faut pas se soucier du style du document (couleurs, alignement, taille etc...) lorsque l'on écrit du HTML. C'est le rôle du CSS.
- Permet aux moteurs de recherche de comprendre votre site
- Un fichier HTML correspond à une page web. Il doit avoir l'extension `.html`
- Le fichier HTML racine d'un site web est appelé `index.html` (page d'accueil)
- Language de balisage
- 2 types de balises : 
  - balises doubles : `<p></p>`
  - balises autofermantes : `<br />`
- Les balises peuvent avoir des attributs : `<a href="https://google.com">Google</a>`

Pour plus d'informations voir le [memo HTML](https://github.com/info-telecom-strasbourg/formation-HTML-CSS/wiki/Memo-HTML).

### Code minimal

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="UTF-8" />
    <title>Document</title>
  </head>
  <body></body>
</html>
```

### L'en tête

Contient des informations sur le document. Ces informations doivent être situées entre les balises `<head></head>`.

- `<title></title>` : Le titre de la page. Il est affiché en haut dans l'onglet du navigateur.
- `<meta charset="UTF-8" />` : Définit l'encodage du document. Il est important de le définir pour que les caractères spéciaux soient affichés correctement.
- `<meta name="description" content="Ma description" />` : Définit la description de la page. Cette description est utilisée par les moteurs de recherche pour afficher un résumé de la page.
- `<link rel="icon" href="favicon.ico" />` : Définit l'icône de la page. Cette icône est affichée dans l'onglet du navigateur.

### Le corps

Le corps contient tout le contenu visible de la page. Il doit être situé entre les balises `<body></body>`. C'est ici que vous allez mettre tout le contenu de votre page.


### Les images

Pour ajouter une image à votre page, il faut utiliser la balise `<img />`. Cette balise est autofermante, c'est à dire qu'elle n'a pas de balise de fermeture. Elle a 2 attributs obligatoires : `src` et `alt`.
- `src` : le chemin vers l'image
- `alt` : le texte alternatif qui est affiché si l'image ne peut pas être chargée (vu également par les moteurs de recherche)

```html
<img src="/assets/image/mon-image.jpg" alt="Mon image" />
```

### Ajouter des icônes

Pour ajouter des icônes, il est recommandé d'utiliser un outil comme [fontawesome](https://fontawesome.com/).

Voici le code à ajouter dans l'en tête de votre document HTML pour utiliser fontawesome :
```html
<!-- Mon kit pour pouvoir importer les icônes -->
<script src="https://kit.fontawesome.com/7f977830a6.js" crossorigin="anonymous"></script>
```

Vous pouvez ensuite utiliser les icônes de fontawesome dans votre code HTML.

### Les formulaires

Pour faire des formulaires, il faut utiliser la balise `<form></form>`. Pour cette formation, je ne vous expliquerai pas comment traiter les informations envoyées par le formulaire. Cela doit être fait du côté backend ou avec JavaScript.

Voici un exemple de formulaire html :

```html
<form>
  <label for="nom">Nom</label>
  <input type="text" id="nom" name="nom" />
  <label for="prenom">Prénom</label>
  <input type="text" id="prenom" name="prenom" />
  <label for="email">Email</label>
  <input type="email" id="email" name="email">
  <label for="password">Mot de passe</label>
  <input type="password" id="password" name="password">
  <label for="cgu">Accepter les conditions d'utilisation</label>
  <input type="checkbox" id="cgu" name="cgu">
  <input type="submit" value="Envoyer" />
</form>
```

## Le Language CSS

- Définit le style d'un document.
- Fonctionne par sélecteurs : on sélectionne un élément HTML et on lui applique un style.
- Les sélecteurs peuvent être des balises, des classes ou des id.
- On modifie une liste de propriétés pour changer le style d'un élément.

Exemple : 
```css
p {
  color: red;
  font-size: 16px;
}
```

Pour plus d'informations voir le [memo CSS](https://github.com/info-telecom-strasbourg/formation-HTML-CSS/wiki/Memo-CSS).

### Comment ça marche ?

Pour ajouter du style à votre document vous avez plusieurs méthodes :
- ~~Utiliser l'attribut style sur une balise HTML : `<p style="color: red;">Mon texte</p>`~~ (🚨 à éviter)
- ~~Utiliser les balises `<style></style>` dans l'en tête de votre document HTML~~ (🚨 à éviter)
- Utiliser un fichier CSS externe : pour cela il faut ajouter `<link rel="stylesheet" href="FICHIER.css" />` à votre entête du fichier HTML (à privilégier)

Voici le code CSS que je recommande d'ajouter au début de votre fichier CSS pour éviter d'avoir des problèmes de mise en page :
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  overflow-x: hidden;
  scroll-behavior: smooth;
}
```

### Les sélecteurs

Les sélecteurs permettent de sélectionner un élément HTML et de lui appliquer un style. Il existe 3 types de sélecteurs :
- Les sélecteurs de balises : `p`, `h1`, `div` etc...
- Les sélecteurs de classes : `.ma-classe`
- Les sélecteurs d'id : `#mon-id`

Il est possible de combiner des sélecteurs :
- `p.ma-classe` : sélectionne tous les paragraphes qui ont la classe `ma-classe`
- `p, h1` : sélectionne tous les paragraphes et tous les titres de niveau 1
- `p .ma-classe` : sélectionne tous les éléments qui ont la classe `ma-classe` et qui sont à l'intérieur d'un paragraphe.

Il faut donc mettre des classes et des id sur les éléments HTML pour pouvoir les sélectionner précisément avec du CSS.

N'hésitez pas à créer des `div`dans le code HTML pour regrouper des éléments dans la même "boite".

### Margin et padding

Les marges et les paddings permettent de définir l'espace autour d'un élément. La différence entre les 2 est que les marges sont situées à l'extérieur de l'élément et les paddings à l'intérieur.

![margin-padding](https://www.zonecss.fr/img/faq/margin.gif)

### Changer la police

Pour importer une police je recommande d'utiliser [Google Fonts](https://fonts.google.com/). Vous pouvez ensuite l'importer dans votre code HTML

```html
<!-- Code copié depuis Google Fonts directement -->
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;600;700&family=Sail&display=swap" rel="stylesheet"/>
```

Vous pouvez ensuite utiliser la police dans votre code CSS :

```css
body {
  font-family: 'Inter', sans-serif; /* Ce code indique que la police utilisée est Inter (celle importée) mais si le navigateur ne la charge pas, il utilisera sans-serif */
}
```

### Les unités

Il existe énormément d'unités différentes en CSS. Je vous conseille d'utiliser les unités suivantes :
- `px` : pixels
- `rem` : unité relative à la taille de la police de caractère
- `%` : pourcentage de la taille de l'élément parent ayant une taille définie
- `vh` : pourcentage de la taille de l'écran
- `vw` : pourcentage de la largeur de l'écran

Pour avoir un design responsive, il faut utiliser au maximum des unités relatives comme `%` ou `rem`.

### Les flexbox

Les flexbox sont un moyen de positionner les éléments sur une page web. Il faut les utiliser dès que vous avez besoin d'aligner des éléments.

Voir sur ce [lien](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) pour plus d'informations.

### Les grilles

Les grilles sont un autre moyen de positionner les éléments sur une page web. Elles sont moins utiles que les flexbox mais dans certains cas plus pratiques.

Voir sur ce [lien](https://css-tricks.com/snippets/css/complete-guide-grid/) pour plus d'informations.

### Les media queries

Les media queries permettent de modifier le style d'un élément en fonction de la taille de l'écran. Elles sont très utiles pour faire un site web responsive.

Je vous conseille d'utiliser la syntaxe suivante : 
```css
@media screen and (max-width: 768px) {
  /* Votre code CSS */
}
```

## Quelques conseils

### Conception du site

- C'est toujours bien d'avoir une idée de ce à quoi va ressembler le site avant de commencer à coder. N'hésitez pas à faire des schéma sur papier pour organiser les différents éléments. Vous pouvez aussi utiliser des logiciels comme [Figma](https://www.figma.com/) pour faire des maquettes et des prototypes du site.
- Inspirez-vous des sites déjà existants. L'utilisateur est habitué à certaines conventions et il ne faut pas le perdre en faisant un site trop original.

### Organisation du code

- Penser à séparer votre code CSS en plusieurs fichiers pour que ce soit plus facile à maintenir. Par exemple, vous pouvez avoir un fichier `style.css` qui contient le style de base de votre site et créer un fichier différent pour chaque page.
- Utiliser les variables CSS pour éviter de répéter du code. Cela vous permet dans le cas ou vous voulez changer une couleur de ne pas avoir à changer toutes les occurrences de cette couleur dans votre code.
- Pensez à vérifier régulièrement le rendu de votre site quand vous ajoutez des styles.

### Accessibilité et responsive

- Penser que les moteurs de recherche lisent la page html : il faut par exemple toujours mettre l'attribut `alt` à une balise `<img />` pour que le moteur de rechercher comprenne à quoi cela correspond.
- N'oubliez pas de faire un site web "responsive", c'est à dire qui s'adapte à la taille de l'écran. Pour cela, vous pouvez utiliser les media queries CSS et préférer les unités comme `%` ou `rem` pour votre CSS.

### Pour faire un joli site

- Limitez vous à 1 ou 2 teintes de couleurs principales et n'utilisez que celles-ci pour votre site. Choisissez aussi une teinte de nuance de gris.
- Toujours penser à l'accessibilité de votre site web : on ne met pas de texte noir sur fond foncé et pas de texte blanc sur fond clair. N'hésitez pas à récupérer les couleurs sur des sites comme [radix-ui](https://www.radix-ui.com/colors) ou à vérifier le contraste de votre site sur [contrast ratio](https://contrast-ratio.com/).
- Laissez de l'espace entre les éléments de votre site. Cela permet de rendre le site plus lisible et plus agréable à utiliser.

## Pour aller plus loin

- PRATIQUEZ : c'est le meilleur moyen de progresser. Je vous conseille au début de ne pas utiliser ChatGPT ou Copilot pour coder votre site web. Apprenez à rechercher sur StackOverflow ou dans la documentation lorsque vous rencontrez un problème.
- La chaîne de [grafikart](https://www.youtube.com/@grafikart/videos) sur YouTube. Il y a beaucoup de vidéos sur le HTML et le CSS. Elles vous permettent de revoir un concept que vous n'avez pas bien compris de manière claire et visuelle.
- Reproduire des sites web (par exemple google ou wikipedia)
- Ne vous lancez pas directement dans votre gros projet et essayez d'abord de faire 2 ou 3 sites web simples pour vous entraîner.
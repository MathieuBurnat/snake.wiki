# AWA - The Snake


Ce document technique a pour objectif de détailler notre projet ainsi que d'exposer les librairies d'animation et de technologies web que nous avons prises.

---
# Cahier des charges

## Description

L’objectif de notre projet est de créer un site web animé comprenant un snake.

## Components
### Header
- Animation sur l'icon
- Bouton Play
- Menu permettant d'accéder aux différents onglets

### Play (Lance le Snake)
Lorsqu'un utilisateur jouera au snake, il y aura différentes animations qui apparaîtront comme un écran de "Game Over". Des petits icônes idiqueront les différentes statistiques du snake. (Score, Nourriture).

InGame :
- WASD : Mouvement
- Le snake grandit lorsqu'il mange des ressources
- Si le snake se mort la queue, il meurt
    - Game Over
    - Play Again

### How To Play

- Petite description du Snake
- Expliquer les fonctions de base
Ici l'objectif est d'avoir du contenu afin de pouvoir jouer avec une librarie comme `Magic Scroll`.

### About Us

- Détails sur les créateurs du projet
- S'amuser à créer deux flip-cards

### Help

- Contenu fictif qui nous permetterai de nous contacter
- Petite animation jolie d'un serpent qui monte vers l'utilisateur

### Footer
- Version du programme
    - Elle s'incrémente gentiment
- Auteurs
- Petit icon qui essaie *de se faire remarquer*
    - Si on clique dessus, on arrive sur la page github

---
# Technologies choisies

Ici, nous allons vous détailler les technologies que nous avons choisies.
Ces dernières sont regroupées par leurs `utilisations` au sein de notre projet.

## Framework CSS : `Tailwind`

Nous avons décidé d'utiliser Tailwind afin de nous aider à façonner notre site web.

Ce dernier est très utile car nous pouvons facilement intégrer des styles css à l'intérieur de nos `components` en `HTML`.

### Exemple de code :

Au lieu de devoir créer puis modifier notre classe `title`, avec ces attributs CSS :

```css
.title{
    justify-content: center;
    align-content: center;
    color: rgb(52 211 153);
}
```

Nous pourrons simplement écrire cela :
```html
<p class = "justify-center content-center text-emerald-400">
    Je suis un magnifique text grâce à Tailwind :)
</p>
```

## Animation CSS : `Animate.style`
*Aka* [Animate.CSS](https://animate.style/), cette librairie pratique va nous aider à rapidement utiliser des animations sur notre contenu.

Après [l'installation](https://github.com/animate-css/animate.css#installation) de cette librarie, il nous suffira de rajouter un `tag` de l'animation que nous souhaitons.

Note : Toutes les animations, ainsi que le détail de ces dernières sont affichées dans la page d'accueil. Ceci est très pratique ! :+1: 

### Exemple de code

Il suffit de `set` une classe à notre contenu :

```html
<p class="my-animated-text"> Hello There ! </p>
```

Puis de rajouter le `tag` souhaité dans son style :
```css
.my-animated-text{
    animation: bounceInRight;
    animation-duration: 3s;
    ...
}
```

## Animation JS : `Anime.js`

Nous avons aussi utilisé `Anime.js`. Cette librairie très utile nous permet de facilement d'animer des objets `HTML`.

### Exemple de code

Ici nous animons un chiffre pour "l'incrémenter en live".
````html
<script>
    // Get the number
    var objPropLogEl = document.querySelector('.number');

    // create an temp object
    var myObject = {
        number: 0
    }

    // increase our object by 100 and update it
    anime({
        targets: myObject,
        number: 100,
        easing: 'linear',
        round: 1,

        update: function () {
            objPropLogEl.innerHTML = JSON.stringify(myObject.number);
        }
    });
</script>
````


## PixiJS: Framework de rendu graphique

PixiJS permet de créer du contenu graphique interactif, comme des jeux ou des animations, en utilisant la technologie WebGL. La librairie offre une couche d'abstraction qui rend la puissance de WebGL plus accessible sans pour autant perdre en fonctionnalité. Pour les plateformes ne supportant pas WebGL, PixiJS utilise les canvas HTML5.

### Exemple de code

```javascript
import * as PIXI from 'pixi.js';

// Crée l'application PixiJS
const app = new PIXI.Application();

// Ajoute l'application au DOM
document.body.appendChild(app.view);

// Charge une texture
app.loader.add('bunny', 'bunny.png').load((loader, resources) => {
    // .. puis crée un sprite à partir de cette texture
    const bunny = new PIXI.Sprite(resources.bunny.texture);

    // Position par défaut du lapin
    bunny.x = app.renderer.width / 2;
    bunny.y = app.renderer.height / 2;

    // Point de rotation au milieu du sprite
    bunny.anchor.x = 0.5;
    bunny.anchor.y = 0.5;

    // Ajoute le sprite à notre scène
    app.stage.addChild(bunny);

    // Update loop appelée à chaque nouvelle frame
    app.ticker.add(() => {
         // Fait tourner le sprite un peu chaque frame
        bunny.rotation += 0.01;
    });
});
```


# Sources

Notre projet github : https://github.com/MathieuBurnat/snake
Tailwind : https://tailwindcss.com/docs/installation
Anime.CSS : https://animate.style/
Anime.JS : https://animejs.com/
PixiJs : https://pixijs.com/
PixiJs - Examples : https://pixijs.io/examples/#/demos-basic/container.js
FlipCard : https://www.w3schools.com/howto/howto_css_flip_card.asp

--- 
# Auteurs
- Burnat Mathieu
- Imfeld Dimitri
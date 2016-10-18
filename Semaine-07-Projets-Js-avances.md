# Semaine 7 - Projets Js Avancés

## Objectifs
- Gestion des dépendances (NPM) / NIH syndrom / recréer la roue
- this / bind / apply / call
- setTimeout / setInterval
- organiser son code en objet


## Introduction
Une petite vidéo / chanson pour se mettre en jambe ?
* [:tv: Countdown for what](https://www.youtube.com/watch?v=HMUDVMiITOU)

***

# Lundi
- organiser son code en objet
- Design Pattern

``` javascript
// app.js
(function(){
	"use strict";
	
	var app = {
		prenom: null,
		defaultSeconds: 180, // = 3 minutes
		time: null,

		init: function(){
			app.prenom = "Simplon";
			app.time = defaulTime;
			app.start(app.time);
		},
		
		start: function(tempsQuiPasse){
			console.log("Et c'est le "+tempsQuiPasse);
		}
	};

	app.init();
})();

```

- continuer le Countdown

***

# Mardi
* this / bind / apply / call
	* [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
	* [bind](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
	* [apply](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)
	* [call](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
	* [Strict Mode](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Strict_mode)

``` javascript
/*

- apply(ctx, [args])
- call(ctx, args ...)

*/

$('b').on(eventName, this.start.bind(this));

var self = this;


```

***

# Mercredi
- Révisions

***

# Jeudi & Vendredi
- Gestion des dépendances (NPM) / NIH syndrom / recréer la roue

***

## Mise en application
- [moment.js](http://momentjs.com/) définir le jour de la semaine en fonction d'une date fournie par l'utilisateur, 
- [showdown](https://github.com/showdownjs/showdown) & [faker](https://github.com/marak/Faker.js/) créer un mini-moteur de blog markdown->html,
- [showdown](https://github.com/showdownjs/showdown) markdown to html live converter

[Intro rapide à markdown](http://commonmark.org/help/tutorial/)


***

## Exploration
Des liens ou des sujets à explorer
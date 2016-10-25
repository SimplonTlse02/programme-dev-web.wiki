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
- Code Review du Countdown
	+ Si une variable contient une quantité, précisez l'untité
		- le mieux : directement dans le temps : timeSeconds
		- sinon en commentaires : time: null // seconds
	+ Indentez votre code
- Bonus du CountDown
	* Mesurer le temps que mets le chronomètre pour écouler 5 minutes. Idem pour 10 minutes.
	* Faire en sorte que la différence entre le temps écoulé et le temps du chronomètre soit < 1s (cf objet Date)
- Créer un nouveau projet Pomodoro avec les mêmes bases
- Publier le tout sur GithubPages
- [Date MDN](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Date)

## Rappel sur les branches
Relire [le chapitre 3 de la doc officielle](https://git-scm.com/book/fr/v2/Les-branches-avec-Git-Les-branches-en-bref)

``` bash
# je vérifie sur quelle branche je suis.
git status
# Ici, je démarre sur master

# Je créer une nouvelle branche et je vais dessus
git checkout -b maNouvelleBranche

# Si ma branche est déjà créée, je me déplace (sans l'option -b)
git checkout maNouvelleBranche

# Je vérifie que je suis bien sur maNouvelleBranche
git status

# Je merge le contenu de la branche master sur ma branche courant
git merge master
# Je règle les conflits s'il y en a

# je pousse sur github
git push origin codeReview

# Et je retourne sur master pour continuer à bosser
git checkout master

```

## Devinette du jour :
#### "Return Largest Numbers in Arrays" challenge

``` javascript
/*
	Return an array consisting of the largest number from each provided sub-array.
	For simplicity, the provided array will contain exactly 4 sub-arrays.
*/
function largestOfFour(arr) {
  // You can do this!
	var resultArray = null;
  return resultArray;
}

largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]);// returns : [5, 27, 38, 1001]

```
- Cours vidéo sur le débug Js (gratuit qq jours seulement, sinon on y a accès.)
	* [:tv: Chrome Developer Tools](https://egghead.io/courses/using-chrome-developer-tools-elements)
	* [:tv: Sources Panel](https://egghead.io/courses/chrome-devtools-sources-panel)
	* [:tv: Network Panel](https://egghead.io/courses/chrome-devtools-network-panel)
- Révisions
	* [:tv: Part 1](https://www.livecoding.tv/simplon_toulouse/videos/MqEqV-simplon-toulouse-revision-js-2016-10-19)
	* [:tv: Part 2](https://www.livecoding.tv/simplon_toulouse/videos/Nr0YM-simplon-toulouse-revision-js-2016-10-19-2)
***

# Jeudi
## Les couleurs en CSS
* [Doc MDN](https://developer.mozilla.org/fr/docs/Web/CSS/Type_color)
* [Quack Kit](http://www.quackit.com/css/css_color_codes.cfm)
	* plusieurs moyens pour les couleurs : 
		* keyword : 'red', 'skyblue', ...
		* notation héxadécimal : #12QF03
		* rgb()
		* hsl()
		* rgba()
		* hsla()
``` css
.ma-div {
	/* Les lignes suivantes sont équivalentes */

	color : green; /* keyword */

	color : #00FF00; /* hexadécimal */
	color : #0F0; /* hexadécimal bis */
	
	color : rgb(0, 255, 0); 
	
	color : rgb(0%, 100%, 0%);/* pas trop utilisé */
	
	color : hsl(120, 100%, 50%);

	color : rgba(0, 255, 0, 1);
	
	color : hsla(120, 100%, 50%, 1);
}
```

## Gestion des dépendances (NPM)

``` bash
# NE JAMAIS AJOUTER nodes_modules A GIT
# JAMAIS
# JAMAIS

# ===== Cas 1 =====
# création d'un projet
touch index.html app.js

# Initialisation du repo git
git init
git add index.html app.js

# Initialisation de npm et génération du fichier package.json
npm init
git add package.json

# puis vous codez ...
# ...
# et vous ajoutez une (ou plusieurs) dépendance(s)
npm install --save jquery moment

# Le fichier package.json est mis à jour
# node_modules/ apparaît comme 'untracked' par git. On le rajoute au fichier .gitignore
echo "node_modules/" >> .gitignore

git add .gitignore

# ...
```

``` bash
# ===== Cas 2 =====
# Récupération d'un projet existant

git clone git@github.com/MonSuperPseudo/MonBeauProjet/.git

# A priori, le code contient déjà : 
# - package.json
# Il ne reste donc qu'à installer les dépendances

npm install

# Si ce n'est pas déjà fait, ajouter 'node_modules/' à .gitignore
echo "node_modules/" >> .gitignore

# ...

```

- [NIH syndrom](https://en.wikipedia.org/wiki/Not_invented_here) / recréer la roue
- Exercice [What a day](https://github.com/SimplonTlse02/what-a-day)

## Mise en application
- [moment.js](http://momentjs.com/) définir le jour de la semaine en fonction d'une date fournie par l'utilisateur,
- [showdown](https://github.com/showdownjs/showdown) markdown to html live converter

[Intro rapide à markdown](http://commonmark.org/help/tutorial/)

***

# Vendredi
- $.ajax
- [showdown](https://github.com/showdownjs/showdown) & [faker](https://github.com/marak/Faker.js/) créer un mini-moteur de blog markdown->html,
***

## Exploration
Des liens ou des sujets à explorer

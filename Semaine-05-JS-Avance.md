# Semaine 05

## Objectifs
* Comprendre la portée des variables et des fonctions
* Apprendre à manipuler 'this'

## Introduction
Une petite vidéo / chanson pour se mettre en jambe ?

***

## Lundi
* Le Scope en Js
	* [MDN : Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
	* [MDN : Variable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var)
	* [MDN : Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)
* Exercice live
``` javascript
# scope.js
var x = "hello";

function l(){
	console.log(x);
}
l();

# Puis exécuter avec node : node scope.js
# Affiche hello

``` 

``` javascript
# scope.js
var x = "hello";

function l(){
	x = "bye";
	console.log(x);
}

l();

# Puis exécuter avec node : node scope.js
# Affiche : bye

``` 

``` javascript
# scope.js
var x = "hello";

function l(){
	x = "bye";
}

console.log(x);
l();
console.log(x);

# Puis exécuter avec node : node scope.js
# Affiche : 
# $ hello
# $ bye
``` 
*


***

## Mardi
* Jeu du Puissance 4 En js
	- mode 2 joueurs
* Jeu des fourmis

***

## Mercredi
* Continuer les excerices Js 
* Révisions Js
	+ [Part 1](https://www.livecoding.tv/simplon_toulouse/videos/QqxEa-simplon-toulouse-revision-js-2016-10-05)
	+ [Part 2](https://www.livecoding.tv/simplon_toulouse/videos/yYOGM-simplon-toulouse-revision-js-2016-10-05-2)

***

## Jeudi
* Continuer les excerices Js 
* Lancement de l'organisation du Meetup #S02E01

***

## Vendredi
* Continuer les excerices Js 

***

## Exploration
Des liens ou des sujets à explorer
* [Strict Mode en Js](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)
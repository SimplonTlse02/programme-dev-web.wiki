# Semaine 05

## Objectifs
* Comprendre la portée des variables et des fonctions
* Apprendre à manipuler 'this'
* 
* 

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
* 
* 
* 

***

## Mercredi
* 
* 
* 

***

## Jeudi
* 
* 
* 

***

## Vendredi
* 
* 
* 

***

## Exploration
Des liens ou des sujets à explorer
* [Strict Mode en Js](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)
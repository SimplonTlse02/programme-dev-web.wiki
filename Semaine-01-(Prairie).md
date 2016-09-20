# Semaine 1 (Prairie)

## Objectifs
* Se familiariser avec la méthode Simplon
* Découvrir le développement web et des process "the hard way"
* Apprendre à chercher de l'information
* Apprendre à déboguer
* Apprendre à lire la documentation #RTFM


## Introduction
* [:tv: Just Do It](https://www.youtube.com/watch?v=ZXsQAXx_ao0)
* [:tv: Just Do It - Remix](https://www.youtube.com/watch?v=HF4hJ_2aNg8)


***

## Lundi
* Présentation générale
* Configuration de son environnement de travail
	* Ubuntu
		* [:tv: Inside your computer(4mn)](https://www.youtube.com/watch?v=AkFi90lZmXA)
		* [OpenClassRoom](https://openclassrooms.com/courses/reprenez-le-controle-a-l-aide-de-linux)
	* Slack
	* Sublime Text
        * [Shortcut](http://docs.sublimetext.info/en/latest/reference/keyboard_shortcuts_win.html)
	* Vim
* Premiers pas avec la ligne de commande
	* [Interface système](https://fr.wikipedia.org/wiki/Interface_syst%C3%A8me)
	* [:tv: Les lignes de commandes Unix](https://www.youtube.com/watch?v=Mzc7XS1LjrQ)
	* [Codecademy](https://www.codecademy.com/learn/learn-the-command-line)
	* [Les commandes de base de Linux](http://www.lmd.jussieu.fr/~flott/polytechnique/mec583_08/linux_vi_f77.pdf)
	* pwd, whoami, cd, ls, ll, cp, mkdir, rm, touch, cat, exit, clear, reboot, ps -aux, grep, kill ...



***

## Mardi
* Introduction à HTML 
	* [Commencer avec le web](https://developer.mozilla.org/fr/docs/Apprendre/Commencer_avec_le_web)
	* [Mozilla : Introduction au HTML](https://developer.mozilla.org/fr/docs/Web/Guide/HTML/Introduction )
	* [OpenClassRoom](https://openclassrooms.com/courses/apprenez-a-creer-votre-site-web-avec-html5-et-css3)
	* [Codecademy](https://www.codecademy.com/learn/web)
        * [Structure Html](https://fr.wikipedia.org/wiki/Hypertext_Markup_Language#Structure_des_documents_HTML)

* Lancement du [projet CV](https://github.com/SimplonTlse02/prairie/blob/master/projet_cv.md)

### Installer un programme
#### Depuis un dépôt APT
par exemple, vlc : 
```
sudo apt-get install vlc
```
[Documentation apt-get](https://doc.ubuntu-fr.org/apt-get)
#### Depuis un paquet Debian .deb
par exemple SublimeText
```
sudo dpkg -i ./Downloads/sublime-text_build-3114_amd64.deb
```
[Documentation dpkg](https://doc.ubuntu-fr.org/dpkg)

### Sublime Text
* Installer Package Controller
* Installer emmet

``` html
! (puis tab)
h1 (puis tab)
ul>li*3 (puis tab)
p.bleu (puis tab)
```

* Problème avec PythonV8 library ?



 ***

## Mercredi
* Prise en main de Git
	* [Try git](https://try.github.io/levels/1/challenges/1)
	* [Git Book](https://git-scm.com/book/fr/v2)
	* [OpenClassRoom](https://openclassrooms.com/courses/gerer-son-code-avec-git-et-github)
	* [Git Cheat Sheet](https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf)
	* [:tv: Git Getting Started](https://www.youtube.com/watch?v=xH27nr7iaZM&index=3&list=PLEIPSRdn5KEoLbRZJuS4bLlldQ4wiA5Nf)
* Création de profil Github
* Gérer son projet CV avec Git et Github


### Prendre en main git
``` bash
# Créer et se déplacer dans un nouveau dossier
mkdir projet_nemo
cd projet_nemo

# Initialiser le projet avec Git
git init
# Vérifier le status
git status
# Ajouter le premier fichier (modifié avec Sublime Text par exemple)
git add index.html
git status
# Le fichier est maintenant ajouté mais pas encore validé
# Git commit pour sauvegarder dans le marbre ces changements
git commit

# Sur votre machine locale, tout est prêt.
# On va l'envoyer sur un repo Github.
# Tout d'abord, créer un repo Github avec une description cohérente.
# Puisqu'on veut relier le repo git de notre machine, avec le repo
# sur Github, on va récupérer le lien git@github:monrepomagique/projet.git
# On relie donc nos deux repo :
git remote add orgin git@github:monrepomagique/projet.git
# On envoie le code de notre machine vers le repo github.
git push origin master
# Dans le cas où il y à déjà un ou plusieur fichier dans votre repo
# et que le push est impossible vu que votre répo n'est pas à jour
# il faudrat donc récuppérer ce qu'il y a dans votre repo git hub
git pull origin master
# Une fois les fichiers récupérer il faudrat refaire un commit.
# Le message de commit sera automatique.
# Pour finir il faut push sur votre repo.
```

### Générer une clé ssh
```
ssh-keygen
```
[Générer une clé ssh](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

***

## Jeudi
* Découverte du CSS
	+ [CSS : Les bases](https://developer.mozilla.org/fr/Apprendre/Commencer_avec_le_web/Les_bases_CSS)
	+ [Apprendre le css](https://developer.mozilla.org/fr/Apprendre/CSS)
	+ [CSS Dinner](http://flukeout.github.io/)
	+ [Getting started ](https://docs.webplatform.org/wiki/guides/getting_started_with_css)
	+ [Flexbox Froggy](http://flexboxfroggy.com/)
	+ [Flexbox Defense](http://www.flexboxdefense.com/)
	+ [CSS tutorials](https://docs.webplatform.org/wiki/css/tutorials)
	+ [Learn layout](http://learnlayout.com)
	+ [:tv: Tuto vidéo flexbox](https://www.grafikart.fr/tutoriels/html-css/flexbox-806)
	+ [Guide to flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
	+ [Library : flexboxgrid](http://flexboxgrid.com/)
	+ [Library : Gridlex](http://gridlex.devlint.fr/)
* Projet [CSS101](https://github.com/SimplonTlse02/CSS101)



***

## Vendredi
* Introduction à la programmation avec [Scratch](https://scratch.mit.edu/)
	* [PacMan sur Scratch](https://scratch.mit.edu/projects/2345919/)
	* [Projet Labyrinthe](https://github.com/SimplonTlse02/prairie/blob/master/projet_labyrinthe.md)
* Découverte de Js	
	* [OpenClassRoom](https://openclassrooms.com/courses/apprenez-a-coder-avec-javascript)
	* [MDN : Les bases de Javascript](https://developer.mozilla.org/fr/Apprendre/Commencer_avec_le_web/Les_bases_JavaScript)
	* [Eloquent Javascript](http://fr.eloquentjavascript.net/)
	* [Codecademy](https://www.codecademy.com/fr/learn/javascript)
	* [Codecombat](https://codecombat.com/)
* Editeurs en ligne
	* [JsBin](https://jsbin.com/?html,output)
	* [Codepen](http://codepen.io/pen/)
	* [JsFiddle](https://jsfiddle.net/)

### Exercices Js
#### Calculatrice
* Réaliser un calculatrice simple
	* choisir une opération : + * / -
	* choisir un 1er nombre
	* choisir un 2eme nombre
	* Afficher le résultat
* Bonus
	* améliorer l'UI/UX pour que cela ressemble à une vraie calculatrice

#### Nombre mystère
* Il faut deviner le nombre choisi par l'ordinateur
	* choisir un nombre entre 0 et 9
	* le programme dit si le nombre mystère est plus ou moins
	* après 3 tentatives, la partie est perdue
* Bonus
	* pouvoir choisir les nombres min et max
	* pouvoir choisir le nombre de tentatives

#### Fizzbuzz
* Le programme écrit tous les nombres entre 0 et 100
    * pour chaque multiple de 5 il écrit "buzz"
    * pour chaque multiple de 7 il écrit "fizz"
    * pour chaque multiple de 5 et 7 il écrit "fizzbuzz"


## Exploration
### Pastille du numérique 
* L'internet de la toile, c'est quoi ?
    + [:tv: How it works (5mn)](https://www.youtube.com/watch?v=7_LPdttKXPc)
    + [:tv: How it works (2mn)](https://www.youtube.com/watch?v=qv0XCaUkfNk)
    + [:tv: History of the internet (8mn)](https://www.youtube.com/watch?v=9hIQjrMHTv4)
    + [:book: Historique détails :clock1: ](http://www.internetsociety.org/fr/internet/qu’est-ce-que-l’internet/histoire-de-l’internet/un-bref-historique-de-linternet)
    + [Fonctionnement du web ](https://developer.mozilla.org/fr/Apprendre/Commencer_avec_le_web/Le_fonctionnement_du_Web)
    + [What is the World Wide web : 4mn](https://www.youtube.com/watch?v=J8hzJxb0rpc)

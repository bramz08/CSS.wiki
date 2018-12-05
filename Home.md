Welcome to the CSS wiki!

**# Animation CSS**

## La balise @keyframes qu'es que c'est ?

@keyframes est une balise qui permet de faire des animation sur CSS

Pour utiliser cette balise il faut tout d'abord la crée,ensuite mettre un nom sur cette @keyframes.
 
@keyframes example {

A présent cette animation se nomme example, pour que l'animation change d'une couleur à un autre on peut écrire, à la 

suite de @keyframes example {

to 

{
background-color:red

}

from 

{

background-color:green

}

}

L'animation passe de rouge à vert

Maintenant il faut assigné et configuré cette animation pour le faire, il faut crée une div la configuré comme bon vous semple. dans cette exemple on va utilisé cette configuration

div {

    width: 300px;
    height: 400px;
    position: relative;
    background-color: red;
}

Nous avons un block rouge, a la suite de la couleur il faut maintenant écrire le nom de l'animation pour ce cas la sa sera exemple.Voici la div avec toute les configuration

div {

    width: 300px;
    height: 400px;
    position: relative;
    background-color: red;
    animation-name: example;
    animation-duration: 10s;
	animation-direction:alternate;
	animation-iteration-count:infinite;
}

Animation-duration est comme son nom l'indique la durée de l'animation, dans cette exemple elle dure 10s

Animation-iteration-count:infinite est nombre de fois que joue l'animationpour toujours. Mettre un chifre pour avoir un nombre préscis


Animation-direction:normal;reverse;alternate;alternate-reverse permet de gérer la direction de l'animation 

Pour gérer la vitesse de l'animation

Ajouter animation-timing-function:ease par défaut

				linear la vitesse reste la même

				ease-in la vitesse est ralenti au début

				ease-out la vitesse est ralenti à la fin

				ease-in-out la vitesse est ralenti au début et à la fin

				cubic-bezier(n,n,n,n) gérer la vitesse soi-même



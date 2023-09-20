La base de données est entièrement générée et administrée à l'aide de l'ORM [Sequelize](https://sequelize.org/docs/v6/). Ainsi, le choix du [SGBD](https://fr.wikipedia.org/wiki/Syst%C3%A8me_de_gestion_de_base_de_donn%C3%A9es) n'a pas énormément d'importance puisque Sequelize permet l'usage d'un grand éventail de SGBD. Pour le développement, nous vous proposons d'utiliser MySQL, mais notez que ce choix est purement arbitraire et n'a pas d'importance : vous pouvez utiliser un autre SGBD sans que cela pose problème.

Vous pouvez voir ci-dessous le modèle entité/association correspondant à la base de données. Celui-ci est détaillé dans la suite de la page.
![modeleEA](https://github.com/Schrodin-dev/Unispace/assets/58651523/51bdc2a3-659d-48b8-b894-20494539b000)

Classes et comptes
---
Commençons par nous intéresser au système de classes et de comptes.
![système des classes et utilisateurs](https://github.com/Schrodin-dev/Unispace/assets/58651523/f9a24828-2735-46f1-8a2e-9986318a399e)
Si on se réfère au fonctionnement du BUT, une classe est définie par 2 choses : son année d'étude (BUT1, BUT2 ou BUT3) et son parcours, c'est à dire la coloration choisie pour la formation. Ceci est vrai en particulier pour les BUT2 et BUT3, puisque le BUT1 se veut généraliste. On considère donc un parcours fictif qui correspond à la première année.

> Par exemple, on a la classe de nom "Q2" avec `anneeUniv` valant 2 pour BUT2 et dont le `nomParcours` vaut "RACDV" pour le parcours "Réalisations d'applications : conception, développement, validation".
<br/>

Il est possible qu'une même classe soit divisée en groupes plus petits. Par exemple pour réaliser certains travaux dirigés, ou pour des groupes de langues. Dans ce cas, on peut définir plusieurs groupes qui sont reliés à notre classe. Chaque groupe a ainsi un lien iCal, donc un lien d'emploi du temps différent.
> Si l'on reprend l'exemple précédent, on peut imaginer que la classe Q2 ait 2 groupes d'anglais. l'un a anglais à 8h le lundi matin, et l'autre a anglais à 10h le lundi matin (chanceux). On pourrait donc nommer nos groupes "Q2a" et "Q2b", rattachés à la classe Q2.

Dans le cas où la classe n'est pas divisée en plusieurs groupes, alors on ne crée qu'un seul groupe.

Enfin, les différents utilisateurs sont inscrits dans un unique groupe.

Contenu des cours et travail à faire
---
(todo)
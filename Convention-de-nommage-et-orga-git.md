Les branches commencent dans la majorité des cas par> 
* feature-client/"description"
* feature-server/"description"
* bugfix-client/"description"
* bugfix-server/"description" <br><br>
1 - Se déplacer sur la branche develop (`git checkout develop`) <br>
2 - Créer et se déplacer sur une nouvelle branche (`git checkout -b <nom_de_la_branche>`)<br>
3 - Une fois les modifs effectué et le travail terminé<br>
-> `git add .` puis `git commit -m "<nom_du_commit>"` puis `git push`<br>
4-  Faire une Pull Request sur GitHub pour pouvoir merge la branche sur develop (modifié) <br>

Le type du commit décrit l’origine du changement. Il peut prendre différentes valeurs :

* feat: Ajout d’une nouvelle fonctionnalité;
* fix: Correction d’un bug;
* build: Changement lié au système de build ou qui concerne les dépendances (npm, grunt, gulp, webpack, etc.).
* ci: Changement concernant le système d’intégration et de déploiement continu (Jenkins, Travis, Ansible, gitlabCI, etc.)
* docs: Ajout ou modification de documentation (README, JSdoc, etc.);
* perf: Amélioration des performances;
* refactor: Modification n’ajoutant pas de fonctionnalités ni de correction de bug (renommage d’une variable, suppression de code redondant, simplification du code, etc.);
* style: Changement lié au style du code (indentation, point virgule, etc.);
* test: Ajout ou modification de tests;
* revert: Annulation d’un précédent commit;
* chore: Toute autre modification (mise à jour de version par exemple).

Pour chacun des types, vous pouvez également utiliser un système d’emoji comme [gitmoji](https://gitmoji.carloscuesta.me/).

Le scope
Cet élément facultatif indique simplement le contexte du commit. Il s’agit des composants de notre projet, voici une liste non exhaustive :

* controller;
* route;
* view;
* config;
* service;
* etc.

Le sujet
Le sujet décrit succinctement la modification. Certaines règles doivent être respectées :

* Le sujet doit faire moins de 50 caractères;
* Les verbes doivent être à l’impératif (add, update, change, remove, etc.);
* La première lettre ne doit pas être en majuscule;
* Le sujet ne doit pas se terminer par un point.
# Prerequisites
* [Yarn](https://yarnpkg.com/lang/en/docs/install/)
* [Docker](https://docs.docker.com/install/)
* [Docker compose (for development only)](https://docs.docker.com/compose/install/)
* [NYC](https://istanbul.js.org/)

# Setup
* Go to the project dir : `cd nozomiBot`
* Copy `.env.dist` to `.env` : `cp .env.dist .env`
* Configure `.env` : `vim .env`
* Set the rights to `var` (`1000` is the user `node` in the node container) : `setfacl -dR -m u:$(id -u):rwX -m u:1000:rwX var`
* Install the dependencies : `docker run -it --rm -u $(id -u):$(id -g) -v "$PWD":/app -w /app node:8-alpine yarn install`
* Launch Docker containers :
    * development env : `docker-compose -f docker-compose.dev.yml up -d`
* Use `docker container attach <containerid>` to put commands from the console. [See the official documentation](https://docs.docker.com/engine/reference/commandline/attach/#parent-command).

## Run Tests
You will need nyc installed globally to check code coverage
* `$ yarn global add nyc`
To run the linter
* `$ docker-compose exec node yarn lint`
To run tests
* `$ docker-compose exec node yarn test`
To send code coverage report to coveralls service.
* `$ docker-compose exec node yarn coveralls`

# Project Workflow
## Initialisation d'un projet
* Commencer par cloner le projet `git clone <urlDuProjet>`
* Créer sa branche si besoin à partir de develop `git checkout -b "myFeature" "dev"`

## Travailler sur une branch
* On récupère les changements sur le repo distant `git fetch --all`
* On verifie qu'on travail sur la bonne branch `git branch`
* Si besoin on se replace sur la bonne branch `git checkout <maFeature>`
* On importe les modifications depuis le repo distant vers notre local `git pull --rebase` Le "rebase" indique qu'on importe l'historique ce qui évitera de devoir refaire un commit.
* On ajoute les fichiers modifié en staging pour un future commit `git add <leNomDuFichier>` ou on ajoute tous `git add .`
* On effectue un commit en suivant la convention suivante `git commit -am <monMessageDeCommit>` "am" ajoutera automatiquement les non staged modified files aux commit et "m" permet d'ajouter le message sans passer par VIM
  * `[<Numero du Ticket ou Nom de la feature>] <WIP FIX DOC FEATURE TEST CONFIG> : [nomDuWebService] Un titre qui résume le travail effectué`
    * Le numéro de Ticket vient des Issues Github et la Feature généralement du tableau du projet Github.
    * WIP pour Workin Progress (quand vous voulez sauvegarder sur le distant une modification pas encore finis) / FIX quand vous avez corrigé quelque chose / DOC quand vous avez éditez de la documentation intégré au projet / FEATURE quand il sagit d'une évolution / TEST Quand vous avez fait de la rédaction de testes / CONFIG quand il sagit de fichiers de parametrages du projet.
    * nomDuWebService : Correspond au webservice sur lequel vous travaillez ex : Twitch, Standard, Discord ...
  * Le titre doit être explicite mais si vous embarquer des modifications variés (pour plusieurs tickets ou plusieurs features par exemple, vous pouvez ajouter plusieurs tags séparé par une virgule.
  * Faites une liste à puce dans le message de commit pour detailler les impactes de vos devs.
* Avant d'envoyer vos modifications sur la branche distantes : On lance toujours les testes :
  * `yarn lint` va verifier le respect de conventions de codage du projet.
  * `yarn test` va executer les testes. Si vous avez des erreures, vous devez les corriger et relancer les testes et commit à nouveau avant de push.
* Pour finir on envois nos modifications sur le repo distant `git push`
* Jetez un oeil dans le salon Notification du Discord. Attendez de voir si Travis valide votre push ou non.
* Toujours verifié que tout est en ordre `git status`

## Envoyer ses modifications sur la branch develop
Generalement une fois un dev finis on va vouloier reporter ses modifications sur la branch develop pour que tous les autres contributeurs prennent en compte vos devs.

### Gérer le Rebase
Il faut commencer par importer les modifications depuis la branch sur laquelle on souhaite reporter nos modifications. L'idée ici est de gérer les potentiels conflicts sur notre propre branche pour pouvoir reussir facilement l'envois (merge) des modifications sur la branche commune ici develop).
* On verifie qu'on est bien placé sur notre branch qui contient les modifications `git branch` si ce n'est pas le cas on switch sur la bonne branch `git checkout <laBonneBranche>`
* On va rebase les modifications depuis la branche receveuse `git rebase -i <branche receveuse>`
  * Un fichier s'ouvrira dans VIM et vous proposera de selectionner une liste de commits. Laissez "pick" devant les commits utiles et remplacez par "s" ou "squash" devant les commit qui n'ont pas besoin de rester dans l'historique. Typiquement des WIP, des FIX suite a une erreur sur les testes ou un rejet de travis par exemple.
  * Vous aurez peut être des conflits de merge à gérer si vous faites beaucoup de squash.
  * N'oubliez pas de lancer les testes à chaques étapes `yarn lint` et `yarn test`
  * Enregistrez le fichier et verifiez l'etat du rebase `git status` vous deverez peut être faire `git rebase --continue`
* Une fois le rebase finis, on envois les modifications sur le repo distant `git push`
* On attend le rapport de Travis sur le Discord. Si il valide vous pouvez passer à l'etape suivant.

### Le merge
Maintenant que votre branch est à jours avec les modifications de develop il est temps d'envoyer vos modifications vers develop.
* On passe sur la branch de destination `git checkout <branchDeDestination>`
* On récupère les modifications de cette branch `git pull`
* On verifie qu'on est à jours `git status`
* Si tout est bon on va effectuer un merge en mode squash. L'objectif est que dans l'historique de la branche receveuse on ai un seul gros commit correspondant à une feature plutôt que plein de petits commits. Le parametre Squash va fusionner tous les commits. `git merge --squash <votreBranch>`.
TODO: Finir la procédure, je suis pas trop sur des cas possibles.
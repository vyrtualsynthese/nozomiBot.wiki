# Prerequisites
* [Yarn](https://yarnpkg.com/lang/en/docs/install/)
* [Docker](https://docs.docker.com/install/)
* [Docker compose (for development only)](https://docs.docker.com/compose/install/)

# Setup
* Go to the project dir : `cd nozomiBot`
* `make install`
* Configure `.env`
* Launch Docker containers :
    * development env : `docker-compose -f docker-compose.dev.yml up -d`
    * you may need to remove the line `ports:
            - 127.0.0.1:8080:3000` in docker-compose.dev.yml if you have not configured you NAT ports to run the webhook server.
* Use `docker container attach <containerid>` to put commands from the console. [See the official documentation](https://docs.docker.com/engine/reference/commandline/attach/#parent-command).

## Run Tests
### On Linux systems
To run the linter
* `$ make lint`
To run tests
* `$ make tests`

### On Windows Systems
You will need Yarn installed
To run the linter
* `$ yarnlint`
To run tests
* `$ yarn test`

# Project Workflow
## Initialisation d'un projet
* Commencer par cloner le projet `git clone <urlDuProjet>`
* Créer sa branche si besoin à partir de develop `git checkout -b "myFeature" "dev"`

## Working on a task
* We use [a Kanban in Github projects Tool to list tasks](https://github.com/vyrtualsynthese/nozomiBot/projects/1)
* Backlog is taskes planned for future Sprints, Todo is planned for the actual sprint, in progress is currently taken by a contributor, done is current sprint done tasks.
* When you want to take a task you can put your github username with a @ on the first line.

## Travailler sur une branche
* On récupère les changements sur le repo distant `git fetch --all`
* On verifie qu'on travail sur la bonne branch `git branch`
* Si besoin on se replace sur la bonne branch `git checkout <maFeature>`
* On importe les modifications depuis le repo distant vers notre local `git pull --rebase` Le "rebase" indique qu'on importe l'historique ce qui évitera de devoir refaire un commit.
* On ajoute les fichiers modifié en staging pour un future commit `git add <leNomDuFichier>` ou on ajoute tous `git add .`
* On effectue un commit en suivant la convention suivante `git commit -am <monMessageDeCommit>` "am" ajoutera automatiquement les non staged modified files aux commit et "m" permet d'ajouter le message sans passer par VIM
  * `<WIP FIX DOC FEATURE TEST CONFIG> : [nomDuWebService] Un titre qui résume le travail effectué`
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
* On va rebase les modifications depuis la branche receveuse `git rebase -i origin/<branche receveuse>`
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
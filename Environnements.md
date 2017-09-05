# Développement
## IDE & Editor Pré-Requis
- Un IDE (ici PHP Storm), configuré pour la version PHP 5.6
- Indentation et formatage aux normes PSR 1-2 (Raccourcis permettant un reformatage est un plus)
- Intégration de git à l'IDE (History, Commits, Couleurs Affichage des fichiers [nouveaux|modifiés|stagged|supprimés])
- Support de PHP Unit
- Plugin SonarLint (Version IDE de SonarQube)
- Support de Docker dans l'IDE (facultatif)

## Configuration serveur

### Généralités
- Niveau d'erreur à E_ALL
- Version PHP > 5.6
- Extension CURL activée

### Docker
- Installation de [Docker for Mac](https://docs.docker.com/docker-for-mac/)
- Création ou complétion du fichier dans /Users/nicolasquillet/workspace/docker-compose.yml

**Exemple:**

	testing:
	 image: comicrelief/php7-slim:latest
	 volumes:
	   - /Users/nicolasquillet/workspace/dev/testing:/var/www/html
	 ports:
	   - "9001:80"
	 environment:
	   APPLICATION_ENV: local

	slim-example-mysql:
	 image: mysql:5
	 ports:
	   - "3306:3306"
	 environment:
	   MYSQL_ROOT_PASSWORD: mypassword
	   MYSQL_DATABASE: slim-example

- docker-compose up -d [nom-du-container-créer] (paramètre facultatif, si non fourni, lance tous les containers décris dans le fichier de configuration) 

Le projet est ensuite accessible via : http://localhost:9001
Eventuel axe d'amélioration: Ajouter au hosts un domain local de développement de type http://testing.lan

### Git & Github
#### Github
- Création d'un repository vierge sur github.com

![](http://i66.tinypic.com/1zdc9g.png)

#### Git
- Dans le dossier de travail du développeur (au choix, ici : /Users/nicolasquillet/workspace/), créer un dossier avec le nom du projet:

- Créer un fichier README.md, ou transférer le projet existant dans ce dossier
- `git init`
- `git add -A` (va ajouter au stage tous les fichiers du projet)
- `git commit -m "first commit"`
- Ajout du dépôt distant Github : `git remote add origin git@github.com:nquillet/testing2.git`
- `git push -u origin master`

Création d'une branche développement : 
- `git branch dev`
- `git checkout dev`
- `git push origin dev` (Push de la branche au dépot distant Github)
 
#### Définition du Git Flow
Afin de pouvoir travailler à plusieurs avec Git il faut avoir la même manière de travailler pour tous et suivre un cheminement précis pour tout correctif ou évolution.
Le workflow le plus adapté pour le travail collaboratif est le GitFlow, il est basé sur toute une gamme de branches, qui permet de ne pas gêner le travail d'un autre collaborateur et d'améliorer le merging et le suivi des branches, en voici un exemple:

![](http://nvie.com/img/git-model@2x.png)

[En savoir + sur GitFlow](http://nvie.com/posts/a-successful-git-branching-model/)

# Intégration

# Validation

# Production

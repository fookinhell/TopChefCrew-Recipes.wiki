# Instructions pour contribuer

**Lisez bien tout le document, sauf la partie "Contribuer avec Git en ligne de commandes" si vous passez par le site Github, ou inversement**

Inscrivez-vous sur Github, puis "Forkez" le projet, en cliquant sur le bouton "Fork" (qui se situe vers haut, à droite).
Vous avez maintenant votre version du projet ! Vous avez le choix de faire vos contributions directement dans Github, ou via un invite de commandes.

## Règles d'écriture

Les fichiers doivent suivre les règles du format Markdown, à retrouver sur [ce lien (règles + exemples)](https://github.com/adam-p/markdown-here/wiki/Markdown-Here-Cheatsheet). 
Nommez vos fichiers de recettes en minuscule, chaque mot espacé par un tiret (ex : pates-carbo.md).
Les fichiers Markdown (.md) peuvent être modifiés avec votre bloc-notes favori ;)

_NB : un bon alignement dans les tableaux n'est pas obligatoire, tant que les lignes et les nouvelles casent commencent par un caractère " | "_

## Contribuer avec Github

Vous pouvez utiliser les boutons "Create new file" pour créer directement un fichier, "Upload files" pour ajouter vos fichiers.
En cliquant sur un fichier, vous avez une icone avec un crayon pour pouvoir l'éditer directement depuis le site.
On vous forcera systématiquement à commit la modification en mettant un commentaire.

Vous pouvez donc, au choix : 
* aller dans le sous-dossier de votre choix, puis cliquer sur "Create new file". Renommer le fichier "nom-de-la-recette.md". [Ouvrir ce lien dans un nouvel onglet](https://github.com/fookinhell/TopChefCrew-Recipes/raw/master/template.md), copiez le contenu, et collez-le dans votre nouveau fichier.
* [Télécharger ce fichier](https://github.com/fookinhell/TopChefCrew-Recipes/raw/master/template.md) (clic droit/appui long sur le lien, enregister sous ou changer le nom pour `"nom-recette.md"`), le modifier selon les règles proposées plus haut, puis aller dans le bon sous-dossier, et uploader le fichier avec le bouton "Upload files".

*Instructions pour les photos en bas de document !*

## Contribuer avec Git en ligne de commandes

### Install Git

Open a command shell and run the following command to check if Git is already installed in your computer:

```
git --version
```

If you have Git installed, the output will be:

```
git version X.Y.Z
```

If your computer doesn’t recognize git as a command, you’ll need to [install Git](https://docs.gitlab.com/ee/topics/git/how_to_install_git/index.html). After that, run git --version again to verify whether it was correctly installed.

### Configure Git

To start using Git from your computer, you’ll need to enter your credentials (user name and email) to identify you as the author of your work. The user name and email should match the ones you’re using on GitLab.

In your shell, add your user name:

```
git config --global user.name "your_username"
```

And your email address:

```
git config --global user.email "your_email_address@example.com"
```

To check the configuration, run:

```
git config --global --list
```

The --global option tells Git to always use this information for anything you do on your system. If you omit --global or use --local, the configuration will be applied only to the current repository.

### Modifier le projet depuis chez vous

"Clonez" votre fork à l'endroit de votre choix : 

```
cd /path/to/project
git clone https://github.com/USERNAME/REPOSITORY.git
```

_Vous pouvez récupérer le lien à cloner en cliquant sur "Clone or download" (bouton vert) sur la page Github de votre fork_

**A faire une fois** : ajouter le dépôt d'origine comme dépôt distant sur lequel récupéré les modifications fusionnées
```
git remote add upstream https://github.com/fookinhell/TopChefCrew-Recipes.git
```

**A faire avant d'effectuer des modifications**
```
# fetch all changes from the upstream repository
git fetch upstream

# switch to the master branch of your fork (il me semble que c'est pas nécessaire si vous n'avez pas changé de branche, mais on ne sait jamais)
git checkout master

# merge changes from the upstream repository into your fork
git merge upstream/master
```

Une fois vos modifications faites, vous devez les commit : 

```
git commit -m "décrire votre modif ici"
```

Puis, les "push" sur votre fork : 

```
git push
```

## Pour les photos

Ajouter la photo dans /dossier-catégorie/photos (ex : pour des pates carbo, on serait dans /plats/photos)

Le nom du fichier doit être "nom_de_la_recette.png" ou "nom_de_la_recette.jpg". Modifier ensuite le .md de la recette, et remplacer le nom du fichier dans la ligne suivante : 
```
![photo](photos/<nom_de_la_recette.jpg ou nom_de_la_recette.png>)
```

Dans notre exemple, on changerait cette ligne dans le fichier /plats/pates-carbo.md par
```
![photo](photos/pates_carbo.png)
```

## Envoyez vos modifications au dépôt d'origine ("pull request")

Sur la page Github de votre fork, vous devez voir un bouton "Pull request". Ecrivez un commentaire si besoin, puis valider la demande. Je dois ensuite la vérifier, peut-être vous suggérer des modifs, avant de pouvoir la "merge" au dépôt d'origine 😄 

___

instructions tirées de [ce site](https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html) et [ce site](https://reflectoring.io/github-fork-and-pull/)
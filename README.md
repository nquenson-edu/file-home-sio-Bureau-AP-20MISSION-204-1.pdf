Mission 6 – Gestion de versions avec Git et GitHub
Aéroport de Valmont – BTS SIO1

Auteur : À compléter
Classe : BTS SIO1
Mission : Gestion de versions et documentation avec Git, GitHub et Markdown
Date : À compléter
Table des matières

    Présentation du contexte
    Objectifs de la mission
    Présentation de Git et GitHub
    Les principales commandes Git
    Présentation du Markdown
    Installation et configuration de Git
    Sécurisation du compte GitHub
    Configuration des clés SSH
    Signature des commits
    Création du dépôt GitHub
    Rédaction du fichier README.md
    Gestion des versions et des commits
    Synchronisation avec GitHub
    Sécurité et confidentialité
    Recette de validation
    Conclusion

1. Présentation du contexte

À la suite de la Mission 5, les comptes rendus étaient échangés sous forme de fichiers texte par messagerie.

Cette méthode présentait plusieurs problèmes :

    Plusieurs versions des documents circulaient.
    Il était difficile de connaître l'auteur des modifications.
    Aucun historique précis des modifications n'était disponible.
    Le partage et le suivi des documents étaient compliqués.

La Direction des Systèmes d'Information (DSI) souhaite donc mettre en place une solution permettant de centraliser les documents et de suivre leurs modifications.

La solution proposée repose sur Git, GitHub et Markdown.
2. Objectifs de la mission

Les objectifs de cette mission sont :

    Installer et configurer Git.
    Créer et sécuriser un compte GitHub.
    Comprendre le fonctionnement de Git et GitHub.
    Configurer une connexion sécurisée par clé SSH.
    Signer les commits pour garantir l'identité de leur auteur.
    Créer un dépôt distant sur GitHub.
    Rédiger un compte rendu au format Markdown.
    Envoyer les modifications sur GitHub.
    Récupérer les modifications réalisées depuis GitHub.
    Vérifier l'historique des versions.

3. Présentation de Git et GitHub
3.1 Git

Git est un logiciel de gestion de versions. Il permet de suivre les modifications effectuées sur les fichiers d'un projet.

Il permet notamment :

    D'enregistrer les modifications.
    De retrouver les anciennes versions.
    De connaître l'auteur des modifications.
    De travailler à plusieurs sur un même projet.

3.2 GitHub

GitHub est une plateforme en ligne qui permet d'héberger des dépôts Git.

Elle permet :

    De sauvegarder les projets en ligne.
    De partager des fichiers.
    De travailler en équipe.
    De consulter l'historique des modifications.
    De gérer les droits d'accès aux projets.

3.3 Différence entre Git et GitHub
Git	GitHub
Logiciel de gestion de versions	Plateforme d'hébergement
Fonctionne sur un ordinateur	Fonctionne en ligne
Enregistre les commits	Héberge les dépôts
Gère l'historique	Facilite le travail collaboratif
4. Les principales commandes Git

Voici les principales commandes utilisées pendant la mission.
Commande	Fonction
git init	Initialiser un dépôt Git
git clone	Copier un dépôt distant
git status	Vérifier l'état du dépôt
git add .	Ajouter les fichiers modifiés
git commit	Enregistrer les modifications
git push	Envoyer les modifications sur GitHub
git pull	Récupérer les modifications distantes
git log	Consulter l'historique
git branch	Afficher ou gérer les branches
git remote -v	Afficher les dépôts distants
git diff	Afficher les différences
git config	Configurer Git
4.1 Le fichier .gitignore

Le fichier .gitignore permet d'indiquer à Git quels fichiers ou dossiers ne doivent pas être suivis.

Exemple :
gitignore

# Fichiers temporaires
*.tmp
*.log

# Fichiers système
.DS_Store
Thumbs.db

# Dossiers de dépendances
node_modules/

Il permet d'éviter d'ajouter certains fichiers inutiles ou sensibles au dépôt.
5. Présentation du Markdown

Markdown est un langage de balisage léger permettant de mettre en forme du texte simplement.

Il est notamment utilisé pour rédiger les fichiers README.md sur GitHub.
5.1 Les titres
markdown

# Titre principal
## Sous-titre
### Petit titre

5.2 Le texte en gras et en italique
markdown

**Texte en gras**

*Texte en italique*

5.3 Les listes

Liste à puces :
markdown

- Git
- GitHub
- Markdown

Liste numérotée :
markdown

1. Installer Git
2. Configurer Git
3. Créer un dépôt

5.4 Les liens
markdown

[Site officiel de GitHub](https://github.com)

5.5 Les images
markdown

![Description de l'image](images/capture.png)

5.6 Les blocs de code
markdown

```bash
git status
git add .
git commit -m "Ajouter le README"


## 5.7 Les tableaux

```markdown
| Commande | Fonction |
|---|---|
| git add | Ajouter des fichiers |
| git commit | Enregistrer |
| git push | Envoyer |

6. Installation et configuration de Git

Git a été installé sur le poste de travail afin de pouvoir gérer les versions du projet depuis le terminal.

Après l'installation, il faut configurer son identité.

Commandes utilisées :
bash

git config --global user.name "Mon Nom"
git config --global user.email "mon-adresse@example.com"

Pour vérifier la configuration :
bash

git config --list

Le nom et l'adresse e-mail doivent correspondre à l'identité utilisée sur GitHub.
7. Sécurisation du compte GitHub

Le compte GitHub doit être protégé par une double authentification (2FA).

Cette protection ajoute une deuxième vérification lors de la connexion.

Elle permet de renforcer la sécurité du compte même si le mot de passe est compromis.

La double authentification peut notamment être réalisée avec une application d'authentification.
8. Configuration des clés SSH
8.1 Principe de SSH

SSH permet d'établir une connexion sécurisée entre l'ordinateur et GitHub.

Il repose sur deux clés :

    La clé privée : elle reste sur l'ordinateur et ne doit jamais être partagée.
    La clé publique : elle peut être ajoutée dans les paramètres GitHub.

8.2 Génération d'une paire de clés

Commande utilisée :
bash

ssh-keygen -t ed25519 -C "mon-adresse@example.com"

Une phrase de passe est demandée afin de protéger la clé privée.

Les clés sont généralement enregistrées dans le dossier :
text

~/.ssh/

Les deux fichiers créés sont :

    id_ed25519 : clé privée.
    id_ed25519.pub : clé publique.

8.3 Ajouter la clé publique sur GitHub

Il faut copier uniquement la clé publique et l'ajouter dans :

GitHub → Settings → SSH and GPG keys → New SSH key.
8.4 Tester la connexion SSH

Commande :
bash

ssh -T git@github.com

Si la connexion fonctionne, GitHub affiche un message de bienvenue indiquant le nom d'utilisateur.
9. Signature des commits

La signature des commits permet de vérifier l'identité de l'auteur des modifications.

Il existe une différence entre l'authentification et la signature :
Authentification SSH	Signature SSH
Permet de se connecter à GitHub	Permet de vérifier l'auteur d'un commit
Autorise l'accès au dépôt	Garantit l'intégrité et l'origine du commit
Utilise une clé d'authentification	Utilise une clé de signature

Pour configurer la signature SSH :
bash

git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true

Il faut également ajouter la clé publique dans GitHub en tant que clé de signature.

Les commits signés et reconnus par GitHub affichent le badge Verified.
10. Création du dépôt GitHub

Un nouveau dépôt a été créé sur GitHub afin d'héberger le compte rendu de la mission.

Exemple de nom :
text

valmont-mission5

10.1 Choix de la visibilité

Le dépôt peut être public ou privé.
Public	Privé
Accessible à tous	Accessible uniquement aux personnes autorisées
Facilite le partage	Renforce la confidentialité
Adapté aux projets partageables	Adapté aux documents internes

Le choix doit être effectué en fonction de la confidentialité des documents.

Dans le cadre de cette mission, un dépôt privé est préférable si le compte rendu contient des informations internes ou personnelles.
10.2 Connexion du dépôt distant

Le dépôt est relié à l'ordinateur grâce à son adresse SSH.

Exemple :
bash

git clone git@github.com:UTILISATEUR/valmont-mission5.git

11. Rédaction du fichier README.md

Le fichier README.md est placé à la racine du dépôt.

Il contient la documentation du projet et présente les informations importantes de la mission.

Il utilise les différentes fonctionnalités du Markdown :

    Titres hiérarchisés.
    Paragraphes.
    Listes.
    Tableaux.
    Liens.
    Images.
    Blocs de code.

Une image peut être enregistrée dans un dossier images puis intégrée avec un chemin relatif.

Exemple d'organisation du dépôt :
text

valmont-mission5/
│
├── README.md
├── .gitignore
│
└── images/
    └── capture.png

Pour afficher l'image :
markdown

![Capture du projet](images/capture.png)

12. Gestion des versions et des commits

Le travail est enregistré progressivement avec des commits.

Avant chaque commit, il faut vérifier l'état du dépôt.
bash

git status

Ajouter les fichiers :
bash

git add .

Créer un commit :
bash

git commit -S -m "Ajouter la présentation du projet"

Envoyer les modifications sur GitHub :
bash

git push

12.1 Exemples de messages de commit
Commit	Description
Ajouter la présentation du projet	Création de l'introduction
Ajouter la table des matières	Création des liens internes
Décrire les commandes Git	Documentation des commandes
Ajouter les captures d'écran	Ajout des illustrations
Compléter la recette de validation	Ajout des tests

Chaque message commence par un verbe à l'infinitif et ne dépasse pas 50 caractères.
13. Synchronisation avec GitHub

Après avoir effectué une modification directement depuis l'interface web de GitHub, il faut récupérer cette modification sur l'ordinateur.

Commande :
bash

git pull

Cette commande permet de récupérer les modifications du dépôt distant et de les intégrer dans le dépôt local.

Pour consulter l'historique :
bash

git log --oneline

Pour vérifier que le dépôt est synchronisé :
bash

git status

14. Sécurité et confidentialité

La sécurité des informations est essentielle.

Les règles suivantes doivent être respectées :

    Ne jamais publier une clé privée SSH.
    Ne jamais publier un mot de passe.
    Ne pas enregistrer de données personnelles dans un dépôt public.
    Protéger le compte GitHub avec la double authentification.
    Utiliser une phrase de passe pour protéger la clé privée.
    Vérifier la visibilité du dépôt.
    Signer les commits.
    Utiliser une connexion SSH pour accéder au dépôt distant.

Le fichier .gitignore permet également d'exclure certains fichiers du suivi Git, mais il ne supprime pas les secrets déjà enregistrés dans l'historique.
15. Recette de validation

Les tests suivants permettent de vérifier que la configuration fonctionne correctement.
Test	Vérification	Résultat
Test 1	Identité Git correctement configurée	À compléter
Test 2	Connexion SSH fonctionnelle	À compléter
Test 3	Commits signés et vérifiés	À compléter
Test 4	README correctement affiché sur GitHub	À compléter
Test 5	Synchronisation locale et distante	À compléter
Test 6	Clonage du dépôt par SSH	À compléter
Test 7	Absence de secrets et de données personnelles	À compléter
15.1 Commandes de vérification

Vérifier l'identité :
bash

git config --list

Tester SSH :
bash

ssh -T git@github.com

Vérifier l'adresse du dépôt distant :
bash

git remote -v

Vérifier les commits :
bash

git log --show-signature

Vérifier l'état du dépôt :
bash

git status

16. Conclusion

Cette mission m'a permis de découvrir et de mettre en pratique les outils Git, GitHub et Markdown.

J'ai appris à créer un dépôt, à gérer les différentes versions d'un projet et à envoyer mes modifications sur GitHub.

J'ai également découvert l'importance de la sécurité grâce à l'utilisation des clés SSH, de la double authentification et de la signature des commits.

Enfin, la rédaction du fichier README.md m'a permis de comprendre comment documenter un projet de manière claire et organisée.

Git et GitHub constituent donc des outils essentiels pour travailler en équipe, assurer le suivi des modifications et sécuriser les projets informatiques.

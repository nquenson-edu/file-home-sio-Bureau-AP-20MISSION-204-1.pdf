# Mission 6 – Gestion de versions avec Git et GitHub
## Aéroport de Valmont – BTS SIO1

**Auteur :** À compléter  
**Classe :** BTS SIO1  
**Date :** À compléter

---

# Table des matières

1. [Présentation du contexte](#1-présentation-du-contexte)
2. [Objectifs de la mission](#2-objectifs-de-la-mission)
3. [Git et GitHub](#3-git-et-github)
4. [Les commandes Git](#4-les-commandes-git)
5. [Le langage Markdown](#5-le-langage-markdown)
6. [Installation et configuration de Git](#6-installation-et-configuration-de-git)
7. [Sécurisation du compte GitHub](#7-sécurisation-du-compte-github)
8. [Configuration SSH](#8-configuration-ssh)
9. [Signature des commits](#9-signature-des-commits)
10. [Création du dépôt GitHub](#10-création-du-dépôt-github)
11. [Rédaction du README](#11-rédaction-du-readme)
12. [Gestion des versions](#12-gestion-des-versions)
13. [Synchronisation avec GitHub](#13-synchronisation-avec-github)
14. [Sécurité et confidentialité](#14-sécurité-et-confidentialité)
15. [Recette de validation](#15-recette-de-validation)
16. [Conclusion](#16-conclusion)

---

# 1. Présentation du contexte

À la suite de la Mission 5, les comptes rendus étaient échangés sous forme de fichiers texte par messagerie.

Cette méthode présentait plusieurs problèmes :

- Plusieurs versions des documents circulaient.
- Il était difficile de connaître l'auteur des modifications.
- Aucun historique précis des modifications n'était disponible.
- Le partage des documents était compliqué.

La Direction des Systèmes d'Information (DSI) souhaite donc mettre en place une solution permettant de centraliser les documents et de suivre leurs modifications.

La solution proposée repose sur Git, GitHub et Markdown.

# 2. Objectifs de la mission

Les objectifs de cette mission sont :

- Installer et configurer Git.
- Créer et sécuriser un compte GitHub.
- Comprendre le fonctionnement de Git et GitHub.
- Configurer une connexion sécurisée par clé SSH.
- Signer les commits.
- Créer un dépôt distant sur GitHub.
- Rédiger un compte rendu au format Markdown.
- Envoyer les modifications sur GitHub.
- Récupérer les modifications réalisées depuis GitHub.

# 3. Git et GitHub

## 3.1 Git

Git est un logiciel de gestion de versions. Il permet de suivre les modifications effectuées sur les fichiers d'un projet.

Il permet notamment :

- D'enregistrer les modifications.
- De retrouver les anciennes versions.
- De connaître l'auteur des modifications.
- De travailler à plusieurs sur un projet.

## 3.2 GitHub

GitHub est une plateforme en ligne permettant d'héberger des dépôts Git.

Elle permet :

- De sauvegarder les projets en ligne.
- De partager des fichiers.
- De travailler en équipe.
- De consulter l'historique des modifications.
- De gérer les droits d'accès.

## 3.3 Différence entre Git et GitHub

| Git | GitHub |
|---|---|
| Logiciel de gestion de versions | Plateforme d'hébergement |
| Fonctionne sur un ordinateur | Fonctionne en ligne |
| Enregistre les commits | Héberge les dépôts |
| Gère l'historique | Facilite le travail collaboratif |

# 4. Les commandes Git

| Commande | Fonction |
|---|---|
| `git init` | Initialiser un dépôt |
| `git clone` | Copier un dépôt distant |
| `git status` | Vérifier l'état du dépôt |
| `git add .` | Ajouter les fichiers modifiés |
| `git commit` | Enregistrer les modifications |
| `git push` | Envoyer les modifications sur GitHub |
| `git pull` | Récupérer les modifications |
| `git log` | Consulter l'historique |
| `git branch` | Gérer les branches |
| `git remote -v` | Afficher les dépôts distants |
| `git diff` | Afficher les différences |
| `git config` | Configurer Git |

## 4.1 Le fichier .gitignore

Le fichier `.gitignore` permet d'indiquer à Git quels fichiers ne doivent pas être suivis.

Exemple :

```gitignore
*.tmp
*.log
.DS_Store
Thumbs.db
node_modules/
```

# 5. Le langage Markdown

Markdown est un langage de balisage léger permettant de mettre en forme du texte simplement.

## 5.1 Les titres

```markdown
# Titre principal
## Sous-titre
### Petit titre
```

## 5.2 Le texte en gras et en italique

```markdown
**Texte en gras**

*Texte en italique*
```

## 5.3 Les listes

```markdown
- Git
- GitHub
- Markdown
```

## 5.4 Les liens

```markdown
[Site officiel de GitHub](https://github.com)
```

## 5.5 Les images

```markdown
![Description de l'image](images/capture.png)
```

## 5.6 Les blocs de code

```bash
git status
git add .
git commit -m "Ajouter le README"
```

## 5.7 Les tableaux

| Commande | Fonction |
|---|---|
| git add | Ajouter des fichiers |
| git commit | Enregistrer les modifications |
| git push | Envoyer les modifications |

# 6. Installation et configuration de Git

Git a été installé sur le poste de travail afin de gérer les versions du projet depuis le terminal.

Configuration de l'identité :

```bash
git config --global user.name "Mon Nom"
git config --global user.email "mon-adresse@example.com"
```

Vérification :

```bash
git config --list
```

# 7. Sécurisation du compte GitHub

Le compte GitHub doit être protégé par une double authentification (2FA).

Cette protection ajoute une deuxième vérification lors de la connexion.

Elle permet de renforcer la sécurité du compte même si le mot de passe est compromis.

# 8. Configuration SSH

## 8.1 Principe de SSH

SSH permet d'établir une connexion sécurisée entre l'ordinateur et GitHub.

Il repose sur deux clés :

- La clé privée : elle reste sur l'ordinateur et ne doit jamais être partagée.
- La clé publique : elle peut être ajoutée dans les paramètres GitHub.

## 8.2 Génération des clés

Commande utilisée :

```bash
ssh-keygen -t ed25519 -C "mon-adresse@example.com"
```

Une phrase de passe est demandée afin de protéger la clé privée.

Les clés sont généralement enregistrées dans :

```text
~/.ssh/
```

- `id_ed25519` : clé privée.
- `id_ed25519.pub` : clé publique.

## 8.3 Ajouter la clé publique sur GitHub

Il faut copier uniquement la clé publique et l'ajouter dans :

GitHub → Settings → SSH and GPG keys → New SSH key.

## 8.4 Tester la connexion SSH

```bash
ssh -T git@github.com
```

Si la connexion fonctionne, GitHub affiche un message de bienvenue.

# 9. Signature des commits

La signature des commits permet de vérifier l'identité de l'auteur des modifications.

Il existe une différence entre l'authentification et la signature :

| Authentification SSH | Signature SSH |
|---|---|
| Permet de se connecter à GitHub | Permet de vérifier l'auteur d'un commit |
| Autorise l'accès au dépôt | Vérifie l'origine du commit |

Configuration :

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

Il faut également ajouter la clé publique sur GitHub en tant que clé de signature.

Les commits reconnus par GitHub affichent le badge **Verified**.

# 10. Création du dépôt GitHub

Un nouveau dépôt a été créé sur GitHub afin d'héberger le compte rendu de la mission.

Exemple de nom :

```text
valmont-mission5
```

## 10.1 Choix de la visibilité

Le dépôt peut être public ou privé.

| Public | Privé |
|---|---|
| Accessible à tous | Accessible aux personnes autorisées |
| Facilite le partage | Renforce la confidentialité |
| Adapté aux projets partageables | Adapté aux documents internes |

Un dépôt privé est préférable si le compte rendu contient des informations internes ou personnelles.

## 10.2 Connexion du dépôt distant

Exemple de commande :

```bash
git clone git@github.com:UTILISATEUR/valmont-mission5.git
```

# 11. Rédaction du README

Le fichier `README.md` est placé à la racine du dépôt.

Il contient la documentation du projet et présente les informations importantes de la mission.

Organisation du dépôt :

```text
valmont-mission5/
│
├── README.md
├── .gitignore
│
└── images/
    └── capture.png
```

Pour afficher une image :

```markdown
![Capture du projet](images/capture.png)
```

# 12. Gestion des versions

Le travail est enregistré progressivement avec des commits.

Avant chaque commit, il faut vérifier l'état du dépôt :

```bash
git status
```

Ajouter les fichiers :

```bash
git add .
```

Créer un commit signé :

```bash
git commit -S -m "Ajouter la présentation du projet"
```

Envoyer les modifications :

```bash
git push
```

## 12.1 Exemples de messages de commit

| Commit | Description |
|---|---|
| Ajouter la présentation du projet | Création de l'introduction |
| Ajouter la table des matières | Création des liens internes |
| Décrire les commandes Git | Documentation des commandes |
| Ajouter les captures d'écran | Ajout des illustrations |
| Compléter la recette de validation | Ajout des tests |

Chaque message commence par un verbe à l'infinitif et ne dépasse pas 50 caractères.

# 13. Synchronisation avec GitHub

Après avoir effectué une modification directement depuis l'interface web de GitHub, il faut récupérer cette modification sur l'ordinateur.

Commande :

```bash
git pull
```

Pour consulter l'historique :

```bash
git log --oneline
```

Pour vérifier que le dépôt est synchronisé :

```bash
git status
```

# 14. Sécurité et confidentialité

La sécurité des informations est essentielle.

Les règles suivantes doivent être respectées :

- Ne jamais publier une clé privée SSH.
- Ne jamais publier un mot de passe.
- Ne pas enregistrer de données personnelles dans un dépôt public.
- Protéger le compte GitHub avec la double authentification.
- Utiliser une phrase de passe pour protéger la clé privée.
- Vérifier la visibilité du dépôt.
- Signer les commits.
- Utiliser une connexion SSH.

Le fichier `.gitignore` permet d'exclure certains fichiers du suivi Git, mais ne supprime pas les secrets déjà enregistrés dans l'historique.

# 15. Recette de validation

Les tests suivants permettent de vérifier que la configuration fonctionne correctement.

| Test | Vérification | Résultat |
|---|---|---|
| Test 1 | Identité Git correctement configurée | À compléter |
| Test 2 | Connexion SSH fonctionnelle | À compléter |
| Test 3 | Commits signés et vérifiés | À compléter |
| Test 4 | README correctement affiché sur GitHub | À compléter |
| Test 5 | Synchronisation locale et distante | À compléter |
| Test 6 | Clonage du dépôt par SSH | À compléter |
| Test 7 | Absence de secrets et données personnelles | À compléter |

## 15.1 Commandes de vérification

Vérifier l'identité :

```bash
git config --list
```

Tester SSH :

```bash
ssh -T git@github.com
```

Vérifier le dépôt distant :

```bash
git remote -v
```

Vérifier les signatures :

```bash
git log --show-signature
```

Vérifier l'état du dépôt :

```bash
git status
```

# 16. Conclusion

Cette mission m'a permis de découvrir et de mettre en pratique les outils Git, GitHub et Markdown.

J'ai appris à créer un dépôt, à gérer les différentes versions d'un projet et à envoyer mes modifications sur GitHub.

J'ai également découvert l'importance de la sécurité grâce à l'utilisation des clés SSH, de la double authentification et de la signature des commits.

Enfin, la rédaction du fichier README.md m'a permis de comprendre comment documenter un projet de manière claire et organisée.

Git et GitHub constituent donc des outils essentiels pour travailler en équipe, assurer le suivi des modifications et sécuriser les projets informatiques.

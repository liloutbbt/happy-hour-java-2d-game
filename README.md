# Happy Hour 🍸

**Jeu 2D de gestion de bar en Java / JavaFX : préparer les bonnes boissons, servir vite, et repérer les enfants qui se glissent au comptoir.**

![Java](https://img.shields.io/badge/Java-17%2B-orange) ![JavaFX](https://img.shields.io/badge/JavaFX-21-blue) ![Maven](https://img.shields.io/badge/build-Maven-C71A36) ![JUnit 5](https://img.shields.io/badge/tests-JUnit%205-25A162)

## Contexte

Projet de **programmation orientée objet** (module T-JAV-501) réalisé en **binôme** à **Epitech Marseille**, dans le cadre du **MSc Pro**, en **3 semaines** (novembre 2026).

Objectif : concevoir un jeu 2D complet en Java, avec une architecture objet propre (héritage, design patterns), des tests et une documentation.

## Le jeu

Le joueur incarne **Melvin**, barman d'un bar chic. Pendant une soirée de 5 minutes, il doit préparer et servir les boissons de clients de plus en plus nombreux et exigeants, encaisser, et expulser d'un coup de pied les clients indésirables, surtout les enfants déguisés qui se glissent au comptoir.

**But du jeu** : finir la soirée avec le meilleur score possible (chiffre d'affaires + pourboires).

### Préparer une boisson

1. Prendre le **verre** en premier (sans verre, les autres postes ne font rien).
2. Ajouter les ingrédients **dans l'ordre de la recette** : alcool, sirop, jus ou soda, glaçons, garnish.
3. Pour un cocktail : utiliser la **cuillère** (stirred) ou le **shaker** (shaken).
4. Cliquer sur le client pour le servir.

Chaque boisson est notée sur 10 (ingrédients, ordre, verre, technique). Le client paie **prix × note / 10**, plus un pourboire qui dépend de la note, de la rapidité et du type de client.

### Les clients

| Client | Particularité |
| --- | --- |
| Normal | Aucune |
| Pressé | Patience courte, bonus vitesse doublé |
| Difficile | Commande un cocktail shaken, refuse toute boisson notée moins de 8/10 |
| Généreux | Patience longue, pourboire doublé |
| Enfant | Ne doit **jamais** être servi : il faut l'expulser, sinon c'est la descente de police |

**Fin de partie** : le bar ferme au bout de 5 minutes. **Défaite** si 10 clients sont perdus ou si un enfant est servi. Le score est enregistré dans le tableau des 10 meilleurs scores.

### Contrôles

| Action | Contrôle |
| --- | --- |
| Prendre un verre, un ingrédient, la cuillère ou le shaker | Clic gauche sur le poste |
| Servir un client | Clic gauche sur le client |
| Expulser un client (coup de pied) | Clic droit sur le client |
| Livre de recettes | Icône de livre, en haut à gauche |
| Réglages | Icône d'engrenage, en haut à droite |
| Pause | Barre Espace |

Touches de démo (pour la soutenance) : **E** fait apparaître un enfant, **O** un client, **N** passe à la phase suivante, **A** saute aux 15 dernières secondes.

## Architecture

Le code suit le modèle **MVC**. Le modèle ne dépend pas de JavaFX, ce qui permet de le tester unitairement.

```
src/main/java/com/happyhour/
├── HappyHourApp.java      Point d'entrée, passage d'un écran à l'autre
├── model/                 Logique du jeu, sans JavaFX (testée)
│   ├── GameConfig.java    Toutes les valeurs d'équilibrage
│   ├── customer/          Les 5 types de clients et leur fabrique
│   │   └── state/         États d'un client : en attente, boit, parti
│   ├── drink/             Boissons, recettes, préparation et notation
│   ├── game/              La soirée (GameSession), phases, commandes
│   └── score/             Caisse et tableau des scores
├── view/                  Affichage JavaFX
│   ├── audio/             Musique et bruitages
│   ├── game/              Écran de jeu et dessin des verres
│   └── screen/            Menu, pause, réglages, bilan, scores, tutoriel
└── controller/            Clics et touches du joueur, boucle de jeu
```

### Design patterns

| Pattern | Utilisation |
| --- | --- |
| MVC | Le modèle ne dépend pas de JavaFX, la vue l'affiche, le contrôleur traduit les actions du joueur |
| State | Cycle de vie d'un client : `WaitingState`, `DrinkingState`, `LeftState` |
| Strategy | Notation des boissons : `CocktailGrading` et `BeerWineGrading` |
| Factory | Création des clients au hasard selon les proportions : `CustomerFactory` |
| Observer | Le modèle prévient l'affichage des événements : `GameListener` |

### Héritage

- `Customer` (abstraite) → `NormalCustomer`, `RushedCustomer`, `PickyCustomer`, `GenerousCustomer`, `ChildCustomer`
- `Drink` (abstraite) → `Beer`, `Wine`, `Cocktail` (abstraite) → `StirredCocktail`, `ShakenCocktail`

Les diagrammes UML (classes, états d'un client, séquence d'une commande) sont dans [`docs/uml/`](docs/uml/), et les règles complètes dans le [Game Design Document](docs/GDD-Happy-Hour.pdf).

![Vue d'ensemble des classes](docs/uml/classes-3-vue-ensemble.png)

## Technologies

- **Java 17+** (programmation orientée objet)
- **JavaFX 21** (`javafx-controls`, `javafx-media`) pour l'affichage, les animations et le son
- **Maven** pour le build
- **JUnit 5** pour les tests, **JaCoCo** pour la couverture
- **Javadoc** pour la documentation du code

## Lancer le projet

Prérequis : **Java 17 ou plus récent** et **Maven**. JavaFX est téléchargé automatiquement par Maven.

```bash
git clone https://github.com/liloutbbt/happy-hour-java-2d-game.git
cd happy-hour-java-2d-game
mvn javafx:run
```

### Tests

```bash
mvn test
```

72 tests JUnit 5 couvrent la logique du jeu (package `model`) : notation, pourboires, clients, service, fin de soirée, caisse et scores. Environ **94 % des lignes du modèle** sont couvertes (rapport JaCoCo dans `target/site/jacoco/index.html`). La vue et le contrôleur JavaFX sont vérifiés en jouant.

### Documentation

```bash
mvn javadoc:javadoc
```

Le site est généré dans `target/site/apidocs/index.html` (ou `target/reports/apidocs/index.html` selon la version du plugin).

## Équipe

| Membre | Rôle |
| --- | --- |
| **Lilou Tibbaut** ([@liloutbbt](https://github.com/liloutbbt)) | Logique du jeu (clients, moteur, boissons, score), tests, écrans de menu, documentation |
| **Ruben Bernardo Martins** ([@RubenBMartins](https://github.com/RubenBMartins)) | Visuel : direction artistique, sprites et décors, écran de jeu JavaFX, animations, effets, son et musique |

Les crédits des sons et musiques sont dans [`src/main/resources/sounds/soundCredits.md`](src/main/resources/sounds/soundCredits.md).

## Ce que j'ai réalisé

- **Tout le modèle du jeu** (`model/`) : les 5 types de clients et leurs états (State), la fabrique de clients (Factory), les boissons, les recettes, la préparation et leur notation (Strategy), la soirée et ses phases (`GameSession`), la caisse et le tableau des scores sauvegardé dans un fichier.
- **L'équilibrage**, centralisé dans `GameConfig`.
- **Les tests JUnit 5** du modèle et la mesure de couverture avec JaCoCo.
- **Le contrôleur** (clics, touches, boucle de jeu) et la communication modèle → vue (Observer, `GameListener`).
- **Les écrans** de menu, pause, réglages, tutoriel, bilan et scores, et le livre de recettes.
- **La réorganisation du code en packages MVC** et le nettoyage de l'écran de jeu, écrit à deux avec Ruben.
- **La documentation** : Javadoc de toutes les classes, Game Design Document, diagrammes UML, README.

## Ce que j'ai appris

- Concevoir une architecture objet avant de coder (UML, GDD), puis l'appliquer : héritage, classes abstraites et design patterns choisis pour un vrai besoin.
- Séparer la logique du jeu de l'affichage pour pouvoir la tester sans interface.
- Travailler à deux sur le même dépôt : branches, pull requests et résolution de conflits.
- Documenter un projet pour qu'une autre personne puisse le comprendre et le lancer.

---

## English summary

**Happy Hour** is a 2D bar-management game written in **Java 17 / JavaFX 21**, built in **3 weeks by a team of two** as an object-oriented programming project at **Epitech Marseille (MSc Pro)**. The player is a bartender who must prepare drinks in the right order, serve demanding customers fast, and kick out the children sneaking up to the bar. The code follows **MVC** and uses the **State, Strategy, Factory and Observer** patterns. The game logic is independent from JavaFX and covered by **72 JUnit 5 tests (~94 % line coverage on the model)**.

**My part:** the whole game model (customers, drinks and grading, game session, scoring), the unit tests, the controller, the menu/pause/settings/tutorial/summary/score screens, the MVC refactoring and the documentation (Javadoc, game design document, UML). **Ruben Bernardo Martins** ([@RubenBMartins](https://github.com/RubenBMartins)) did the art direction, sprites, in-game JavaFX rendering, animations, effects, sound and music.

Run it with `mvn javafx:run` (Java 17+ and Maven required) and test it with `mvn test`.

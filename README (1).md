# Baïne, la simulation

Jeu web pédagogique de sensibilisation au danger des baïnes sur la côte atlantique.
Simulation libre : le joueur nage et doit ressortir de l'eau vivant malgré le courant.
On apprend les bons réflexes en vivant la situation, pas en lisant des consignes.

Conçu par AIDEO, l'IA pour l'humain.

## Jouer

Ouvre `index.html` dans un navigateur. Tape l'écran (ou la barre Espace) pour nager
vers l'endroit visé. Tout est dans un seul fichier, aucune dépendance, aucun compte,
aucune collecte de données.

## Mettre en ligne sur GitHub Pages

1. Crée un dépôt sur GitHub et pousse ce dossier (avec `index.html` à la racine).
2. Dans le dépôt : Settings, puis Pages.
3. Source : branche `main`, dossier `/root`. Valide.
4. Au bout d'une minute, ton jeu est en ligne sur une URL du type
   `https://toncompte.github.io/nom-du-depot/`.

Tu peux ensuite brancher un nom de domaine à toi (par exemple `baine.aideo.fr`)
ou confier l'hébergement à ton cousin : le jeu n'est qu'un fichier statique.

## Régler le jeu

Tous les réglages sont regroupés en haut du script, dans l'objet `CFG`
(force du courant, coût d'un coup de nage, vitesse du souffle, presets de conditions).
Les textes affichés sont dans l'objet `STR`, pour une traduction facile.

## Prochaine étape

Remplacer le rendu actuel (dessiné en code, dans la palette validée) par les vrais
visuels peints, via Claude Code. La structure est prête à les accueillir.

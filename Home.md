## UI

Chaque interface = un exo en cours

Une interface de config des timers

## Use cases

**Déroulement de la série**

1. Après changement d’exo ou atterrissage sur l’UI, Quand on appuie sur un temps de repos pré configuré, le timer se lance
2. (pas sur) Quand le timer fini, un autre mini timer de quelques secondes se lance le temps de s’installer
3. Quand le mini timer fini, le chrono se lance pour compter le temps de la série
    1. et (bonus) les bouton +5s ou +10s ou -5s ou -10s apparaissent
4. Quand l’user appuie sur un temps de repos, le chrono se termine et on repars sur l’étape 1
5. (Bonus) Une fois le timer lancé, quand on clique sur les bouton +5s ou +10s ou -5s ou -10s, alors on modifie le timer à la volée pour augmenter ou diminuer le temps
6. (Bonus) Une fois le timer lancé, quand on

**Changement d’exo**

1. Sur l’écran d’une série d’un exo fini, Quand on appuie sur un bouton next, on change d’exo et donc d’interface avec un titre auto par défaut
2. Une fois sur une nouvelle UI d’exo, quand on appuie sur le titre, l’user peut le changer
3. Une fois près à démarrer avec le titre choisi, go to “Déroulement de la série”

**Configuration des temps de repos**

1. Sur l’écran de config des timers et une fois que l’utilisateur entre un temps en secondes, quand on valide ça l’enregistre dans la pile des timers de repos
2. Avec 8 timers enregistré, quand l’user essaie d’en ajouter alors on bloque
3. Sur l’écran de config des timers, quand l’utilisateur entre un temps en secondes pour le mini timer de transition, ça modifie la période entre la fin du timer de repos et le départ du chrono

**Enregistrement des séries**

1. Une fois le timer terminé, quand on passe à l’exo suivant, les infos de l’exo précédent s’enregistre dans l’historique
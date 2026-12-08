### Contexte du projet

Mardi 9h, sur Discord. Karim :

> #### Ce qui est à produire
> 
> « Le mois dernier, une cliente a écrit que sa fille s'était blessée dans la salle de bain. Le service client a répondu neuf jours plus tard, avec le même message que pour un petit-déjeuner froid. Le directeur de l'hôtel est furieux, et il a raison.

> #### Ce qui est à produire

> #### Ce qui est à produire
> 
> Je veux proposer une brique qui lit chaque avis et dit : c'est urgent ou pas, de quoi ça parle, qui écrit, et est-ce que le client demande de l'argent. Mais je ne la vendrai pas sans chiffres. Une urgence ratée, c'est grave. Dix fausses alertes par jour, le service client arrêtera de les lire.

> #### Ce qui est à produire

> #### Ce qui est à produire
> 
> Mettez-vous à deux et explorez. On a Olala, le petit modèle d'OVH, qui tourne en local. On parle aussi beaucoup des modèles de décision type Jev, qui répondent sans générer de texte : il en existe des versions open source, je ne sais pas lesquelles valent quelque chose. Tout doit tourner sur nos machines, et on n'entraîne rien. Ensuite, chacun me fait sa comparaison et sa recommandation. »

#### Ce qui est à produire

En binôme :

#### Ce qui est à produire

2.  Une fiche de veille (`VEILLE_JEV.md`) : modèles recensés, sources datées, critères, modèle retenu.
3.  Un notebook `01_exploration.ipynb`

En individuel :

#### Ce qui est à produire

2.  Un notebook `02_evaluation.ipynb` : métriques, comparaison, analyse des erreurs.
3.  Une recommandation d'une page pour Karim (`RECOMMANDATION.md`).

#### Tâches

##### 

Partie 1 — Synchrone, en binôme : explorer et construire (4 h)

#### Ce qui est à produire

2.  Démarrer : ouvrir le notebook, charger `avis_annotes.csv` (60 avis du flux, annotés à la main : urgence, motif, profil, demande d'argent). Lire la grille d'annotation.
3.  Mener la veille : recenser les modèles de décision de type Jev en open source. Justifiez votre choix.
4.  Installer Olala et classer : Olala ne se charge pas encore avec les outils habituels. Trouver sur sa fiche Hugging Face la version de llama.cpp qui le prend en charge, l'installer, puis, à partir de l'exemple fourni, classer les 60 avis en imposant une sortie JSON.
5.  Travailler la consigne : modifier la consigne d'Olala pour qu'il repère davantage d'urgences hautes. Garder une trace de chaque version et de son effet : combien d'urgences trouvées, combien de fausses alertes.
6.  Classer avec le modèle Jev retenu : poser les mêmes questions, sous forme d'options. Le modèle donne une probabilité par option : comment l'utiliser pour régler le compromis entre urgences ratées et fausses alertes ?
7.  Comprendre la vitesse : mesurer le temps de chaque approche et repérer ce qui le fait varier.

##### 

Partie 2 — Asynchrone, en individuel : évaluer et recommander (3 h)

#### Ce qui est à produire

2.  Choisir les métriques , avant tout calcul : pour chaque champ, quelle métrique compte le plus, et pourquoi ? Une urgence ratée et une fausse alerte ont-elles le même coût pour le service client
3.  Comparer : calculer les métriques choisies pour chaque modèle et chaque champ, avec les matrices de confusion.
4.  Analyser les erreurs ( : examiner au moins dix erreurs. Lesquelles sont communes à tous les modèles ?
5.  Recommande: une page pour Karim. Le modèle retenu par champ, ce qu'on peut promettre au service client (en chiffres), ce qu'on ne peut pas promettre.

⭐ Bonus : combiner les modèles (par exemple le modèle Jev pour tout, et Olala seulement pour les avis incertains) et mesurer le gain de temps et de qualité ; tester un autre LLM sous Ollama.

### Modalités pédagogiques

4 h en synchrone à distance (binôme), puis 3 h en asynchrone (individuel). Le brief vise C1 et C3, niveau 2 — adapter, et C4, niveau 1 — imiter.

### Modalités d'évaluation

Evaluation sur les livrables

### Critères de performance

-   1\. La veille recense plusieurs modèles avec des sources datées, et le choix est justifié par des critères adaptés au contexte (local, processeur, français, licence).
-   2\. Les versions de consigne sont tracées avec leur effet mesuré sur les urgences trouvées et les fausses alertes.
-   3\. Les temps sont mesurés, et les facteurs qui les font varier sont identifiés.
-   4\. Les métriques sont choisies avant les calculs et justifiées par le coût métier des erreurs.
-   5\. La comparaison s'appuie sur les matrices de confusion et sur une analyse des erreurs, pas sur un score global.
-   6\. La recommandation est chiffrée, distingue ce qu'on peut promettre de ce qu'on ne peut pas, et prévoit un contrôle humain.

## Livrables

4 à rendre

1.  Une fiche de veille (VEILLE\_JEV.md) : modèles recensés, sources datées, critères, modèle retenu.
2.  Le notebook d'exploration
3.  Le notebook d'évaluation
4.  La note de recommandatin
# Bonus : combiner les modèles et tester un autre LLM sous Ollama

Le brief propose deux pistes en bonus :
1. **Combiner les modèles** (par exemple Laya pour tout, et un LLM seulement pour les avis incertains) et mesurer le gain de temps et de qualité.
2. **Tester un autre LLM sous Ollama.**

Tout est dans `notebooks/03_bonus.ipynb`. Les mesures portent sur les mêmes 60 avis que le reste du projet : 10 urgences et 10 demandes d'argent, annotées par une seule personne.

## Ce qui a été mis en place

- **Ollama**, version portable (un simple dossier), dans `C:\my\dev\soft\ollama` : 2,3 Go. Olala ne se charge pas avec Ollama, donc on teste un autre modèle.
- **Qwen3 1,7 milliard de paramètres** (`qwen3:1.7b`, licence Apache 2.0), 1,3 Go. C'est un modèle qui génère du texte, comme Olala.
- L'installation et le téléchargement sont faits par le notebook, qui saute ce qui est déjà fait.
- Qwen3 a reçu la même consigne que la meilleure version d'Olala (v3), avec un format de réponse JSON imposé. Résultats dans `resultats/ollama_qwen3.csv`.

## Résultat 1 : Qwen3 sous Ollama, comparé à Olala et à Laya

| | Olala v3 | **Qwen3 (Ollama)** | Laya |
|---|---|---|---|
| Urgences trouvées (sur 10) | 7 | **10** | 3 |
| Fausses alertes sur l'urgence | 3 | 13 | 5 |
| Demandes d'argent repérées (sur 10) | 9 | 9 | 4 |
| Fausses alertes sur la demande d'argent | 17 | **2** | 4 |
| Motifs justes (sur 60) | 16 | 12 | **27** |
| Profils justes (sur 60) | 16 | 14 | **32** |
| Temps par avis | 23 s | **4 s** | 1,3 s |

- **Qwen3 trouve les 10 urgences**, mais signale 23 avis sur 60. Sur ses 13 fausses alertes, **12 sont des avis annotés « moyenne »** (des plaintes sérieuses). C'est parce qu'il ne répond **jamais « moyenne »** : il ne dit que « haute » ou « basse ». Il ne sait donc pas distinguer une plainte sérieuse d'une urgence.
- **Pour la demande d'argent, Qwen3 fait mieux qu'Olala** : autant de demandes repérées (9 sur 10), mais 2 fausses alertes au lieu de 17.
- **Pour le motif et le profil, il est mauvais** : 20 % de motifs justes et 23 % de profils justes. Il répond « affaires » pour 41 avis sur 60.
- **Il est 5 fois plus rapide qu'Olala** (4 s contre 23 s). La raison est simple : Ollama garde le modèle en mémoire d'un avis à l'autre, alors qu'Olala le recharge à chaque fois.

## Résultat 2 : Laya trie, un LLM relit les avis incertains

C'est l'exemple du brief. Laya lit tous les avis. S'il donne moins de X % d'urgence à un avis, on le laisse non urgent. Sinon, l'avis passe au LLM.

| LLM | Seuil de Laya | Avis envoyés au LLM | Urgences trouvées | Fausses alertes | Temps par avis |
|---|---|---|---|---|---|
| Olala v3 seul | | 60 | 7 | 3 | 22,8 s |
| Olala v3 | 10 % | 43 | 7 | 3 | **17,6 s** |
| Olala v3 | 15 % | 27 | 6 | 3 | **11,5 s** |
| Qwen3 seul | | 60 | 10 | 13 | 4,1 s |
| Qwen3 | 10 % | 43 | 9 | 11 | 4,2 s |
| Qwen3 | 15 % | 27 | 8 | 6 | 3,1 s |

- **Avec Olala, le tri de Laya fait gagner du temps sans perdre en qualité** : à 10 %, on garde 7 urgences sur 10 et 3 fausses alertes, en gagnant 23 % de temps. À 15 %, on gagne la moitié du temps mais on perd une urgence.
- **Avec Qwen3, il n'y a presque rien à gagner en temps**, puisque Qwen3 est déjà rapide. En revanche, le tri réduit les fausses alertes (de 13 à 6 à 15 %), au prix de 2 urgences en moins.
- Le tri est donc utile surtout quand le LLM est lent.

## Résultat 3 : autres combinaisons

Ces combinaisons ont été choisies après avoir regardé les résultats : elles sont plus belles que la réalité.

**Urgence**

| Combinaison | Urgences trouvées | Fausses alertes | Temps par avis |
|---|---|---|---|
| Olala v3 **ou** Olala v2 (on alerte si l'un des deux alerte) | 9 | 3 | 47 s |
| Olala v3 **ou** Qwen3 | 10 | 13 | 27 s |
| Olala v3 **et** Qwen3 (on alerte si les deux alertent) | 7 | 3 | 27 s |

**Demande d'argent**

| Combinaison | Demandes repérées | Fausses alertes | Temps par avis |
|---|---|---|---|
| Olala v3 seul | 9 | 17 | 23 s |
| Qwen3 seul | 9 | 2 | 4 s |
| **Qwen3 et Laya** (les deux d'accord) | 8 | **1** | 5 s |
| Olala v2 et Laya | 9 | 2 | 25 s |

## Ce qu'on en retient

| Champ | Meilleure piste d'après ce bonus | Chiffres sur nos 60 avis |
|---|---|---|
| **Urgence** | **Qwen3 comme filtre large**, avec relecture humaine. S'il y a trop d'alertes, ajouter le tri de Laya à 15 %. | Qwen3 seul : 10 urgences sur 10, 13 fausses alertes. Avec Laya à 15 % : 8 sur 10, 6 fausses alertes, 3 s par avis. |
| **Demande d'argent** | **Qwen3**, éventuellement confirmé par Laya | 9 sur 10 avec 2 fausses alertes, ou 8 sur 10 avec 1 fausse alerte |
| **Motif** | **Laya** | 45 % de motifs justes |
| **Profil** | Aucun | « inconnu » partout donne déjà 55 % |

Par rapport à la recommandation actuelle (Olala v3 pour l'urgence et la demande d'argent), le bonus montre que **Qwen3 sous Ollama est un meilleur candidat** : plus rapide, il trouve les 10 urgences et fait beaucoup moins de fausses alertes sur la demande d'argent. Son défaut est de classer en « haute » des plaintes sérieuses qui ne sont que « moyenne », ce qui oblige à les relire. `RECOMMANDATION.md` n'a pas été modifié : à vous de décider si vous le mettez à jour.

## À savoir avant de s'y fier

- **Qwen3 n'a tourné qu'une seule fois.** Les réponses des modèles varient un peu à chaque passage : un nouveau passage donnerait des chiffres légèrement différents.
- **Les combinaisons et les seuils ont été choisis en regardant ces 60 avis.** Les chiffres sont optimistes. Il faudrait un autre jeu d'avis pour les confirmer.
- **Il n'y a que 10 urgences :** un avis de plus ou de moins change beaucoup les résultats.
- **Les temps du tri sont estimés** à partir des temps mesurés (temps de Laya, plus la part d'avis envoyés fois le temps du LLM). Ils n'ont pas été mesurés de bout en bout.
- **Comparaison de vitesse non équitable :** Qwen3 reste en mémoire d'un avis à l'autre, ce qu'Olala ne fait pas dans notre montage. Une partie de l'écart de temps vient de là, pas du modèle.
- **Un seul autre LLM a été testé** sous Ollama.

## Place disque et nettoyage

Ollama (2,3 Go) et Qwen3 (1,3 Go) occupent environ 3,6 Go sur C:, qui a 6,6 Go libres. Le serveur Ollama tourne en arrière-plan : on l'arrête en fermant le processus `ollama.exe`. Pour tout retirer, il suffit de supprimer les dossiers `C:\my\dev\soft\ollama` et `C:\my\dev\soft\ollama-modeles`.

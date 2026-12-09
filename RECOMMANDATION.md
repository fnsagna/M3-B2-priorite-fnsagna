# Recommandation : brique d'analyse de priorité des avis

Pour : Karim — Rédigé par : …

## En une phrase

Aucun des deux modèles testés n'est prêt à trier seul les avis : le meilleur repère 7 urgences sur 10, donc il en rate 3. On peut le proposer comme **aide à la priorisation, avec relecture humaine**, pas comme un tri automatique.

## Modèle retenu, champ par champ

Test fait sur 60 avis fictifs annotés à la main (dont 10 urgences et 10 demandes d'argent). Deux modèles : Olala (génère du texte) et Laya (donne une probabilité par option).

| Champ | Modèle et réglage | Ce qu'on peut promettre (chiffres) |
|---|---|---|
| Urgence | **Olala**, consigne v3 | 7 urgences sur 10 repérées. 3 fausses alertes sur 50 avis non urgents (6 %) : sur 10 alertes, 7 sont justes. |
| Motif | **Laya** | 45 % de motifs exacts (Olala : 27 %). Un motif sur deux est faux : à afficher comme suggestion, pas pour router seul. |
| Profil | **Aucun** (réponse « inconnu » par défaut) | « inconnu » partout donne déjà 55 % ; Laya fait 53 %, Olala 27 %. Je déconseille de vendre ce champ. |
| Demande d'argent | **Olala**, consigne v3, comme signal à vérifier | Repère 9 demandes sur 10, mais 17 fausses alertes : seulement 1 « oui » sur 3 est juste. Laya est plus prudent (4 sur 10, 4 fausses alertes). |

## Ce qu'on ne peut pas promettre

- **« Aucune urgence ratée. »** Le meilleur réglage en rate 3 sur 10. Les trois ratées dans nos tests sont des cas de santé (intoxication de 4 personnes, client asthmatique, médicaments perdus), classés « moyenne » par Olala. C'est exactement le type de cas qui a fâché le directeur.
- **Un nombre de fausses alertes par jour.** Nos 60 avis contiennent 1 urgence pour 6 avis, ce qui est sans doute plus que le flux réel. Le taux de 6 % est une indication, pas un engagement.
- **Un tri fiable du motif, du profil ou de la demande d'argent**, aux niveaux ci-dessus.
- **Que ces chiffres tiennent sur de vrais avis.** Avec 10 urgences, un avis de plus ou de moins change beaucoup les résultats, et l'annotation est celle d'une seule personne, avec des cas discutables (une erreur d'annotation probable sur le profil, quelques cas tranchés différemment par les modèles).

## Coût

| | Par avis | 100 avis par jour | 1 000 avis |
|---|---|---|---|
| Olala | 23 s | 38 minutes | 6,3 heures, environ 412 Wh |
| Laya | 1,3 s | 2 minutes | 22 minutes, environ 23 Wh |

L'énergie repose sur une puissance supposée de 65 W, non mesurée. Le temps d'Olala inclut le rechargement du modèle à chaque avis : le garder en mémoire devrait réduire fortement ce temps, mais ce n'est pas testé. Utiliser Laya pour le motif et Olala pour l'urgence revient à additionner les deux temps.

## Ce qu'il faut prévoir autour

- **Relecture humaine de chaque alerte**, et d'un échantillon des avis non alertés (par exemple 1 sur 10), pour repérer les urgences que le modèle laisse passer.
- **Contrôle dans le temps** : refaire la mesure chaque mois sur un petit jeu d'avis annotés.
- **Un meilleur jeu de test avant de s'engager** : au moins 300 avis réels, annotés par deux personnes, avec davantage d'urgences.
- **Pistes non testées** : alerter dès qu'un des deux modèles voit une urgence, ou garder Olala en mémoire. Elles pourraient améliorer le compromis, mais nous n'avons pas de chiffre.

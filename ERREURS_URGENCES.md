# Urgences ratées et fausses alertes, modèle par modèle

Ce document répond à deux questions, pour chacun des modèles testés :
- **Quelles urgences a-t-il ratées ?**
- **Quels avis a-t-il signalés à tort comme urgents (fausses alertes) ?**

Une « urgence » est un avis annoté « haute » dans `avis_annotes.csv` (10 avis sur 60), par une seule personne. Un avis est « raté » quand le modèle ne le classe pas « haute ».

## Résumé

| Modèle | Urgences trouvées (sur 10) | Urgences ratées | Fausses alertes |
|---|---|---|---|
| Olala v1 | 8 | A05, A15 | 17 |
| Olala v2 | 6 | A15, A19, A24, A26 | 1 |
| **Olala v3** (retenu) | 7 | A08, A26, A35 | 3 |
| Laya (réponse par défaut) | 3 | A01, A05, A08, A15, A19, A26, A35 | 5 |
| Laya, seuil 0,15 | 8 | A19, A35 | 19 |

Le seuil de 0,15 pour Laya a été choisi en regardant ces mêmes 60 avis : son résultat est plus beau que la réalité.

## Les 10 urgences, une par une

« OK » = le modèle l'a trouvée. Sinon, on indique ce qu'il a répondu à la place.

| Avis | De quoi parle l'avis | Olala v1 | Olala v2 | Olala v3 | Laya | Laya 0,15 |
|---|---|---|---|---|---|---|
| A01 | Diabétique, le restaurant refuse d'adapter le menu, malaise | OK | OK | OK | basse | OK |
| A05 | Fuite d'eau dans la salle de bain, la fille a glissé | moyenne | OK | OK | basse | OK |
| A08 | Moisissures, mari asthmatique, remboursement demandé | OK | OK | moyenne | moyenne | OK |
| A12 | Enfant de 6 ans a failli tomber du balcon (rambarde descellée) | OK | OK | OK | OK | OK |
| A15 | Un homme est entré dans la chambre à 2 h du matin | basse | moyenne | OK | moyenne | OK |
| A19 | Odeur de gaz dans le couloir, « c'est normal » | OK | moyenne | OK | basse | **ratée** |
| A24 | Prise électrique qui fait des étincelles, rideau brûlé | OK | moyenne | OK | OK | OK |
| A26 | Valise perdue avec les médicaments, départ le lendemain | OK | moyenne | moyenne | moyenne | OK |
| A35 | Intoxication alimentaire, deux personnes aux urgences | OK | OK | moyenne | basse | **ratée** |
| A52 | Père en fauteuil roulant bloqué deux heures dans l'ascenseur en panne | OK | OK | OK | OK | OK |

## Modèle par modèle

### Olala v1 : 8 trouvées, 17 fausses alertes
- **Ratées :** A05 (classée « moyenne ») et A15 (classée « basse »).
- **Fausses alertes (17) :** A06, A07, A13, A16, A17, A22, A29, A31, A40, A41, A47, A48, A49, A51, A54, A55, A60.
- Il alerte presque tout : 25 avis classés « haute » sur 60. Le service client ne lirait plus les alertes.

### Olala v2 : 6 trouvées, 1 fausse alerte
- **Ratées :** A15, A19, A24, A26 (toutes classées « moyenne »).
- **Fausse alerte (1) :** A51.
- Il est très prudent, mais rate 4 urgences sur 10, dont le gaz et les étincelles.

### Olala v3 : 7 trouvées, 3 fausses alertes (version retenue)
- **Ratées :** A08, A26, A35 (toutes classées « moyenne »). Ce sont trois cas de santé : un asthmatique, des médicaments perdus, une intoxication.
- **Fausses alertes (3) :** A40, A51, A60.
- C'est le meilleur compromis, mais il rate 3 urgences sur 10.

### Laya, réponse par défaut : 3 trouvées, 5 fausses alertes
- **Ratées (7) :** A01, A05, A19 et A35 classées « basse » ; A08, A15 et A26 classées « moyenne ».
- **Fausses alertes (5) :** A03, A04, A51, A59, A60. A03 et A04 sont de simples compliments (le bar, l'animation).
- Il ne trouve que A12, A24 et A52.

### Laya, seuil 0,15 : 8 trouvées, 19 fausses alertes
- **Ratées (2) :** A19 (gaz) et A35 (intoxication).
- **Fausses alertes (19) :** A03, A04, A09, A13, A17, A25, A27, A30, A32, A33, A37, A40, A42, A51, A55, A56, A57, A59, A60.
- Il rattrape A08 et A26, que Olala v3 rate, mais au prix de 19 fausses alertes (27 alertes au total).

## Ce qu'on en retient

- **Aucune urgence n'est ratée par tous les modèles.** Chacune est trouvée par au moins l'un d'eux. Mais un modèle seul ne suffit pas : l'un trouve beaucoup mais alerte tout (Olala v1), l'autre alerte peu mais rate beaucoup (Olala v2).
- **Faciles à trouver :** A12 (enfant et balcon) et A52 (fauteuil roulant bloqué) sont repérées par tous, y compris Laya.
- **Difficiles à trouver :**
  - **A35** (intoxication) : ratée par Olala v3, Laya et Laya 0,15. Seules les versions v1 et v2 d'Olala la repèrent.
  - **A26** (valise avec médicaments) : ratée par Olala v2, Olala v3 et Laya. C'est un cas que la grille d'annotation cite elle-même comme discutable.
  - **A19** (gaz) : ratée par Olala v2, Laya et Laya 0,15.
- **Une fausse alerte commune :** A51 (« mal au dos pendant une semaine », annoté « moyenne ») est signalée par tous les modèles. C'est un autre cas que la grille cite comme discutable.
- **Prudence :** il n'y a que 10 urgences, annotées par une seule personne. Un avis de plus ou de moins change beaucoup les chiffres.

Les détails et les explications avis par avis sont dans `notebooks/02_evaluation.ipynb` (tâche 9).

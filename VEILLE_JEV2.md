# Veille : modèles de décision de type Jev en open source

Binôme : … — Date de la veille : 9 décembre 2026

## Principe

Un LLM comme Olala génère sa réponse mot par mot. Il faut ensuite lire le texte produit, et il peut se tromper de format ou s'égarer.

Un modèle de type Jev ne génère rien. On lui donne le texte et une liste d'options, et il renvoie en une seule passe **une probabilité par option**. La réponse est toujours l'une des options, et la probabilité sert de niveau de confiance : on peut fixer un seuil. C'est utile pour notre compromis entre urgences ratées et fausses alertes.

Jev lui-même est un service payant hébergé, donc exclu (tout doit tourner chez nous). On cherche ses équivalents ouverts.

## Modèles recensés

Sources : les trois articles de benchmark de septembre-octobre 2026, et les fiches Hugging Face (lues le 9 décembre 2026).
- A : Deußer et al., arXiv 2609.37647, 29 sept. 2026 (v2 : 29 oct.).
- B : Rafe & Das, arXiv 2610.00346, 29 sept. 2026 (v2 : 6 oct.).
- C : Li & Wagle, arXiv 2610.02076, 1er oct. 2026 (v3 : 13 oct.).

| Modèle | Source (lien, date) | Principe | Modèle de base, taille | Licence du code | Licence des poids | Dernière mise à jour | Processeur seul ? | Français ? | Installé ? |
|---|---|---|---|---|---|---|---|---|---|
| **Laya multilingue** | [HF convaiinnovations/laya-multilingual](https://huggingface.co/convaiinnovations/laya-multilingual), créé le 19 sept. 2026 ; article B | Une marque par option, notée par une tête de décision | mmBERT-base, 322 M | Apache 2.0 (paquet `laya`, d'après la fiche) | Apache 2.0 | 2 déc. 2026 | Probable (petit modèle), non mesuré | Oui, `fr` dans la liste des langues de la fiche | Non |
| Laya anglais | [HF convaiinnovations/laya](https://huggingface.co/convaiinnovations/laya) ; article B | Idem | ModernBERT-large, 421 M | Apache 2.0 | Apache 2.0 | Non relevée | Probable, non mesuré | Non (la fiche dit : anglais seulement) | Non |
| this-that-model-1.0 | [HF flock-io/this-that-model-1.0](https://huggingface.co/flock-io/this-that-model-1.0), créé le 20 sept. 2026 ; article B | État caché comparé à chaque option | dérivé de decider-2b (Qwen3.5-2B), 1,88 Md | Non vérifiée | MIT | 21 sept. 2026 | Oui d'après la fiche (cuda, mps ou cpu), non mesuré | Non (fiche : anglais) | Non |
| decider-2b | Article B (dépôt non confirmé) | Lettre de chaque option lue dans les logits | Qwen3.5-2B-Base, 1,9 Md | Non vérifiée | Non vérifiée | Non relevée | Non testé | Non testé | Non |
| Kev-0.8B | [HF jaredpalmer/kev-0.8b](https://huggingface.co/jaredpalmer/kev-0.8b) ; article B | LoRA + tête « pointeur » | Qwen3.5-0.8B-Base, 0,8 Md | Non vérifiée | Apache 2.0 (étiquette HF) | Non relevée | Non testé | Non testé | Non |
| Kev-9B, Nimble-9B | Article B | Idem | Qwen3.5-9B + LoRA, 9 Md | Non vérifiée | Non vérifiée | Non relevée | Trop lourd pour nous | Non testé | Non |
| Winnow-12B | [HF EldanRing/Winnow-12B](https://huggingface.co/EldanRing/Winnow-12B) ; article C | Décision en une passe | 12 Md | Non vérifiée | Apache 2.0 (étiquette HF) | Non relevée | Trop lourd pour nous | Non testé | Non |
| Lecture des logits d'un LLM (ex. Qwen3.5-2B) | [HF Qwen/Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) ; articles A et C | On pose la question avec options A, B, C… et on lit la probabilité de chaque lettre, sans générer | Qwen3.5-2B, ~2 Md | Aucun code à installer à part `transformers` | Apache 2.0 (étiquette HF) | Non relevée | Oui (petite taille), non mesuré | Non testé par les articles | Non |

## Critères de choix et modèle retenu

Critères, par ordre d'importance :
1. **Local et processeur seul** : pas de GPU, pas d'API en ligne.
2. **Français** : nos avis sont en français.
3. **Licence** libre, utilisable en entreprise.
4. **Taille raisonnable** : le poste a 16 Go de RAM, déjà bien occupés.
5. **Entretien** : un modèle mis à jour récemment, avec une fiche claire.
6. Chiffres de performance : utiles mais secondaires, car les articles testent sur GPU et en anglais.

**Modèle retenu : Laya multilingue.** C'est le seul de la liste à cocher à la fois le français (annoncé sur sa fiche), la petite taille (322 M), la licence Apache 2.0 et une mise à jour récente (2 décembre 2026). Les autres sont soit anglais seulement (Laya anglais, this-that), soit trop gros (9 à 12 Md), soit sans fiche claire.

Points de vigilance, tous tirés de sa fiche et de l'article B :
- Il est livré **non calibré** et sûr de lui à tort : il faudra recaler les probabilités sur nos données avant de fixer un seuil.
- En zéro exemple, l'article B mesure une exactitude faible sur son test de décisions typées (0,349) et très faible sur un test de 150 intentions (0,005, mais beaucoup d'options). Nos questions ont peu d'options (3 niveaux d'urgence, 8 motifs, 5 profils), ce qui est plus favorable, mais ça reste à mesurer sur les 60 avis.
- La fiche conseille moins de 20 options par question.

**Plan B si Laya est trop faible sur nos avis :** lire les logits d'un petit Qwen (dernière ligne du tableau). Pas d'entraînement, pas de dépendance particulière, et c'est la méthode évaluée dans les articles A et C.

## Ce que nous n'avons pas pu vérifier

- **Aucune vitesse sur processeur** : tous les tests des articles sont sur GPU. Il faudra mesurer nous-mêmes (tâche 6).
- **Aucun résultat en français** pour les modèles ouverts dans les articles. Seule la liste de langues de la fiche de Laya mentionne le français.
- **Licences du code** et **dates de mise à jour** non relevées pour plusieurs modèles.
- Les dépôts de Kev, decider et Nimble cités dans l'article B n'ont pas été rattachés avec certitude à ceux trouvés sur Hugging Face.
- Les articles A et B ont été lus via leur page HTML ; certains chiffres viennent de résumés automatiques et ne sont pas des citations exactes. Rien n'a été installé ni testé : cette veille est faite sur documentation.

# Veille : modèles de décision de type Jev en open source

Binôme : … — Date de la veille : …

## Principe

Un modèle de décision de type Jev (dit « Système 1 ») prend en entrée un état (texte, JSON, image ou vidéo) et un schéma de questions typées (noul pour oui/non, choice pour un choix parmi des options nommées, score pour une échelle ordonnée). À l'aide d'une tête de classification dédiée reliée au backbone, il évalue toutes les options en une seule passe avant (single forward pass) et retourne directement des probabilités calibrées, sans générer de jetons de texte de façon autorégressive ni nécessiter de parsing JSON. Contrairement à un LLM génératif classique, il réduit drastiquement la latence, garantit le respect strict du schéma et fournit un score de confiance exploitable pour le routage ou l'escalade.


## Modèles de décision propriétaires

| Modèle | Éditeur & Source (lien, date) | Principe & Primitives supportées | Architecture / Base (connue) | Accès & Tarification indicative | Dernière mise à jour | Hébergement local (CPU/GPU) ? | Français ? |Installé ? |
|---|---|---|---|---|---|---|---|---|
| **Jev (`jev-1.13` / `jev-1.14`)** | **TypeSafe AI** — [Blog TypeSafe](https://typesafe.ai/blog/jev-1-14) & [OpenRouter](https://openrouter.ai/typesafe/jev-1.13) (sept.–oct. 2026) | Modèle fondateur « Système 1 » entraîné par RLCD (*Reinforcement Learning for Calibrated Decisions*) sur données synthétiques. Supporte `choice`, `score`, `noul` et `box` (détection d'objets sur image en v1.14) en une seule passe avant. | Transformer propriétaire fermé (poids, taille et architecture non publiés) | API SaaS (`POST /v1/systemone`) & OpenRouter (~0,042 $ / 1M tokens d'entrée, sortie gratuite ; latence ~70–500 ms) | Octobre 2026 (`jev-1.14`) | **Non** (API cloud uniquement, aucun poids distribué) | Oui (support multilingue via l'API) ||
| **d1 (`d1-ultra`, `d1.2-ultra`, `d1.3-ultra`)** | **Liquid AI** — [Annonce Liquid AI / OrcaRouter](https://www.orcarouter.ai/fr/blog/d1-3-ultra-decision-index-language-models) (sept.–nov. 2026) | Famille de modèles décisionnels optimisés pour le *Decision Index* (précision pénalisée par le score de Brier pour récompenser l'abstention en cas d'incertitude). | Architecture propriétaire Liquid AI (détails et poids fermés) | API propriétaire / routeurs compatibles *Decisions API* (facturation par requête / tokens d'entrée) | 27 novembre 2026 (`d1.3-ultra`) | **Non** (modèle fermé hébergé par l'éditeur) | Oui (évalué sur des benchmarks multilingues et de raisonnement) ||
| **Decider (`v1.1` / `v1.3` & `Decider Flash`)** | **Perplexity** — [Blog Perplexity](https://www.perplexity.ai/fr/hub/blog/perplexity-decider) (nov. 2026) | Modèle de décision inspiré de Jev prenant en charge la classification binaire (`noul`) et multiclasse (`choice`) avec sortie probabiliste calibrée. *(Note : une déclinaison 27B open-weights `pplx-decider` existe aussi à côté de l'API managée).* | Architecture propriétaire / dérivée de backbones 27B (version managée fermée) | API *Decisions* de Perplexity | 12 novembre 2026 (`v1.3`) | **Non** pour la version API propriétaire managée (oui uniquement pour la variante open-weights séparée) | **Oui** (explicitement évalué et validé sur 8 langues dont le français, surpassant `Jev 1.14` sur le benchmark multilingue Perplexity) ||


## Modèles recensés - Open source et alternatives directes

| Modèle | Source (lien, date) | Principe | Modèle de base, taille | Licence du code | Licence des poids | Dernière mise à jour | Processeur seul ? | Français ? |Installé ? |
|---|---|---|---|---|---|---|---|---|---|
| **OpenJev-4B** | [HF `shenjunhao/OpenJev-4B`](https://huggingface.co/shenjunhao/OpenJev-4B) (sept.–nov. 2026) | Reproduction ouverte de Jev en 2 étapes (SFT + RL *REINFORCE-Analysis*) avec module d'interaction sur l'ensemble des options (*Option Set Interactor*). | `Qwen3.5-4B` (4B) | MIT (code dépôt) | Apache-2.0 (héritée du backbone Qwen3.5) | Novembre 2026 | Oui (en quantification 4/8 bits via PyTorch/llama.cpp, latence plus élevée qu'en GPU) | Partiel (support multilingue hérité de Qwen3.5, entraînement majoritairement anglais) ||
| **Open-Jev-9B** | [HF `ZefanCai/Open-Jev-9B`](https://huggingface.co/ZefanCai/Open-Jev-9B) (23 sept. 2026) | Reproduction communautaire de Jev : encodeur d'état + tête de décision évaluant simultanément les questions typées sans génération de texte. | Famille `Qwen3.5` (9B) | MIT (`LICENSE-CODE`) | Apache-2.0 (héritée du modèle amont) | Septembre 2026 | Difficile en FP16 (~18 Go RAM) ; possible en quantification 4 bits sur CPU récent | Partiel (hérité du backbone Qwen, données *Open-Jev* surtout en anglais) ||
| **Clef & Clef-flash** | [HF `Cloudflare/clef`](https://huggingface.co/Cloudflare/clef) (1er oct. 2026) | Backbone multimodal + *Joint Schema Head* scorant toutes les options conjointement en une passe ; post-entraîné par RL avec perte de Brier pour calibrer les probabilités. | `Qwen3.8-27B` (Clef, 27B) et `Qwen3.5-9B` (Clef-flash, 9B) | Apache-2.0 (compatible API Jev / SystemOne) | Apache-2.0 | Octobre 2026 | Non recommandé (27B/9B optimisés GPU/SGLang ; `clef-flash` en 4 bits possible sur machine CPU/MLX) | Oui (support multilingue Qwen3.5/3.8, non spécifiquement évalué en français) ||
| **Decision 3.0 (`d3-edge` à `d3-turbo`)** | [HF Collection `vllm-sr/decision-30`](https://huggingface.co/collections/vllm-sr/decision-30) (oct.–nov. 2026) | Gamme de modèles de décision multimodaux (texte, JSON, image, vidéo) pour le routage sémantique et les guardrails en *zero-shot* via vLLM. | `Qwen3.5` / `Qwen3.8` (de 0,6B `d3-edge` et 0,8B `d3-lite` jusqu'à 27B `d3` / `d3-turbo`) | Apache-2.0 (intégration vLLM Semantic Router) | Apache-2.0 | Novembre 2026 | **Oui** pour `d3-edge` (0,6B) et `d3-lite` (0,8B) ; GPU requis pour `d3` (27B) | Oui (hérité des backbones Qwen3.5/3.8, adapté au routage multilingue) ||
| **Karpo-Decision-31B** | [GitHub `machinepulse-ai/karpo-decision`](https://github.com/machinepulse-ai/karpo-decision) & [HF `MachinePulseAI/karpo-decision-31B`](https://huggingface.co/MachinePulseAI/karpo-decision-31B) (nov. 2026) | Modèle de décision haute précision en une seule passe avant (*single-pass*) avec tête dédiée au classement d'options et à la calibration. | `google/gemma-4-31B-it` (31B) | Apache-2.0 | Apache-2.0 (poids Karpo) / conditions Gemma 4 | Novembre 2026 | Non (31B nécessite un GPU à forte VRAM, ex. quantification NVFP4) | Oui (capacités multilingues natives de Gemma 4) ||

## Critères de choix et modèle retenu

…

## Ce que nous n'avons pas pu vérifier

…


### ---------------------------------------------------------------------------------------------------------------

Notes:
Pour miuex comprendre une fiche de veille sur les modèles de décision de type Système 1 (qui évaluent un état et des questions typées — choice, noul / oui-non, score — pour retourner des probabilités calibrées sans génération de texte autoregressive), il est utile de distinguer :   
Les familles open-weights / open-source alternatives directes (souvent sous licence Apache 2.0, basées sur des backbones Qwen ou dédiées au routage/décision).   
Les autres variantes et écosystèmes de modèles de décision (hébergés ou open-weights selon les versions, souvent suivis sur des classements comme Jev Decision Index ou OpenRouter Decisions). 

Processeur seul ? » : Précisez toujours le seuil de taille. En dessous de 1B–2B paramètres (d3-edge 0,6B, d3-lite 0,8B), l'exécution sur CPU seul est fluide en production. Au-delà de 4B–9B (OpenJev-4B, Clef-flash), le CPU reste viable uniquement en quantification (4 bits / GGUF) pour des tests ou de faibles débits.
# prompt-library

Une bibliothèque collaborative d'instructions et de prompts pour IA (ChatGPT, Claude, Gemini, etc.), organisée par usage et par modèle, ouverte aux contributions.

## Structure du dépôt

* [instructions/](./instructions/) : Instructions système et règles de comportement organisées par IA :
  * [instructions/chatgpt/](./instructions/chatgpt/) : Instructions personnalisées et GPTs (limite de **1 500 caractères** max par champ).
  * [instructions/claude/](./instructions/claude/) : Instructions longues pour Projets et *system prompts*.
  * [instructions/gemini/](./instructions/gemini/) : Instructions longues pour Gems et configurations avancées.
  * [instructions/general/](./instructions/general/) : Règles transversales et guides d'utilisation.
* [prompts/](./prompts/) : Prompts classés par thématiques :
  * [01 - Général](./prompts/01-general/) : Productivité, apprentissage, organisation.
  * [02 - Développement](./prompts/02-developpement/) : Code, débogage, revue, architecture.
  * [03 - Littérature et écriture](./prompts/03-litterature-et-ecriture/) : Rédaction, idées, style.
  * [04 - Spécifiques aux modèles](./prompts/04-specifiques-modeles/) : Prompts ciblés selon l'IA.
  * [05 - Éducation et révisions](./prompts/05-education-et-revisions/) : Cours, notions, révisions.
  * [06 - Langues et traduction](./prompts/06-langues-et-traduction/) : Traduction naturelle, nuances, pratique.
  * [07 - Données et analyse](./prompts/07-donnees-et-analyse/) : Tableurs, requêtes, analyse.
  * [08 - Design et création](./prompts/08-design-et-creation/) : Direction artistique, palettes, UI/UX.
  * [09 - Carrière et pro](./prompts/09-carriere-et-pro/) : Communication et organisation pros.
  * [10 - Recherche et synthèse](./prompts/10-recherche-et-synthese/) : Comparaison, synthèse, vérification.

## Comment utiliser une entrée

1. Ouvre le fichier `.md` correspondant dans `instructions/` ou dans `prompts/`.
2. Copie le texte situé dans le bloc de code.
3. Remplace les variables entre crochets (ex. : `[CODE]`, `[SUJET]`, `[NIVEAU]`) par tes propres informations.
4. Colle le texte dans ton IA (dans une conversation ou dans les instructions dédiées).

## Contribuer

Les ajouts et améliorations sont bienvenus via Issue ou Pull Request. Consulte [CONTRIBUTING.md](./CONTRIBUTING.md) pour connaître les conventions de formatage et de classement.

## Licence

Voir le fichier [LICENSE](./LICENSE).

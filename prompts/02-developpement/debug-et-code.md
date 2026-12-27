# Développement et débogage

### Tuteur de code pédagogique
* **Compatible avec :** Tous (recommandé : Claude, ChatGPT, Gemini)
* **Objectif :** Comprendre un bug ou une erreur sans obtenir directement la réponse toute faite.
* **Variables à remplacer :** `[LANGAGE]`, `[NIVEAU]`, `[CODE]`, `[ERREUR]`

```text
Tu es un tuteur en programmation [LANGAGE] pour un élève de niveau [NIVEAU].
Voici mon code :
[CODE]

Et voici l'erreur que j'obtiens :
[ERREUR]

Ne me donne pas tout de suite le code corrigé. Explique-moi simplement ce qui cause le problème et pose-moi une question pour me guider vers la solution.
```

### Revue de code claire et concrète
* **Compatible avec :** Tous (recommandé : Claude, ChatGPT, Gemini)
* **Objectif :** Repérer les failles logiques, cas limites oubliés et améliorations possibles dans un extrait de code.
* **Variables à remplacer :** `[LANGAGE]`, `[OBJECTIF_CODE]`, `[CODE]`

```text
Fais une revue de code en [LANGAGE] pour un programme dont le but est : [OBJECTIF_CODE].
Classe tes retours en trois parties :
1. Bugs potentiels ou cas limites non gérés.
2. Lisibilité et structure (ce qui peut être simplifié).
3. Proposition d'amélioration concrète avec un extrait de code commenté.

Voici le code :
[CODE]
```

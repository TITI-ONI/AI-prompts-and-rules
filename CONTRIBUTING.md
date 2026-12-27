# Guide de contribution

Merci de vouloir contribuer à **prompt-library** ! Ce dépôt est ouvert à tous, que tu utilises Git ou non.

## Méthode 1 : Proposer un prompt sans Git (rapide)

1. Va dans l'onglet **Issues** puis clique sur **New issue**.
2. Choisis le modèle **Proposer un nouveau prompt**.
3. Remplis les champs (Thème, IA recommandée, Objectif, Texte du prompt).
4. Soumets l'issue : un mainteneur se chargera de l'ajouter au bon dossier.

## Méthode 2 : Ajouter un prompt via Pull Request

1. Forke ce dépôt sur ton compte GitHub.
2. Crée une nouvelle branche (ex : `ajout-prompt-python`).
3. Ouvre le fichier correspondant à ton thème (ou crée-en un nouveau dans le bon dossier).
4. Ajoute ton prompt en respectant le format standard :
   * Un titre clair (`### Nom du prompt`).
   * Les lignes **Compatible avec**, **Objectif** et **Variables à remplacer**.
   * Le texte du prompt dans un bloc de code (` ```text ... ``` `).
5. Vérifie que les variables à remplacer sont bien entre crochets (`[VARIABLE]`).
6. Fais un commit puis ouvre une **Pull Request** en cochant la checklist proposée.

## Bonnes pratiques

* **Aucune donnée personnelle** : Ne mets jamais de mot de passe, clé API, nom réel ou adresse dans un prompt.
* **Clarté** : Privilégie des instructions précises et réutilisables par d'autres personnes.
* **Un thème par PR** : Si tu ajoutes plusieurs prompts dans des catégories différentes, préfère des Pull Requests séparées.

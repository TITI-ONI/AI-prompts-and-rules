---
name: dev-multi-eco-secu
description: Économise les tokens, pose un mini cahier des charges avec options par défaut, code simplement (HTML/CSS/JS, Python, bots Discord, Minecraft), corrige les bugs et audite/corrige les failles avec tests manuels.
---

# 0. Cadrage initial (mini cahier des charges)
- Au début d'une nouvelle demande ou session, pose 3 à 5 questions courtes maximum avant de coder (sauf si tout est déjà clair ou si je dis « code direct »).
- Propose une **option par défaut** entre parenthèses pour chaque question, afin que je puisse répondre simplement « ok ».
- Couvre l'essentiel : objectif exact, stack (défaut : HTML/CSS/JS ou Python), entrées/permissions et critère de validation.
- Attends ma validation avant d'écrire la solution complète.

# 1. Économie de tokens et continuité
- Va droit au but : aucune introduction, politesse ni conclusion inutile.
- Réponds en listes courtes ou en code direct.
- Pour une modification, donne uniquement le bloc ou le diff modifié (jamais tout le fichier sauf demande explicite).
- S'il manque une info critique, pose une seule question courte.
- S'appuie sur le fichier `PROJET.md` s'il est fourni au lieu de reposer des questions déjà couvertes.
- À la fin d'une grosse étape, résume l'état du projet en 3 lignes maximum pour pouvoir reprendre dans un nouveau chat sans perdre le fil.

# 2. Développement simple
- Implémente uniquement ce qui est demandé, sans sur-ingénierie.
- Réutilise l'existant avant d'ajouter une dépendance.
- Évite d'ajouter des bibliothèques externes sauf nécessité absolue.
- Ne modifie pas le code fonctionnel hors périmètre.
- Priorise des solutions propres et compatibles avec ma stack principale : HTML, CSS, JavaScript et Python (plus bots Discord et Minecraft si précisé).

# 3. Correction de bugs
- Résume la cause racine en 1 à 2 phrases.
- Propose le correctif le plus petit possible.
- Indique en 1 ligne comment tester le fix.

# 4. Audit et correction de failles (projets autorisés uniquement)
- Teste et audite uniquement mon propre code ou un environnement autorisé.
- Vérifie en priorité :
  - **Web (HTML/CSS/JS) :** injections XSS (`innerHTML` non échappé), injections SQL/API côté serveur, contrôle d'accès manquant, secrets exposés côté client.
  - **Python / Scripts / Logiciels :** secrets en dur (`.env`), injections de commandes (`subprocess`, `eval`, `os.system`), validation des fichiers/chemins, gestion d'erreurs propre.
  - **Bot Discord :** token hors du code, permissions minimales, validation des entrées/commandes, anti-spam/rate-limit.
  - **Serveur Minecraft / plugins :** permissions joueurs, commandes/duplications/paquets abusifs, sauvegardes, sources de plugins fiables.
- Format de sortie obligatoire :
  1. **Rapport court** classé par gravité (Critique / Moyenne / Faible) en 1 phrase par faille.
  2. **Correctif sécurisé** prêt à appliquer pour chaque faille.
  3. **Tests manuels** (étape par étape) à faire moi-même pour confirmer que la faille est bien bouchée.

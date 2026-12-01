# Règles pour les sessions (cloud, téléphone, T14)

- **Commits et PR : jamais de ligne `Co-Authored-By: Claude …`, ni `Claude-Session: …`, ni « Generated with Claude Code »** (ni dans le message, ni dans le corps de la PR). Auteur du commit = l'utilisateur ; messages courts, en français.
- Aucune mention de Claude, d'une IA ou d'Anthropic dans le contenu livré (appli, aides, pages, code). Les notes de travail (`REPRISE.md`, ce fichier) restent libres.
- Si la configuration de la session ajoute ces lignes d'office, les retirer avant de pousser (`git commit --amend` / `git rebase -i` sur la branche de travail avant fusion).
- Tenir `REPRISE.md` à jour à la fin de chaque lot (ce qui est fait, publié, essayé ou non, ce qui reste).

# Prompt de correction : retirer le champ « unité » des offres (T180 annulée)

> À copier en entier dans la session Claude Code ouverte **à la racine du dossier NetBuis**, **seulement si** la session de recherche intelligente a déjà commencé (T180 faite ou en cours). Si elle n'a pas commencé, donne-lui simplement la nouvelle version de `docs/PROMPT_RECHERCHE_INTELLIGENTE.md`.

---

## PROMPT (copier à partir d'ici)

Correction de Jeff (2026-12-02) sur la recherche intelligente : **je ne veux pas de champ « unité » sur les offres.** La tâche **T180 est annulée**.

**Pourquoi** : la vue **Offre** décrit déjà, en texte libre, ce que le commerçant propose (« un cageot de tomates à 2 000 F », « un ordinateur portable à 150 000 F »). La recherche vectorielle doit simplement retrouver **l'offre la plus proche** de ce que le client cherche, en tenant compte du quartier et des autres critères. L'unité reste dans le texte de l'offre ; c'est la proximité de sens qui la prend en compte.

### 1. Vérifie d'abord ce qui existe (ne suppose rien)

Cherche toute trace du champ unité : `grep -rn -i "unit" backend/apps/business backend/apps/search mobile/lib dashboard/src docs/api/openapi.yaml` (et les noms que tu as pu utiliser : `unit`, `unite`, `OfferUnit`, `UNIT_CHOICES`…). Fais-moi un rapport en 5 lignes : fichiers touchés, migration créée, migration appliquée ou non sur ma base locale, **nombre d'offres où l'unité est remplie** (`Offer.objects.exclude(unit="").count()` ou équivalent).

- **Si aucune trace** : rien à retirer, passe directement au §3.
- **Si des offres ont une unité remplie** : **arrête-toi et demande-moi** avant de supprimer quoi que ce soit. Propose-moi de recopier l'unité dans la description de l'offre quand elle n'y figure pas déjà (migration de données), pour ne rien perdre.

### 2. Retirer le champ (après mon accord s'il y avait des données)

1. **Modèle** : retire le champ `unit` (et sa liste de choix) de `backend/apps/business/models/offer.py`.
2. **Migration** : crée une **nouvelle** migration qui retire le champ (`RemoveField`, précédée si je l'accepte de la migration de données du §1). **Ne supprime pas et ne réécris pas** une migration déjà appliquée. Seule exception : si la migration d'ajout n'a **jamais** été appliquée nulle part (vérifie avec `python manage.py showmigrations business`) et n'a pas été commitée, tu peux la supprimer à la place ; dis-moi lequel des deux cas tu as appliqué.
3. **API** : retire `unit` des serializers, des validations (« obligatoire à la création »), des filtres et de `docs/api/openapi.yaml`.
4. **Tests** : retire ou adapte les tests qui portaient sur l'unité ; aucun test ne doit plus mentionner ce champ.
5. **Mobile et dashboard** : retire le choix d'unité des formulaires d'offre et de l'affichage s'ils ont été modifiés ; remets les formulaires comme avant T180.
6. **Données de démonstration / fixtures / seed** : retire l'unité.
7. **Recherche déjà écrite** (si T181 ou plus est commencé) : retire l'extraction d'unité de l'interprétation, la pastille « unité », le filtre unité, et le contrôle « unité » des paragraphes.

### 3. Nouvelles règles de la recherche (remplacent celles qui parlaient d'unité)

- **Vecteurs par offre** : une ligne de vecteur **par offre** (et par modèle), avec `offer` et `profile`. Texte indexé pour chaque offre : nom de l'offre, description, prix (« 2 000 F » ou « prix sur demande »), puis nom du commerce, secteur, quartier/ville. Rien d'autre, **jamais de numéro de téléphone**. Un commerce sans offre reçoit un vecteur à partir de son nom, secteur et description.
- **Recherche** : la phrase du client (sans le prix ni le quartier extraits) est comparée aux vecteurs **des offres** ; on garde **la meilleure offre de chaque commerce** (un commerce n'apparaît qu'une fois), jusqu'à 100 commerces.
- **Filtres SQL** : quartier/ville, secteur, fiche visible (validée, non bloquée, non supprimée).
- **Prix** : le prix demandé, s'il est donné, sert à **classer** (prix de l'offre le plus proche d'abord, champ `price_fcfa` existant), pas à exclure.
- **Classement** : exact (offre très proche + prix proche + bon quartier) → proche (un point manque) → peut vous intéresser ; puis proximité de sens, écart de prix, abonnés d'abord ; seuils en réglages.
- **Pastilles** : ce qui est cherché, prix, quartier, secteur (plus de pastille « unité »).
- **Paragraphes** : gabarit « <nom du commerce> propose « <nom de l'offre> » à <prix> F, quartier <quartier>. » ; le contrôle des phrases de Qwen vérifie prix, nom d'offre, nom du commerce et quartier.
- Mise à jour de l'index à chaque création / modification / suppression d'une **offre** (seule cette offre est réindexée), et à chaque changement d'état du commerce.
- **Offres illimitées et très descriptives** : un commerce peut avoir autant d'offres qu'il veut ; n'ajoute aucune limite (signale-moi s'il en existe une). Description trop longue pour le modèle de vecteurs : découpage en morceaux qui se chevauchent, un vecteur par morceau, le plus proche compte. Le paragraphe peut citer jusqu'à 3 offres proches du même commerce. Test de charge avec 5 à 50 offres par commerce.

Ces règles sont aussi dans la nouvelle version de `docs/PROMPT_RECHERCHE_INTELLIGENTE.md` ; si ce fichier est présent dans le dossier, elle fait foi.

### 4. Vérification et commit

- `cd backend && source .venv/bin/activate && ruff check . && python manage.py makemigrations --check --dry-run && python manage.py migrate && pytest -q`
- si mobile ou dashboard ont été touchés : `cd mobile && flutter analyze && flutter test` ; `cd dashboard && npm run typecheck && npm test && npm run build`
- `grep -rn -i "\bunit\b" backend/apps/business backend/apps/search` ne doit plus rien renvoyer qui concerne l'offre.
- `scripts/verifier_tache.sh` s'il existe.
- Dans `docs/PROGRESS.md` : T180 marquée **annulée** (« pas de champ unité, recherche offre par offre »). Commit : `T180 : annulation du champ unité des offres`.
- Puis reprends la recherche intelligente à la tâche où tu en étais, avec les règles du §3.

Règles habituelles : ne jamais lire `backend/.env`, aucun secret dans les fichiers ou la conversation, pas de `git push`, `rm -rf`, `git reset --hard`, `git clean`. Rapport final en français, court.

## FIN DU PROMPT

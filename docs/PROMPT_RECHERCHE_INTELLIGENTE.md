# Prompt : recherche intelligente NetBuis (D-33)

> À copier en entier dans une session Claude Code ouverte **à la racine du dossier NetBuis** sur le PC de Jeff.
> Ce prompt est autonome : il contient la décision, la spécification et le plan. La copie locale de Jeff peut différer du dépôt GitHub (modifications locales) : **lis d'abord le code réel** avant d'écrire quoi que ce soit.

---

## PROMPT (copier à partir d'ici)

Tu travailles sur **NetBuis**, une application d'annuaire de commerces locaux (Maroua, Cameroun) : backend **Django 5.2 + Django REST Framework + PostgreSQL** (`backend/`), application **Flutter** (`mobile/`), tableau de bord **React + Vite + TypeScript** (`dashboard/`). Je suis Jeff, le porteur du projet. Réponds-moi en **français**, simplement, sans jargon inutile.

Ta mission : construire la **recherche intelligente** décrite ci-dessous, **tâche par tâche (T180 → T189)**, en vérifiant chaque tâche avant de passer à la suivante.

### 0. Avant de commencer (obligatoire)

1. Lis, s'ils existent dans ce dossier : `CLAUDE.md`, `AGENTS.md`, `docs/ORCHESTRATION.md`, `docs/PROGRESS.md`, `docs/BACKLOG.md`, `docs/DECISIONS_JEFF.md`, `docs/spec/`. S'ils existent, **ils s'appliquent** (une tâche à la fois, un commit `Txxx : titre` par tâche validée, propriétaires des dossiers, `scripts/verifier_tache.sh`). En cas de conflit avec ce prompt, **ce prompt l'emporte pour la recherche intelligente**, et tu me le signales.
2. Explore le code réel de la recherche actuelle et note ce que tu trouves (ne suppose rien) :
   - `backend/apps/search/` : `urls.py` (routes `search/`, `search/suggestions/`, `search/voice/`), `views/search.py`, `services/search_service.py`, `services/ranking.py`, `services/filters.py`, `models/search_log.py` ;
   - `backend/apps/business/models/offer.py` (modèle `Offer` : `profile`, `name`, `description`, `price_fcfa` nullable = « sur demande », `photos`, `catalog_product`) et le modèle `BusinessProfile` (état de validation, blocage, abonnement, zone/quartier) ;
   - `backend/apps/accounts/models/user.py` (`User.name` sert au « Bonjour <prénom> ») ;
   - la technique de flux temps réel déjà utilisée pour les appels (`backend/apps/calls/views/sessions.py`, `views/mixins.py`, `services/streams.py`, tests `tests/sse.py`) : **réutilise-la** pour le flux des résultats ;
   - le limiteur de la recherche (`DEFAULT_THROTTLE_RATES["search"]` dans `backend/config/settings/base.py`) ;
   - mobile : `mobile/lib/features/search/` (`presentation/screens/search_screen.dart`, `results_screen.dart`, `widgets/result_card.dart`, `offline_banner.dart`) ;
   - dashboard : `dashboard/src/modules/` (ou équivalent).
3. Fais-moi un **court rapport** (10 lignes max) de ce que tu as trouvé et des écarts avec ce prompt, **puis commence T180** sans attendre, sauf si un écart bloque.

### 1. Ce que je veux (décision D-33)

L'écran de recherche devient un **moteur de recherche** (comme Google, pas comme un chatbot) :

- La **zone de saisie est en haut** de l'écran, avec un bouton **« Chercher »**. Pas de zone de message en bas.
- L'utilisateur écrit une phrase naturelle, par exemple : *« je veux un cageot de tomates à 2000 francs l'unité, vendeur dans le quartier Domayo »*.
- Sous la barre : des **pastilles** de ce qui a été compris (ex. `Tomates` · `Cageot` · `2 000 F` · `Domayo`).
- Puis un message en gras : **« Bonjour <prénom>, voici les résultats de votre recherche. »** et une ligne « N résultats ».
- Puis les résultats arrivent **un par un, au fil de l'eau** (on n'attend pas la fin), jusqu'à **100**, classés du **plus proche** de la demande au **plus éloigné mais encore pertinent**.
- **Disposition (très important)** : les résultats **alternent** :
  1. un **petit paragraphe de texte libre écrit par l'IA**, posé sur le fond de l'écran, **en dehors de toute carte** (petite icône orange au début), qui présente le commerce qui suit ;
  2. puis la **carte du commerce, identique à la carte actuelle de l'application** (photo à gauche, nom, badge du quartier, bouton orange **Appeler**, bouton **Message**), **sans texte de description dans la carte** ;
  3. puis le paragraphe suivant, la carte suivante, etc.
  Exemple :
  > ✦ Premier résultat : Chez Aminatou vend des tomates en cageot à 2 000 F, avec livraison possible dans le quartier.
  > [carte Chez Aminatou]
  > ✦ Deuxième résultat : Marché Bio Hadjara propose des tomates fraîches au sac, un peu plus cher mais livré à domicile.
  > [carte Marché Bio Hadjara]
  > ✦ Vous pourriez aussi être intéressé par Tomates du Nord, dans un quartier voisin.
  > [carte Tomates du Nord]
  > ✦ … (paragraphe en cours d'écriture, curseur clignotant) puis une carte en chargement.
- Des intertitres discrets peuvent séparer les groupes : « Meilleure correspondance », « Peut aussi vous intéresser ».
- Barre de navigation du bas inchangée (Accueil, Carte, Forum, Profil). Couleur d'accent orange de l'application.

### 2. Choix techniques arrêtés

- **Option C** pour les textes :
  - pour **les 5 premiers** résultats : paragraphe **rédigé par l'IA** (Qwen) à partir **uniquement** des données de la fiche ;
  - pour **tous les autres** : paragraphe **court composé par un gabarit** à partir des données de la fiche, sans IA (ex. « Autre résultat : <nom> vend <produit> à <prix> F le <unité>, quartier <quartier>. »), préparé à l'avance et recalculé à chaque modification de la fiche.
- **Modèle de rédaction** : **Qwen2.5 0.5B**, libre, en local, servi par **Ollama** (`qwen2.5:0.5b`).
- **Modèle de vecteurs (embeddings)** : **`intfloat/multilingual-e5-small`** (licence MIT, multilingue) ; à comparer plus tard à **`bge-m3`** (vérifier sa licence sur sa fiche officielle avant usage). Ne prends pas `nomic-embed-text` (surtout anglais).
- **Base vectorielle** : l'extension **`pgvector`** dans le PostgreSQL existant (pas de nouvelle base). Index HNSW.
- **Seuil de charge** : au maximum **4 rédactions Qwen simultanées** (`LLM_MAX_PARALLEL=4`). Au-delà, les recherches suivantes reçoivent **immédiatement** les paragraphes de gabarit (version simple), **sans file d'attente ni message d'erreur**. Même bascule si Qwen dépasse le délai maximal.
- Tout est **remplaçable par un réglage** pour une migration future (autre modèle, API payante, autre base) : aucun nom de modèle ni adresse en dur.

### 3. Règles non négociables

1. **La liste vient exclusivement de la base.** L'IA n'ajoute, n'invente ni ne modifie aucun commerce, prix, unité, quartier, livraison.
2. **Contrôle automatique** de chaque paragraphe de Qwen : chaque prix, unité, nom de commerce et quartier cité doit exister dans la fiche ; sinon on remplace par le paragraphe de gabarit. Pas de mention de livraison si elle n'est pas renseignée.
3. **Prix, unité, quartier, secteur, état de la fiche = filtres exacts en SQL** (prix avec tolérance). Les vecteurs ne servent qu'au **sens** (« tomates » ≈ « légumes frais »).
4. **Aucun numéro de téléphone** (commerçant ou utilisateur), aucune pièce d'identité, aucune donnée interne dans l'index, dans les textes générés, dans le flux ni dans les journaux. Les appels continuent de passer par l'équipe NetBuis comme aujourd'hui.
5. Fiche **bloquée, rejetée, non validée ou supprimée** : jamais dans les résultats, retirée de l'index immédiatement.
6. À pertinence égale, les **abonnés passent d'abord** (comme la recherche actuelle).
7. **La recherche actuelle n'est pas supprimée.** Tout est derrière `SEARCH_AI_ENABLED=False` par défaut. Si l'IA ou le flux échoue : **repli** automatique sur la recherche actuelle, jamais d'écran vide.
8. **Jamais** lire, afficher ni copier `backend/.env` ; aucune clé, mot de passe ou jeton dans un fichier versionné, un test, un journal, un commit ou la conversation.
9. **Ne rien inventer** : ni version de paquet, ni API. Avant d'ajouter une dépendance (paquet Python `pgvector`, client Ollama, bibliothèque d'embeddings, paquet Flutter), **vérifie qu'elle existe et sa version**, et **demande-moi mon accord** en une phrase (nom, rôle, taille, alternative sans dépendance). Préfère un simple appel HTTP à l'API d'Ollama (`requests` est déjà présent) plutôt qu'un nouveau client.
10. Les **tests n'appellent jamais de vrai modèle** : faux fournisseurs (vecteurs et textes déterministes). Les vrais modèles ne servent qu'aux essais manuels et aux mesures (T186).
11. Pas de `git push`, `rm -rf`, `git reset --hard`, `git clean`. Réseau ou dépôt de paquets inaccessible : arrête-toi et dis-le, ne contourne pas.
12. Trois essais maximum sur une même erreur ; ensuite écris `logs/Txxx-blocage.md` et arrête-toi en me disant pourquoi.

### 4. Réglages (variables d'environnement, valeurs par défaut)

| Nom | Défaut | Rôle |
|---|---|---|
| `SEARCH_AI_ENABLED` | `False` | active la recherche intelligente |
| `EMBEDDING_PROVIDER` | `ollama` | `ollama` \| `local` \| `api` \| `fake` (tests) |
| `EMBEDDING_MODEL` | `multilingual-e5-small` | nom du modèle de vecteurs |
| `EMBEDDING_DIMENSIONS` | `384` | taille des vecteurs (à vérifier sur le modèle réel ; bge-m3 = 1024) |
| `LLM_PROVIDER` | `ollama` | `ollama` \| `api` \| `fake` (tests) |
| `LLM_MODEL` | `qwen2.5:0.5b` | modèle de rédaction |
| `OLLAMA_URL` | `http://localhost:11434` | adresse du serveur Ollama |
| `LLM_MAX_PARALLEL` | `4` | rédactions simultanées maximum |
| `LLM_TIMEOUT_SECONDS` | `6` | délai maximal par paragraphe |
| `LLM_PERSONALIZED_COUNT` | `5` | nombre de paragraphes rédigés par Qwen |
| `SEARCH_RESULT_LIMIT` | `100` | nombre maximal de résultats |
| `SEARCH_PRICE_TOLERANCE_PERCENT` | `20` | tolérance sur le prix |

Ajoute-les dans les réglages Django, dans le fichier d'exemple d'environnement s'il existe, et dans la documentation.

### 5. Données

- **Offre** : nouveau champ `unit` (liste fermée : `unite`, `kilo`, `sac`, `cageot`, `litre`, `lot`, `douzaine`, `tas`, `bassine`, `autre` ; libellés français). **Obligatoire à la création et à la modification d'une offre** via l'API ; **vide toléré** pour les offres existantes (migration sans valeur imposée).
- **Vecteurs** : table dédiée (dans `apps/search`), une ligne par commerce et par modèle : `profile`, `model_name`, `model_version`, `dimensions`, `vector`, `source_text_hash`, `updated_at`. Changement de modèle = **réindexation par lots, sans coupure** (l'ancien vecteur sert tant que le nouveau n'existe pas).
- **Texte indexé** d'un commerce : nom, secteur, quartier/ville, noms et descriptions des offres, unités, prix. **Rien d'autre** (test qui le prouve).
- **Paragraphe de gabarit** préparé : `facts_text` + `updated_at`, recalculé à chaque changement de la fiche ou de ses offres.
- **Mise à jour de l'index** : à chaque création / modification / validation / rejet / blocage / abonnement / suppression (signal + traitement léger ; s'il existe déjà un mécanisme de tâches de fond, réutilise-le, sinon une commande de rattrapage), plus une commande `python manage.py reindex_search [--model ...] [--batch-size ...]`.

### 6. Fonctionnement d'une recherche

1. **Interprétation par règles** (sans IA) : produit, prix (« 2000 », « 2 000 F », « 2000 francs », « 2 000 FCFA »), unité (et pluriels : cageots, sacs, kg…), quartier/ville connus (table des zones existante), secteur. L'IA n'intervient pas à cette étape au départ.
2. **Filtres exacts en SQL** (prix ± tolérance, unité, zone, secteur, fiche visible).
3. **Proximité de sens** : vecteur de la demande (préfixe `query: ` pour e5, `passage: ` pour les textes indexés — à vérifier sur la fiche du modèle) comparé aux vecteurs des commerces, avec `pgvector`.
4. **Classement** en trois groupes : **exact** (produit + prix + unité + quartier) → **proche** (un critère manque) → **peut vous intéresser** (même produit, autre prix ou quartier voisin) ; à l'intérieur : proximité de sens, puis abonnés d'abord ; coupe à `SEARCH_RESULT_LIMIT`.
5. **Paragraphes** : Qwen pour les `LLM_PERSONALIZED_COUNT` premiers (si le seuil de charge le permet), gabarit pour les autres ; contrôle automatique (règle 2) ; cache par demande normalisée.

### 7. Route et flux

`POST /api/search/smart/` — utilisateur connecté, même limiteur que la recherche écrite. Corps : `{ "q": "<phrase>", "zone": <optionnel> }`. Réponse **en flux**, avec la même technique que les flux des appels. Événements, dans l'ordre :

- `understood` : `{ "chips": [{"type": "product|price|unit|zone|sector", "label": "..."}], "greeting": "Bonjour <prénom>, voici les résultats de votre recherche.", "total": N }` (si le prénom est vide : « Bonjour, voici… ») ;
- `result` (répété jusqu'à 100) : `{ "rank": 1, "group": "exact|close|related", "intro": "<paragraphe>", "intro_source": "llm|template", "business": { …mêmes champs que la carte de la recherche actuelle, sans numéro… } }` ;
- `done` : `{ "count": N }` ;
- `fallback` : `{ "reason": "..." }` → le client bascule sur la recherche actuelle.

La première carte doit partir **sans attendre** Qwen : si son paragraphe n'est pas prêt, envoie le gabarit. Mets à jour le contrat OpenAPI s'il existe (`docs/api/openapi.yaml`).

### 8. Plan, dans l'ordre (une tâche validée = un commit `Txxx : titre`)

**T180 — Offres : unité** (backend). Terminé quand : champ `unit`, migration, validation (obligatoire à la création/modification), API et OpenAPI à jour, tests ; formulaire d'offre mobile et dashboard mis à jour si l'offre y est éditée.

**T181 — Interprétation de la demande par règles**. Terminé quand : service d'extraction ; **30 phrases d'essai** (français, tournures locales, fautes courantes) avec résultat attendu écrit, dans un fichier de données de test ; tests verts.

**T182 — Vecteurs** : `pgvector`, table, fournisseurs. Terminé quand : migration qui crée l'extension (et qui échoue avec un message clair si l'extension n'est pas installée sur le serveur PostgreSQL) ; fournisseurs `fake` / `ollama` derrière `EMBEDDING_PROVIDER` ; indexation automatique et retrait immédiat (tests) ; commande `reindex_search` par lots ; test « aucune donnée privée dans le texte indexé ».

**T183 — Recherche hybride et classement**. Terminé quand : trois groupes, abonnés d'abord à égalité, coupe à 100, fiches invisibles exclues ; repli sur la recherche actuelle si les vecteurs manquent ; tests de classement avec le faux fournisseur.

**T184 — Paragraphes et seuil de charge**. Terminé quand : `facts_text` recalculé à chaque changement ; fournisseur de rédaction `fake` / `ollama` derrière `LLM_PROVIDER` ; consigne envoyée à Qwen courte, en français, avec uniquement les données de la fiche, demandant **une seule phrase** ; contrôle automatique (règle 2) avec tests de phrases fausses rejetées ; `LLM_MAX_PARALLEL` (compteur fiable même avec plusieurs processus, ex. verrou PostgreSQL) et `LLM_TIMEOUT_SECONDS` avec bascule sans erreur (tests) ; cache.

**Tenue en charge (objectif : 1 000 personnes en même temps)** — à respecter dès T182 :
- le flux ne garde **aucune connexion à la base ouverte** pendant qu'il envoie les cartes (requêtes faites d'abord, puis envoi) ;
- **cache** du vecteur des demandes déjà vues (même phrase normalisée) et des résultats pendant quelques minutes ;
- calcul des vecteurs des demandes **par petits lots** quand plusieurs arrivent en même temps ;
- Qwen et le modèle de vecteurs tournent dans un service **séparé** de l'API (adresse `OLLAMA_URL`), pour qu'une surcharge de l'IA ne ralentisse ni les appels ni le reste de l'application ;
- au-delà du seuil `LLM_MAX_PARALLEL`, gabarit immédiat (déjà prévu).

**T185 — Flux `POST /api/search/smart/`** 🔒 (zone sensible : fais relire par un vérificateur indépendant s'il existe, sinon relis toi-même ligne par ligne). Terminé quand : événements `understood` / `result` / `done` / `fallback` ; première carte envoyée sans attendre Qwen (test) ; limiteur ; **aucun numéro de téléphone dans le flux** (test) ; `SEARCH_AI_ENABLED=False` → 404 ou repli (test) ; OpenAPI.

**T186 — Mesures** (je les lance sur mon PC puis sur le VPS ; prépare tout). Terminé quand : script de charge (`scripts/mesure_recherche/`) qui lance 1, 4, 8, 20, 50, 100, 500 et **1 000 recherches simultanées** (avec un jeu de 10 000 commerces simulés) et mesure : temps avant la première carte (objectif : moins de 2 s pour 95 % des recherches), temps total, erreurs, part de paragraphes Qwen vs gabarit, temps d'un vecteur, mémoire et processeur du serveur ; le palier où ça casse doit être écrit noir sur blanc ; script de comparaison `multilingual-e5-small` / `bge-m3` sur 20 phrases d'essai ; guide `docs/deployment/RECHERCHE_IA.md` : installer Ollama, `ollama pull qwen2.5:0.5b`, installer le modèle de vecteurs, installer `pgvector` dans PostgreSQL (local et VPS Docker), activer les réglages ; rapport `docs/verifications/T186.md` avec **les vrais chiffres ou « non mesuré »** (n'invente aucun chiffre).

**T187 — Mobile : écran de recherche intelligente**. Terminé quand : écran conforme au §1 (barre en haut + « Chercher », pastilles, « Bonjour <prénom>… », **paragraphe hors carte puis carte, en alternance**, cartes = widget de carte actuel **réutilisé sans description dedans**, paragraphe en cours avec curseur et carte squelette pendant le chargement, intertitres de groupes) ; lecture du flux au fil de l'eau ; repli sur la recherche actuelle ; bandeau hors connexion existant réutilisé ; accessibilité (lecteur d'écran : chaque paragraphe lu avant sa carte, boutons étiquetés) ; tests de widgets avec un **dépôt factice** qui simule le flux ; `flutter analyze` sans erreur.

**T189 — Mobile : hors connexion = les 10 derniers comptes de l'historique** (après T187). Le téléphone **ne stocke pas** les 100 résultats ni un index de comptes : il garde **seulement les 10 derniers comptes que l'utilisateur a consultés ou appelés**. Terminé quand :
- une petite base **SQLite** locale (vérifie d'abord si l'application a déjà un stockage local réutilisable ; sinon demande-moi avant d'ajouter un paquet) contient **au plus 10 comptes** : une seule liste, sans doublon, le plus récent en premier ; consulter ou appeler un 11ᵉ compte efface le plus ancien ;
- un compte entre dans la liste quand l'utilisateur **ouvre sa fiche** ou **touche Appeler** ;
- données **légères** uniquement : nom, secteur, quartier, petite photo (miniature), 3 offres maximum (nom, unité, prix), date de dernière consultation/appel ; **aucun numéro de téléphone** (test qui le prouve) ;
- **hors connexion**, l'écran de recherche affiche « Vos derniers commerces consultés » avec ces 10 cartes (même carte que d'habitude) et une recherche simple par mots dans ces 10 seulement ; les boutons Appeler et Message restent visibles mais affichent « Pas de connexion Internet » au toucher ;
- la liste est **effacée à la déconnexion** du compte (test) ;
- tests unitaires et de widgets ; `flutter analyze` sans erreur.

**T188 — Tableau de bord : réglage et suivi**. Terminé quand : écran réservé aux administrateurs complets : interrupteur, seuil `LLM_MAX_PARALLEL`, nombre de fiches indexées / non indexées, date de la dernière réindexation, bouton « réindexer », liste des recherches sans résultat ; tests.

### 9. Vérification de chaque tâche (toi-même, jamais sur la foi d'un rapport)

- Backend : `cd backend && source .venv/bin/activate && ruff check . && python manage.py makemigrations --check --dry-run && pytest -q`
- Dashboard : `cd dashboard && npm run typecheck && npm test && npm run build`
- Mobile : `cd mobile && flutter analyze && flutter test`
- `scripts/verifier_tache.sh` s'il existe.
- Sorties des commandes dans `logs/` (non versionné).
- Coche chaque critère « Terminé quand », mets à jour `docs/PROGRESS.md` (s'il existe), commit `Txxx : titre`.

### 10. Quand t'arrêter et me demander

- avant d'ajouter une dépendance (règle 9) ;
- à la fin de T185 (zone sensible) : montre-moi le résumé de la relecture ;
- si `pgvector` ou Ollama ne peut pas être installé sur ma machine : dis-moi exactement quoi installer ;
- à la fin de T189 : rapport final court (ce qui marche, ce qui est mesuré, ce qui ne l'est pas, ce que je dois tester sur mon téléphone).

Points encore ouverts (n'invente pas, laisse un réglage ou un `À COMPLÉTER`) : la liste complète des quartiers de Maroua ; la liste définitive des unités. (« Domayo », « AD » ou tout autre quartier cité dans ce prompt ne sont que des exemples.)

## FIN DU PROMPT

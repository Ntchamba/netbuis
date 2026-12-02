# Prompt : recherche intelligente NetBuis (D-33)

> À copier en entier dans une session Claude Code ouverte **à la racine du dossier NetBuis** sur le PC de Jeff.
> Ce prompt est autonome : il contient la décision, la spécification et le plan. La copie locale de Jeff peut différer du dépôt GitHub (modifications locales) : **lis d'abord le code réel** avant d'écrire quoi que ce soit.

---

## PROMPT (copier à partir d'ici)

Tu travailles sur **NetBuis**, une application d'annuaire de commerces locaux (Maroua, Cameroun) : backend **Django 5.2 + Django REST Framework + PostgreSQL** (`backend/`), application **Flutter** (`mobile/`), tableau de bord **React + Vite + TypeScript** (`dashboard/`). Je suis Jeff, le porteur du projet. Réponds-moi en **français**, simplement, sans jargon inutile.

Ta mission : construire la **recherche intelligente** décrite ci-dessous, **tâche par tâche (T181 → T189 ; T180 est annulée)**, en vérifiant chaque tâche avant de passer à la suivante.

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
3. Fais-moi un **court rapport** (10 lignes max) de ce que tu as trouvé et des écarts avec ce prompt, **puis commence T181** sans attendre, sauf si un écart bloque.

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
- Barre de navigation du bas inchangée (Accueil, Carte, Forum, Profil). Couleur d'accent orange de l'application. **Le détail du design est au §1bis.**

### 1bis. Design détaillé de l'écran (à respecter à la lettre)

**Références obligatoires** : `docs/design/README.md` (jetons), `docs/design/maquettes/Main.dc.html` (écran d'accueil et carte de résultat actuelle), `docs/spec/ACCESSIBILITE.md`, `mobile/lib/core/theme/` (`app_colors.dart`, `app_typography.dart`, `app_theme.dart`). **Utilise les couleurs et styles du thème existant (`AppColors`, `textTheme`), jamais de couleur en dur.** Les maquettes l'emportent sur ce texte s'il les contredit ; dis-le-moi.

**Couleurs (thème existant)**
- Thème **sombre par défaut** : fond `#0D0D0F`, cartes `#1B1B1E`, bordures `#2A2A2E`, texte `#FFFFFF`, texte secondaire `#9A9A9E`.
- Thème **clair** : fond `#F7F7F8`, cartes blanches ; texte et icônes d'accent en `#A85A00`, texte secondaire `#6B6B70` (contraste).
- **Accent orange `#F2942E`**, texte sur l'accent `#1A1200`. (L'image d'essai utilisait un autre orange : c'est celui du thème qui compte.)
- L'écran suit le thème du téléphone et la bascule de Profil, comme le reste de l'application.

**Typographie (styles existants)** : message d'accueil = `titleMedium` (16, gras 700) ; paragraphes de l'IA = `bodyMedium` (14) en texte principal ; intertitres de groupes = `bodySmall` (13) en texte secondaire ; libellés des pastilles et boutons = `labelLarge` (14, gras 700). Rien ne casse avec une police agrandie par le téléphone.

**Structure de l'écran, de haut en bas**
1. **En-tête fixe** (reste visible quand on fait défiler) :
   - champ de saisie arrondi (rayon 14), pleine largeur moins 16 px de marge de chaque côté, icône loupe à gauche, texte d'aide « Que cherchez-vous ? Ex. : un cageot de tomates à 2 000 F », **2 lignes maximum visibles** puis défilement dans le champ ;
   - bouton **micro** (recherche vocale existante) à l'intérieur du champ, à droite ;
   - bouton **« Chercher »** à droite du champ : fond accent, texte `#1A1200`, rayon 12–14, icône + mot, hauteur ≥ 48 dp. Sur écran étroit (< 360 px), le bouton passe **sous** le champ, en pleine largeur ;
   - la touche « Entrée / Rechercher » du clavier lance aussi la recherche ; le clavier se ferme au lancement ;
   - une croix pour vider le champ quand il contient du texte.
2. **Pastilles « compris »** sous le champ, après la recherche : fond accent à faible opacité, bordure accent, texte accent (thème clair : `#A85A00`), une icône par type (ce qui est cherché, prix, quartier, secteur). Elles **passent à la ligne** (pas de défilement horizontal, règle des maquettes). Toucher une pastille l'enlève et relance la recherche sans ce critère (une petite croix l'indique).
3. **Message d'accueil** : « Bonjour <prénom>, voici les résultats de votre recherche. » (sans prénom : « Bonjour, voici… »), puis une fine ligne de séparation avec « N résultats » au centre, en texte secondaire. Le nombre s'actualise pendant l'arrivée des résultats.
4. **Liste des résultats** (défilement vertical uniquement), en **alternance stricte** :
   - **Paragraphe de l'IA** : posé **directement sur le fond**, sans cadre ni fond de carte ; petite icône « étincelle » ✦ en accent au début (16 dp) ; marges : 16 px sur les côtés, 12 px au-dessus, 8 px sous le paragraphe ; 3 lignes maximum (au-delà : « … » et la suite visible au toucher) ;
   - **Carte du commerce** : **le widget de carte actuel de l'application, réutilisé tel quel** (photo à gauche, nom, badge du quartier, bouton **Appeler** plein accent, bouton **Message** à contour), **sans aucune description ajoutée dedans** ; 16 px d'espace sous la carte avant le paragraphe suivant ;
   - **Intertitres de groupes**, discrets, en texte secondaire, seulement au **début** de chaque groupe : « Meilleure correspondance » (groupe exact), « Proche de votre demande » (groupe proche), « Peut aussi vous intéresser » (groupe voisin). Un groupe vide n'a pas d'intertitre.
5. **Barre du bas** inchangée : Accueil · Carte · Forum · Profil, l'onglet actif en accent.

**Animation de l'arrivée des résultats (au fil du flux)**
- Le paragraphe apparaît en **fondu + léger glissement vers le haut** (200 ms), puis sa carte (200 ms, 80 ms après).
- Pendant qu'un paragraphe rédigé par l'IA arrive : **curseur clignotant** à la fin du texte. Le texte s'affiche d'un coup quand il est complet (pas d'effet « machine à écrire » obligatoire, mais permis s'il ne ralentit rien).
- **Squelette de chargement** sous le dernier résultat : 2 lignes grises animées (effet « brillance ») pour le prochain paragraphe + une carte grise de la taille d'une vraie carte, tant que le flux n'est pas fini.
- **Ne jamais faire sauter la liste** : si l'utilisateur a fait défiler vers le bas, les nouveaux résultats s'ajoutent en dessous sans le ramener en haut.
- Si le téléphone a activé « réduire les animations » : aucune animation, affichage direct.
- Fin du flux : le squelette disparaît, une ligne « Fin des résultats » en texte secondaire.

**Les 10 premiers résultats d'abord, puis la suite** : la liste affiche les résultats au fil du flux ; au-delà de **20 cartes affichées**, les suivantes restent en mémoire et un bouton « Voir plus de résultats » (pleine largeur, contour accent) ajoute les 20 suivantes, jusqu'à 100. (Évite une liste interminable pour les petits téléphones.)

**États de l'écran**
- **Avant la recherche** (écran vide) : sous la barre, « Vos derniers commerces consultés » (les 10 de l'historique, T189) puis les catégories existantes de l'accueil si l'écran les avait.
- **Recherche en cours, rien encore reçu** : pastilles en squelette + message « Je cherche pour vous… » avec une petite animation de points, en moins de 300 ms après le toucher.
- **Aucun résultat** : illustration simple (icône loupe), « Je n'ai trouvé aucun commerce pour cette demande. », deux boutons : « Élargir la recherche » (retire le prix et le quartier) et « Parler à quelqu'un » (raccourci d'appel vers l'équipe NetBuis existant).
- **Repli** (événement `fallback` ou erreur) : la recherche actuelle s'affiche **sans message d'erreur technique** ; au plus une petite ligne « Résultats simples affichés ».
- **Hors connexion** : bandeau hors connexion existant (`offline_banner.dart`) + « Vos derniers commerces consultés » (T189). Appeler / Message → « Pas de connexion Internet ».
- **Trop de recherches** (limiteur, code 429) : « Vous cherchez très vite. Réessayez dans quelques secondes. »

**Comportements**
- Toucher la carte (hors boutons) ouvre la fiche du commerce, comme aujourd'hui ; revenir conserve la liste et la position de défilement.
- Appeler et Message gardent **exactement** leur comportement actuel (aucun numéro affiché).
- Une nouvelle recherche **annule** le flux précédent (pas de mélange de résultats).
- Tirer vers le bas en haut de la liste relance la même recherche.
- Le texte de la recherche reste dans le champ après l'envoi, pour pouvoir le corriger.

**Accessibilité (`docs/spec/ACCESSIBILITE.md`)**
- Cibles tactiles ≥ 48 dp, contraste ≥ 4,5:1, rien ne casse à 360 px de large.
- Lecteur d'écran : chaque **paragraphe est lu avant sa carte** ; chaque carte annonce « nom, quartier, bouton Appeler, bouton Message » ; les nouveaux résultats sont annoncés poliment (« 5 nouveaux résultats ») sans couper la lecture.
- **Écoute à voix haute** : un petit bouton haut-parleur à droite du message d'accueil lit le paragraphe de l'IA et le nom du commerce, résultat par résultat (synthèse vocale du téléphone, comme les autres textes longs de l'application).
- Les pastilles sont lues avec leur type (« Prix : 2 000 francs »).

**À livrer avec T187** : 4 captures d'écran (thème sombre, thème clair, état « aucun résultat », état hors connexion) dans `docs/verifications/T187/`, et un test de widget qui vérifie l'alternance paragraphe → carte et l'absence de texte de description à l'intérieur de la carte.

### 2. Choix techniques arrêtés

- **Option C** pour les textes :
  - pour **les 5 premiers** résultats : paragraphe **rédigé par l'IA** (Qwen) à partir **uniquement** des données de la fiche ;
  - pour **tous les autres** : paragraphe **court composé par un gabarit** à partir des données de la fiche, sans IA (ex. « Autre résultat : <nom du commerce> propose « <nom de l'offre> » à <prix> F, quartier <quartier>. » ; sans prix : « prix sur demande »), préparé à l'avance et recalculé à chaque modification de la fiche.
- **Modèle de rédaction** : **Qwen2.5 0.5B**, libre, en local, servi par **Ollama** (`qwen2.5:0.5b`).
- **Modèle de vecteurs (embeddings)** : **`intfloat/multilingual-e5-small`** (licence MIT, multilingue) ; à comparer plus tard à **`bge-m3`** (vérifier sa licence sur sa fiche officielle avant usage). Ne prends pas `nomic-embed-text` (surtout anglais).
- **Base vectorielle** : l'extension **`pgvector`** dans le PostgreSQL existant (pas de nouvelle base). Index HNSW.
- **Seuil de charge** : au maximum **4 rédactions Qwen simultanées** (`LLM_MAX_PARALLEL=4`). Au-delà, les recherches suivantes reçoivent **immédiatement** les paragraphes de gabarit (version simple), **sans file d'attente ni message d'erreur**. Même bascule si Qwen dépasse le délai maximal.
- Tout est **remplaçable par un réglage** pour une migration future (autre modèle, API payante, autre base) : aucun nom de modèle ni adresse en dur.

### 3. Règles non négociables

1. **La liste vient exclusivement de la base.** L'IA n'ajoute, n'invente ni ne modifie aucun commerce, offre, prix, quartier, livraison.
2. **Contrôle automatique** de chaque paragraphe de Qwen : chaque prix, nom d'offre, nom de commerce et quartier cité doit exister dans la fiche ou ses offres ; sinon on remplace par le paragraphe de gabarit. Pas de mention de livraison si elle n'est pas renseignée.
3. **La recherche par le sens se fait offre par offre.** Chaque **offre** de la vue Offre (ce que le commerçant propose, écrit librement : « un cageot de tomates à 2 000 F », « un ordinateur portable à 150 000 F ») a son propre vecteur, comparé à la demande du client. **Aucun champ « unité » n'est ajouté** : l'unité (cageot, kilo, sac…) reste dans le texte libre de l'offre, et c'est la proximité de sens qui la prend en compte. Le **quartier/ville**, le **secteur** et l'**état de la fiche** sont des filtres SQL ; le **prix demandé**, s'il est donné, sert à **classer** (offres au prix le plus proche d'abord, avec le champ `price_fcfa` existant), pas à exclure.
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

- **Offre : aucun changement du modèle.** Pas de champ unité ni d'autre champ. On utilise les champs existants de la vue Offre (`name`, `description`, `price_fcfa` — vide = « sur demande » —, `catalog_product` s'il existe) et le commerce auquel l'offre appartient.
- **Vecteurs** : table dédiée (dans `apps/search`), une ligne **par offre** et par modèle : `offer`, `profile` (pour filtrer vite), `model_name`, `model_version`, `dimensions`, `vector`, `source_text_hash`, `updated_at`. Changement de modèle = **réindexation par lots, sans coupure** (l'ancien vecteur sert tant que le nouveau n'existe pas).
- **Texte indexé, pour chaque offre** : nom de l'offre, description de l'offre, prix (« 2 000 F » ou « prix sur demande »), puis, pour le contexte, nom du commerce, secteur, quartier/ville. **Rien d'autre** (test qui le prouve). Un commerce **sans offre** reçoit un vecteur à partir de son nom, secteur et description, pour rester trouvable.
- **Paragraphe de gabarit** préparé : `facts_text` + `updated_at`, recalculé à chaque changement de la fiche ou de ses offres.
- **Mise à jour de l'index** : à chaque création / modification / suppression d'une **offre**, et à chaque modification / validation / rejet / blocage / abonnement / suppression du **commerce** (signal + traitement léger ; s'il existe déjà un mécanisme de tâches de fond, réutilise-le, sinon une commande de rattrapage), plus une commande `python manage.py reindex_search [--model ...] [--batch-size ...]`.

**Offres nombreuses et très descriptives (Jeff, 2026-12-02)** : un commerce peut avoir **autant d'offres qu'il veut** (comme les produits) et chaque offre peut être **longue et détaillée**. Conséquences :
- **n'ajoute aucune limite** au nombre d'offres par commerce ; vérifie qu'il n'en existe pas dans ce dossier (modèle, serializer, mobile, dashboard) et, s'il y en a une, **signale-la-moi** sans la retirer de toi-même ;
- **chaque offre est indexée séparément** (son propre vecteur) ; modifier une offre ne réindexe **que cette offre** ;
- **description longue** : si le texte d'une offre dépasse ce que le modèle de vecteurs accepte (environ 512 jetons pour `multilingual-e5-small`, à vérifier sur sa fiche), découpe-le en **morceaux qui se chevauchent un peu**, un vecteur par morceau ; c'est le morceau le plus proche qui compte pour l'offre ;
- **un commerce n'apparaît qu'une fois** dans les résultats, classé selon **sa meilleure offre** ; si une 2ᵉ et une 3ᵉ offre du même commerce sont aussi proches de la demande, le paragraphe peut les citer (« propose aussi… »), **au plus 3 offres**, toujours tirées de la base ;
- volume : prévois des **centaines de milliers de vecteurs** (ex. 10 000 commerces × 20 offres) ; le test de charge (T186) doit utiliser des commerces simulés avec **5 à 50 offres chacun**, dont des descriptions longues.

### 6. Fonctionnement d'une recherche

1. **Interprétation par règles** (sans IA) : ce qui est cherché (le reste de la phrase, gardé tel quel pour le vecteur), prix (« 2000 », « 2 000 F », « 2000 francs », « 2 000 FCFA »), quartier/ville connus (table des zones existante), secteur. On n'extrait pas d'unité : elle reste dans le texte cherché. L'IA n'intervient pas à cette étape au départ.
2. **Filtres SQL** : zone, secteur, fiche visible (validée, non bloquée, non supprimée).
3. **Proximité de sens** : vecteur de la demande (préfixe `query: ` pour e5, `passage: ` pour les textes indexés — à vérifier sur la fiche du modèle) comparé aux vecteurs **des offres**, avec `pgvector` ; on garde la **meilleure offre de chaque commerce** (un commerce n'apparaît qu'une fois, avec l'offre qui correspond le mieux, qui sert au paragraphe).
4. **Classement** en trois groupes : **exact** (offre très proche par le sens + prix proche du prix demandé + bon quartier) → **proche** (un de ces points manque) → **peut vous intéresser** (offre de sens voisin, autre prix ou quartier voisin) ; à l'intérieur : proximité de sens, puis écart de prix, puis abonnés d'abord ; les seuils sont des réglages ; coupe à `SEARCH_RESULT_LIMIT`.
5. **Paragraphes** : Qwen pour les `LLM_PERSONALIZED_COUNT` premiers (si le seuil de charge le permet), gabarit pour les autres ; contrôle automatique (règle 2) ; cache par demande normalisée.

### 7. Route et flux

`POST /api/search/smart/` — utilisateur connecté, même limiteur que la recherche écrite. Corps : `{ "q": "<phrase>", "zone": <optionnel> }`. Réponse **en flux**, avec la même technique que les flux des appels. Événements, dans l'ordre :

- `understood` : `{ "chips": [{"type": "query|price|zone|sector", "label": "..."}], "greeting": "Bonjour <prénom>, voici les résultats de votre recherche.", "total": N }` (si le prénom est vide : « Bonjour, voici… ») ;
- `result` (répété jusqu'à 100) : `{ "rank": 1, "group": "exact|close|related", "intro": "<paragraphe>", "intro_source": "llm|template", "business": { …mêmes champs que la carte de la recherche actuelle, sans numéro… } }` ;
- `done` : `{ "count": N }` ;
- `fallback` : `{ "reason": "..." }` → le client bascule sur la recherche actuelle.

La première carte doit partir **sans attendre** Qwen : si son paragraphe n'est pas prêt, envoie le gabarit. Mets à jour le contrat OpenAPI s'il existe (`docs/api/openapi.yaml`).

### 8. Plan, dans l'ordre (une tâche validée = un commit `Txxx : titre`)

**T180 — ANNULÉE** (Jeff, 2026-12-02) : on n'ajoute **pas** de champ unité aux offres. Si un champ `unit` a déjà été ajouté dans ce dossier, applique d'abord le prompt de correction `docs/PROMPT_CORRECTION_SANS_UNITE.md`.

**T181 — Interprétation de la demande par règles**. Terminé quand : service d'extraction ; **30 phrases d'essai** (français, tournures locales, fautes courantes) avec résultat attendu écrit, dans un fichier de données de test ; tests verts.

**T182 — Vecteurs** : `pgvector`, table, fournisseurs. Terminé quand : vecteurs **par offre** (et pour les commerces sans offre) ; migration qui crée l'extension (et qui échoue avec un message clair si l'extension n'est pas installée sur le serveur PostgreSQL) ; fournisseurs `fake` / `ollama` derrière `EMBEDDING_PROVIDER` ; indexation automatique et retrait immédiat (tests) ; commande `reindex_search` par lots ; test « aucune donnée privée dans le texte indexé ».

**T183 — Recherche hybride et classement**. Terminé quand : un commerce une seule fois (sa meilleure offre), trois groupes, prix demandé utilisé pour classer et non pour exclure, abonnés d'abord à égalité, coupe à 100, fiches invisibles exclues ; repli sur la recherche actuelle si les vecteurs manquent ; tests de classement avec le faux fournisseur.

**T184 — Paragraphes et seuil de charge**. Terminé quand : `facts_text` recalculé à chaque changement ; fournisseur de rédaction `fake` / `ollama` derrière `LLM_PROVIDER` ; consigne envoyée à Qwen courte, en français, avec uniquement les données de la fiche, demandant **une seule phrase** ; contrôle automatique (règle 2) avec tests de phrases fausses rejetées ; `LLM_MAX_PARALLEL` (compteur fiable même avec plusieurs processus, ex. verrou PostgreSQL) et `LLM_TIMEOUT_SECONDS` avec bascule sans erreur (tests) ; cache.

**Tenue en charge (objectif : 1 000 personnes en même temps)** — à respecter dès T182 :
- le flux ne garde **aucune connexion à la base ouverte** pendant qu'il envoie les cartes (requêtes faites d'abord, puis envoi) ;
- **cache** du vecteur des demandes déjà vues (même phrase normalisée) et des résultats pendant quelques minutes ;
- calcul des vecteurs des demandes **par petits lots** quand plusieurs arrivent en même temps ;
- Qwen et le modèle de vecteurs tournent dans un service **séparé** de l'API (adresse `OLLAMA_URL`), pour qu'une surcharge de l'IA ne ralentisse ni les appels ni le reste de l'application ;
- au-delà du seuil `LLM_MAX_PARALLEL`, gabarit immédiat (déjà prévu).

**T185 — Flux `POST /api/search/smart/`** 🔒 (zone sensible : fais relire par un vérificateur indépendant s'il existe, sinon relis toi-même ligne par ligne). Terminé quand : événements `understood` / `result` / `done` / `fallback` ; première carte envoyée sans attendre Qwen (test) ; limiteur ; **aucun numéro de téléphone dans le flux** (test) ; `SEARCH_AI_ENABLED=False` → 404 ou repli (test) ; OpenAPI.

**T186 — Mesures** (je les lance sur mon PC puis sur le VPS ; prépare tout). Terminé quand : script de charge (`scripts/mesure_recherche/`) qui lance 1, 4, 8, 20, 50, 100, 500 et **1 000 recherches simultanées** (avec un jeu de 10 000 commerces simulés ayant chacun 5 à 50 offres, dont des descriptions longues) et mesure : temps avant la première carte (objectif : moins de 2 s pour 95 % des recherches), temps total, erreurs, part de paragraphes Qwen vs gabarit, temps d'un vecteur, mémoire et processeur du serveur ; le palier où ça casse doit être écrit noir sur blanc ; script de comparaison `multilingual-e5-small` / `bge-m3` sur 20 phrases d'essai ; guide `docs/deployment/RECHERCHE_IA.md` : installer Ollama, `ollama pull qwen2.5:0.5b`, installer le modèle de vecteurs, installer `pgvector` dans PostgreSQL (local et VPS Docker), activer les réglages ; rapport `docs/verifications/T186.md` avec **les vrais chiffres ou « non mesuré »** (n'invente aucun chiffre).

**T187 — Mobile : écran de recherche intelligente**. Terminé quand : écran conforme au §1 et au **§1bis (design détaillé, états, animations, accessibilité, captures)** (barre en haut + « Chercher », pastilles, « Bonjour <prénom>… », **paragraphe hors carte puis carte, en alternance**, cartes = widget de carte actuel **réutilisé sans description dedans**, paragraphe en cours avec curseur et carte squelette pendant le chargement, intertitres de groupes) ; lecture du flux au fil de l'eau ; repli sur la recherche actuelle ; bandeau hors connexion existant réutilisé ; accessibilité (lecteur d'écran : chaque paragraphe lu avant sa carte, boutons étiquetés) ; tests de widgets avec un **dépôt factice** qui simule le flux ; `flutter analyze` sans erreur.

**T189 — Mobile : hors connexion = les 10 derniers comptes de l'historique** (après T187). Le téléphone **ne stocke pas** les 100 résultats ni un index de comptes : il garde **seulement les 10 derniers comptes que l'utilisateur a consultés ou appelés**. Terminé quand :
- une petite base **SQLite** locale (vérifie d'abord si l'application a déjà un stockage local réutilisable ; sinon demande-moi avant d'ajouter un paquet) contient **au plus 10 comptes** : une seule liste, sans doublon, le plus récent en premier ; consulter ou appeler un 11ᵉ compte efface le plus ancien ;
- un compte entre dans la liste quand l'utilisateur **ouvre sa fiche** ou **touche Appeler** ;
- données **légères** uniquement : nom, secteur, quartier, petite photo (miniature), 3 offres maximum (nom, prix), date de dernière consultation/appel ; **aucun numéro de téléphone** (test qui le prouve) ;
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

Points encore ouverts (n'invente pas, laisse un réglage ou un `À COMPLÉTER`) : la liste complète des quartiers de Maroua. (« Domayo », « AD » ou tout autre quartier cité dans ce prompt ne sont que des exemples.)

## FIN DU PROMPT

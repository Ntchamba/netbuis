# Décisions et points ouverts — à relire par Jeff

> **Règle pour l'orchestrateur** : une décision « ouverte » ne bloque jamais le travail. On applique la **valeur par défaut** indiquée, on l'écrit dans la colonne « Valeur appliquée », et on la signale à Jeff dans le rapport de la tâche. Jeff peut changer d'avis à tout moment en modifiant ce fichier : l'orchestrateur ouvre alors une tâche corrective.
> Ce fichier **l'emporte** sur `TASKS_PAR_AGENT.md` et `plan-*.md` quand ils se contredisent.

| Id | Sujet | Défaut retenu (recommandé) | Statut | Valeur appliquée |
|---|---|---|---|---|
| D-01 | Jeton de rafraîchissement du **dashboard** | Cookie `HttpOnly` + `SameSite=Lax`, route `POST /api/auth/refresh/` lisant le cookie ; le **mobile** envoie `{"refresh": …}` dans le corps ; jeton d'accès toujours en mémoire côté dashboard | défaut retenu | Cookie HttpOnly + SameSite=Lax (dashboard), corps JSON (mobile) ; appliqué en T007 (T005, 2026-10-11) |
| D-02 | Fournisseur de SMS (code OTP) | Interface `SmsBackend` ; `console_backend` en développement ; fournisseur réel choisi par Jeff (recommandation : API SMS d'Orange, voir `comparatif-fournisseurs-sms-otp-cameroun-netbuis.md` dans le Projet). **Aucune clé n'est demandée avant la fin des tâches sans SMS réel** | défaut retenu | `console_backend` en dev ; fournisseur réel quand Jeff donne la clé (T005, 2026-10-11) |
| D-03 | Quota d'appels gratuits tant que les paiements n'existent pas | **Aucun quota** (`CREDITS_ENABLED=False`) : seule la limite anti-aspiration s'applique. Le code du quota existe derrière l'interrupteur et est testé | décidé par défaut | Aucun quota, `CREDITS_ENABLED=False` (déjà dans `config/settings/base.py`) (T005, 2026-10-11) |
| D-04 | Maquettes contre l'ancien cahier | **Les maquettes l'emportent** : thème sombre/clair, accent orange `#F2942E`, onglets Accueil · Carte · Forum · Profil, forum = fil de publications de commerçants + commentaires, 5 types de compte business, hiérarchie de zones, RBAC. Les « produits très sollicités » sont une **bande sur l'Accueil**, pas un onglet | décidé (Jeff peut s'y opposer) | |
| D-05 | Limites anti-aspiration des numéros | 5 appels / minute et 50 / jour par compte (réglables dans `PlatformSetting`) | valeur d'essai | 5/min, 50/jour, réglables dans `PlatformSetting` (T008b) (T005, 2026-10-11) |
| D-06 | Coordonnées du support (WhatsApp, téléphone, e-mail) | Variables de configuration avec la valeur `À REMPLACER` ; l'e-mail `support@netbuis.cm` des maquettes est **fictif** | à fournir par Jeff | `À REMPLACER` en attendant (T005, 2026-10-11) |
| D-07 | Honnêteté sur le numéro | Textes : « NetBuis n'affiche jamais le numéro. Votre téléphone peut cependant l'afficher pendant l'appel et le garder dans son journal d'appels. Sur iPhone, le système demande une confirmation qui montre le numéro. » à utiliser dans l'Onboarding (2ᵉ diapositive) et la FAQ. iOS : `tel://` avec confirmation système, accepté | décidé | |
| D-08 | Modification d'un compte business déjà validé | Description et photos : sans nouvelle validation. Nom, type, zone : retour en `en_attente_validation` (le numéro ancré est celui du compte vérifié : il n'est pas modifiable par le client) | valeur par défaut | précisé en T026c (2026-10-19) |
| D-09 | Suppression d'un compte | **Suppression douce**, aussi pour la suppression faite par l'utilisateur lui-même (`DELETE /me/`) ; jamais d'effacement définitif depuis le dashboard ; un numéro supprimé qui se reconnecte reçoit « contactez le support » | décidé (recommandation de la spec) | |
| D-10 | Forme juridique pour le type « Structure » (point X) | Non demandée en v1 | valeur par défaut | |
| D-11 | Seuil d'appels quotidiens qui déclenche la proposition d'abonnement | `10` **uniquement comme valeur technique d'essai** (le Projet précise qu'aucun chiffre n'est choisi) ; réglable dans le dashboard ; Jeff doit le fixer avant la mise en service | à confirmer | 10 (valeur d'essai) (T005, 2026-10-11) |
| D-12 | Plafonds | 3 sous-catégories / rayons / spécialités et 5 publications actives sans abonnement | 3 confirmé, 5 à confirmer | 3 et 5 (T005, 2026-10-11) |
| D-13 | Règle de la carte (point Y) | « Enregistrés » = profil `actif` rattaché à `ville_village` ou `quartier` | interprétation à confirmer | `actif` + `ville_village` ou `quartier` (T005, 2026-10-11) |
| D-14 | Premier administrateur | Créé en ligne de commande (`createsuperuser`) puis `is_admin=True` + groupe « Administrateur complet » ; les autres sont créés depuis le dashboard | décidé | |
| D-15 | Mot de passe PostgreSQL | Uniquement dans `backend/.env` (non versionné) et jamais dans un exemple, un test, un journal, un commit ou une conversation | décidé | |
| D-16 | Reporté | Paiements (CamPay, crédits, abonnements payants, paiements sortants), déploiement, publication Play Store, équipe/parrainage, commandes, notifications push, impression, GPS | décidé | |
| D-17 | Stockage des photos et pièces | Dossier local en développement derrière l'interface `StorageService` ; stockage compatible S3 plus tard. CNI et diplôme : espace privé, URL temporaire pour l'admin seulement | décidé | |
| D-19 | Accueil | Avant toute recherche : les commerces de la ville choisie (abonnés d'abord). Puces = secteurs de l'API. **Pas** de promotion plein écran après une recherche (la maquette en montre trois : jugé intrusif) ; seule la bannière « Aidez NetBuis à grandir » reste. Bouton « Appeler » sans prix tant que `CREDITS_ENABLED=False` | décidé par défaut | |
| D-20 | Contraste du thème clair | Texte/icônes d'accent `#A85A00`, texte secondaire `#6B6B70` en clair ; boutons inchangés | décidé par défaut | |
| D-21 | Lecture vocale (« 🔊 Écouter ») | Synthèse vocale du téléphone (`flutter_tts`) ; sans voix française installée, les boutons sont masqués | décidé par défaut | |
| D-22 | Choix de la ligne Orange/MTN | Redemandé à chaque appel (pas de mémorisation) | décidé par défaut | |
| D-23 | Badge « Abonné » public | Non (point ouvert du Projet) ; l'abonné est seulement placé en premier | décidé par défaut | |
| D-24 | Numéro affiché dans le dashboard | Masqué dans les listes (comme les maquettes) ; complet seulement dans la page de détail, pour l'Administrateur complet | décidé par défaut | |
| D-18 | Numéros de test | Les données de démonstration utilisent `6 00 00 00 XX` et des noms visiblement fictifs | décidé | |
| D-25 | Appels | **Les appels passent par Jitsi vers l'équipe NetBuis** (administrateurs sur le tableau de bord), plus par le téléphone ni vers les commerçants. Spéc. : `docs/spec/APPELS_JITSI.md` | décidé par Jeff le 2026-10-22 | remplace `docs/spec/APPELS.md` |
| D-26 | Latence | Sonnerie sur le tableau de bord en moins d'une seconde après le clic (p95), mesurée côté serveur par un test automatisé | décidé par Jeff le 2026-10-22 | cible serveur < 250 ms |
| D-27 | Recherche par nom | La recherche trouve aussi un commerce par son **nom** | décidé par Jeff le 2026-10-22 | tâche T041b |
| D-28 | Hébergement de Jitsi | JaaS (8x8) ou Jitsi auto-hébergé sur un serveur avec UDP | **à décider par Jeff** | code compatible avec les deux |
| D-29 | Paiements CamPay (packs de crédits) | **Restent prévus**, toujours reportés (V08) ; l'accroche du quota passe de `initiate` à la création d'une session d'appel ; **à décider par Jeff : ce qu'achète un pack avec les appels vers l'équipe** | confirmé par Jeff le 2026-10-22 ; question Q7 ouverte | aucun débit tant que non tranché |

## Données à fournir par Jeff (le projet ne les invente pas)

| Donnée | Utilisée à partir de | En attendant |
|---|---|---|
| Liste des villes/villages et quartiers desservis (au moins Maroua et ses quartiers) | T020 | 4 quartiers vus dans les maquettes |
| Sous-catégories des secteurs non détaillés dans la spec (Pharmacie & Santé, Mode & Beauté, Électronique & Informatique, Immobilier, Agriculture & Élevage) | T021 | « Autre » seulement, signalé « à compléter » |
| Liste de produits du catalogue et synonymes | T021, T040 | petit jeu de départ dans `seed_referentials` |
| Clé du fournisseur SMS | T006 (réel) | console |
| Coordonnées du support | T101 | `À REMPLACER` |
| Textes légaux (conditions, confidentialité) | T100 | texte provisoire `À REMPLACER` |

## Interrupteurs de configuration

| Nom | Défaut | Où il est lu | Effet |
|---|---|---|---|
| `CREDITS_ENABLED` | `False` | backend (`settings`) et `/api/me/` ; mobile via `/me/` | quota d'appels, crédits, prix sur le bouton Appeler : masqués ou inactifs |
| `TEAM_ENABLED` | `False` | backend (`settings`) ; mobile `core/config/feature_flags.dart` (T004) ; dashboard `VITE_TEAM_ENABLED` | équipe NetBuis, parrainage : bannières, onglets, textes masqués |
| `USE_FAKE_API` | `false` | mobile (`--dart-define`) | dépôts factices |
| `VITE_USE_MOCKS` | `false` | dashboard | données factices |

Un statut **« ouvert »** signifie : Jeff n'a pas répondu, le défaut s'applique et reste modifiable. **« décidé par défaut »** : choix de l'orchestrateur, modifiable. **« décidé »** : choix de Jeff ou imposé par un document du Projet.

## D-30 — Le numéro du commerce visé s'affiche sur le tableau de bord pendant l'appel (2026-10-22)
Jeff : le numéro de téléphone doit figurer sur le tableau de bord pendant l'appel, celui du commerce visé ET celui de l'utilisateur qui appelle. Il est visible seulement par le membre de l'équipe qui a décroché, tant que l'appel est en cours (route dédiée de T132b), jamais dans la sonnerie, la liste, l'historique, les journaux ni l'application mobile. Remplace, pour cette seule route, la règle « aucune route ne renvoie le numéro d'un commerçant ».

## D-31 — Les appels passent d'abord par du WebRTC direct avec coturn, Jitsi gardé en parallèle (2026-11-21)
Jeff : « on est d'abord sur le WebRTC ». Constat qui motive le choix (pour un appel à DEUX : application ↔ agent) : le WebRTC direct se connecte plus vite que Jitsi (pas de salle à préparer ; l'appelant prépare son offre pendant que ça sonne) et charge peu le serveur ; la signalisation (échange des descriptions d'appel) passe par les flux temps réel déjà en place ; **coturn** (TURN) relaie le son quand le réseau bloque la connexion directe. Limites assumées : uniquement des appels à deux (pas de conférence, pas d'enregistrement) ; les cas réseau difficiles sont à tester. Conséquences : (1) un réglage `CALL_ENGINE` (`webrtc` ou `jitsi`) permet de comparer et de revenir à Jitsi ; (2) Jitsi (D-25, D-28) reste disponible, pas retiré avant les mesures ; (3) la décision D-25 « tout passe par l'équipe, numéros D-30 » ne change pas ; (4) l'appel vers un vrai téléphone (SIP trunk, FreeSWITCH, fournisseur de téléphonie) reste une étape ultérieure, à décider après mesures. Spécification : `docs/spec/APPELS_WEBRTC.md`.

## D-32 — Pas de SMS pour l'instant ; une application de contrats à part (2026-11-27)
Jeff : « on n'a pas d'opérateur de messagerie pour envoyer des codes : on ne le fera pas pour le moment ; on utilisera des mots de passe et le numéro ». Conséquences : (1) la connexion des utilisateurs de NetBuis par code SMS (D-02, non codé) est suspendue ; la connexion par **numéro + mot de passe** reste à spécifier (tâche à part, avec l'accord de Jeff sur les règles : création, oubli, vérification du numéro) ; (2) pour les contrats avec les commerçants du Grand Marché, une **application de contrats autonome** (`contrats/`, tâche T160) : modèle de contrat par défaut, signature du commerçant au doigt, PDF numéroté, envoi par le partage WhatsApp du téléphone vers le numéro de Jeff qui le transmet lui-même au commerçant ; données conservées seulement sur le téléphone, verrouillées par un mot de passe local ; aucun code SMS. Le modèle de contrat reste un BROUILLON à faire relire par un juriste (`docs/legal/CONTRAT_COMMERCANT_MODELE.md`).

## D-33 — Recherche intelligente : moteur de recherche à IA locale, résultats affichés au fil de l'eau (2026-12-02)
Jeff : remplacer la barre de recherche par un écran de type moteur de recherche (la zone de saisie reste **en haut**, pas en bas comme un chatbot). Après « Chercher », une IA comprend la demande en langage naturel, retrouve les 100 comptes les plus proches (base vectorielle), et les affiche **un par un, au fur et à mesure**, avec les mêmes fiches que l'application (photo, nom, boutons Appeler et Message) et une courte description entre elles ; en tête : « Bonjour <prénom>, voici les résultats de votre recherche ». Choix : **option C** (descriptions factuelles préparées à l'avance pour toute la liste + phrase personnalisée par l'IA pour les premières fiches seulement) ; modèles **libres et locaux** : rédaction **Qwen2.5 0.5B** (via Ollama), vecteurs `multilingual-e5-small` à comparer à `bge-m3` ; **seuil de 4 rédactions simultanées** (`LLM_MAX_PARALLEL=4`) : au-delà, les recherches suivantes reçoivent la version factuelle simple, sans attente. Quartier et état de la fiche restent des filtres ; le sens se compare offre par offre. L'IA n'invente jamais un commerce, un prix ni une unité. Tout est derrière des réglages (`EMBEDDING_PROVIDER`, `LLM_PROVIDER`, noms de modèles) pour pouvoir changer de modèle ou passer à une API plus tard ; chaque vecteur porte le nom du modèle qui l'a produit (réindexation par lots). **Pas de champ unité** sur les offres (Jeff, 2026-12-02, annule le défaut précédent) : la recherche par le sens compare la demande à **chaque offre** telle que le commerçant l'a écrite (« un cageot de tomates à 2 000 F »), avec le quartier et les autres critères ; le prix sert à classer. Le texte de l'IA est un paragraphe **entre** les cartes, pas dans la carte. **Hors connexion** : le téléphone garde seulement les **10 derniers comptes consultés ou appelés** (SQLite, données légères, sans numéro), pas d'index de 100 ou 2 000 comptes (Jeff, 2026-12-02). « AD » n'était qu'un exemple. Spécification : `docs/spec/RECHERCHE_INTELLIGENTE.md`. Statut : décidé par défaut.

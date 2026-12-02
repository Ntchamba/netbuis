# Recherche intelligente (D-33)

Statut : spécification de départ. Rien n'est mesuré : les chiffres de vitesse et de qualité sont à relever sur le VPS (tâche T186).

## 1. Ce que voit l'utilisateur
- Écran « Recherche » : zone de saisie **en haut** (comme un moteur de recherche), bouton « Chercher ». Pas de bulle de discussion en bas.
- Après « Chercher » : message « Bonjour <prénom>, voici les résultats de votre recherche. », puis les fiches arrivent **l'une après l'autre** (flux), jusqu'à 100. La première apparaît sans attendre la fin.
- Chaque fiche = la carte actuelle, **inchangée** (photo, nom, boutons Appeler et Message, mêmes règles D-25 : aucun numéro affiché).
- **Entre deux cartes** (et avant la première), l'IA affiche un **petit paragraphe de texte libre, hors des cartes**, qui présente le commerce qui suit : ce qu'il vend, à quel prix, la livraison si elle est renseignée. Exemple : « Premier résultat : Chez Aminatou vend des tomates en cageot à 2 000 F, avec livraison dans le quartier. » Puis la carte, puis le paragraphe suivant, et ainsi de suite, au fil du flux (correction de Jeff du 2026-12-02 : le texte sépare les fiches, il n'est pas dans la carte).
- Pastilles « ce que j'ai compris » (ce qui est cherché, prix, quartier), modifiables (étape ultérieure).
- Hors serveur d'IA ou en cas d'erreur : repli sur la recherche actuelle, jamais d'écran vide.

- **Design détaillé** (couleurs du thème, en-tête fixe, pastilles, animations, états vide / aucun résultat / repli / hors connexion / limiteur, « Voir plus » par 20, accessibilité, écoute à voix haute) : voir le §1bis de `docs/PROMPT_RECHERCHE_INTELLIGENTE.md`, qui fait foi pour T187.

## 2. Principe (hybride)
1. **Interprétation de la demande** : règles (prix « 2000 », « 2 000 F », quartier connu, secteur ; le reste de la phrase est gardé tel quel pour le vecteur, sans extraire d'unité) ; le modèle n'intervient que si les règles ne suffisent pas.
2. **Filtres SQL** : quartier/ville, secteur, état de la fiche (validée, non bloquée). Le prix demandé sert à classer, pas à exclure.
3. **Proximité de sens** : vecteur de la demande comparé aux vecteurs **des offres** (`pgvector`, index HNSW) : chaque offre écrite librement par le commerçant (« un cageot de tomates à 2 000 F ») a son vecteur ; on garde la meilleure offre de chaque commerce ; 100 commerces au plus. **Pas de champ unité** (Jeff, 2026-12-02) : l'unité reste dans le texte de l'offre.
4. **Classement** : exact (offre très proche + prix proche + bon quartier) → proche (un critère manque) → « peut vous intéresser » (même produit, autre prix ou quartier voisin). À pertinence égale, abonnés d'abord (comme aujourd'hui). Coupe à 100.
5. **Descriptions (option C)** : texte factuel préparé à l'avance par fiche (offres, prix, livraison si renseignée), recalculé à chaque changement de la fiche ; pour les 3 à 5 premières fiches, une phrase personnalisée écrite par Qwen à partir **uniquement** des données de la fiche.
6. **Contrôle automatique** : toute phrase de Qwen est vérifiée (prix, nom d'offre, nom du commerce doivent exister dans la fiche) ; sinon remplacée par la phrase factuelle.

## 3. Règles non négociables
- La liste vient **exclusivement** de la base. L'IA n'ajoute, n'invente et ne modifie aucun commerce, offre, prix, quartier.
- Jamais de numéro de téléphone, pièce d'identité ni donnée interne dans l'index ou dans un texte généré (D-25).
- Fiche bloquée, rejetée ou supprimée : retirée de l'index immédiatement.
- Aucune clé ni mot de passe dans le code, les journaux ou les tests.

## 4. Charge (seuil `LLM_MAX_PARALLEL`)
- Compteur de rédactions en cours côté serveur. Valeur de départ : **4**.
- Au-delà : bascule immédiate vers la version factuelle, sans file d'attente ni message d'erreur.
- Délai maximal par phrase (réglage) ; dépassé : même bascule.
- Cache des phrases pour une même demande normalisée.
- Le serveur d'IA tourne de préférence sur une machine séparée de l'API et des appels.

## 5. Réglages (variables d'environnement, jamais de valeur secrète versionnée)
`SEARCH_AI_ENABLED` (défaut `False`), `EMBEDDING_PROVIDER` (`ollama`|`local`|`api`), `EMBEDDING_MODEL` (`multilingual-e5-small`), `LLM_PROVIDER` (`ollama`|`api`), `LLM_MODEL` (`qwen2.5:0.5b`), `OLLAMA_URL`, `LLM_MAX_PARALLEL` (4), `LLM_TIMEOUT_SECONDS`, `SEARCH_RESULT_LIMIT` (100).

## 6. Données
- Offre : **aucun changement** du modèle (pas de champ unité). Champs utilisés : nom, description, prix, produit du catalogue.
- Table des vecteurs **par offre** : `offer`, `profile`, `model_name`, `model_version`, `vector`, `source_text_hash`, `updated_at`. Changement de modèle = réindexation par lots, sans coupure ; l'ancien vecteur sert tant que le nouveau n'existe pas.
- **Offres illimitées et très descriptives** (Jeff, 2026-12-02) : aucune limite au nombre d'offres par commerce ; chaque offre a son vecteur ; une description trop longue est découpée en morceaux (un vecteur par morceau) ; un commerce n'apparaît qu'une fois, classé sur sa meilleure offre, et son paragraphe peut citer jusqu'à 3 offres proches.
- Texte factuel préparé : `facts_text`, `updated_at`.
- Mise à jour de l'index : à chaque création/modification/blocage/abonnement (tâche en arrière-plan), plus une commande de réindexation complète.

## 7. Flux de réponse
`POST /api/search/smart/` (utilisateur connecté) répond en flux (NDJSON ou SSE, même technique que les appels) : événement `understood` (pastilles), puis `result` (un paragraphe d'introduction + une fiche) × jusqu'à 100, puis `done`. Erreur : événement `fallback` et la recherche actuelle prend le relais. Limites d'usage : mêmes quotas que la recherche écrite (D-05, T104).

## 8. Hors connexion : les 10 derniers comptes de l'historique (correction de Jeff du 2026-12-02)
- Le téléphone garde en local (SQLite) **seulement les 10 derniers comptes** que l'utilisateur a **consultés ou appelés** (une seule liste, sans doublon, le plus récent en premier ; le 11ᵉ efface le plus ancien). **Pas** 100 comptes, **pas** d'index de 2 000 comptes.
- Données légères uniquement : nom, secteur, quartier, petite photo, quelques offres (nom, prix), date de la dernière consultation/appel. **Aucun numéro de téléphone** (D-25).
- Hors connexion, l'écran de recherche affiche ces 10 comptes (« Vos derniers commerces consultés »), avec une recherche simple par mots dans ces 10. Appeler et Message exigent Internet : boutons visibles mais un message clair « Pas de connexion » au toucher.
- Effacé à la déconnexion du compte. La recherche intelligente (par le sens) exige le serveur.

## 9. Ce qui reste à mesurer ou à décider
Vitesse de Qwen 0.5B et de l'embedding sur le VPS ; qualité de `multilingual-e5-small` contre `bge-m3` sur 20 phrases d'essai (français, vocabulaire local) ; bon seuil `LLM_MAX_PARALLEL` sur le VPS (départ : 4) ; liste d'unités ; licence des modèles (à lire sur les fiches officielles avant usage).

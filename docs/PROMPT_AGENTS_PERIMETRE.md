# Prompt — Chaque agent de l'équipe voit et gère ses propres comptes (T170)

À coller dans Claude Code lancé dans le dossier `netbuis` de ton ordinateur (dépôt avec tes modifications locales).

Source : message vocal de Jeff du 2026-11-30, transcrit automatiquement (modèle Whisper « small », relis-le) :
« Chaque membre de l'équipe NetBuis a son dashboard et on n'a pas tous le même dashboard. Chacun voit les comptes qu'il a créés. Il peut modifier les comptes qu'il a créés mais il ne peut pas les supprimer. Il ne voit que les comptes qu'il a créés de son côté, et les détails qu'il consigne. Et sur son dashboard, lui-même reçoit ses appels. »

```
Tu es Claude Code, lancé dans le dossier de mon projet NetBuis (Django + React + Flutter), un dépôt Git avec MES MODIFICATIONS LOCALES non publiées. Réponds-moi en français, court, sans jargon. Tu vas implémenter la tâche T170 : « chaque agent de l'équipe NetBuis voit et gère SEULEMENT les comptes qu'il a créés ».

PRIORITÉ ET LIMITES
- Ce prompt est prioritaire pour cette tâche : ne suis PAS la boucle « orchestrateur / sous-agents / PROGRESS.md » de CLAUDE.md. Respecte seulement ses règles absolues : ne jamais lire, afficher ni copier un `.env` ; aucun mot de passe ni clé écrit dans un fichier, un test, un log ou un message ; ne rien inventer ; pas de `rm -rf`, `git reset --hard`, `git clean`, ni `git push`.
- Avant de coder : `git status` et lis le code ACTUEL de mon dépôt (il peut différer de GitHub). Ne réécris et n'écrase aucune de mes modifications locales ; travaille par-dessus. N'ajoute que ce qui est nécessaire.
- GIT : ne commite pas. À la fin, donne-moi la liste exacte des fichiers que TU as modifiés ou créés (`git status --short`, en séparant les tiens de ceux qui étaient déjà modifiés avant toi).
- Numéros de téléphone : uniquement des numéros FICTIFS de la plage 6000000xx (ex. +237600000001) dans le code, les tests et la documentation ; lance `scripts/verifier_tache.sh` à la fin et corrige ce qu'il signale.
- Hors périmètre (NE LE FAIS PAS) : connexion des commerçants par mot de passe, SMS, paiements, application de contrats, retrait de Jitsi/WebRTC.

LA DEMANDE (à interpréter ainsi ; mes choix par défaut sont marqués [DÉFAUT] — applique-les et signale-les dans ton rapport)
1. Chaque membre de l'équipe a son tableau de bord, et ce n'est pas le même pour tous : un « agent » ne voit QUE les comptes (utilisateur + fiche commerce) qu'il a créés, avec leurs détails ; il ne voit pas ceux des autres.
2. Il peut MODIFIER les comptes qu'il a créés mais JAMAIS les supprimer (ni restaurer). [DÉFAUT] Il ne peut pas non plus bloquer/débloquer, ni accorder un abonnement, ni exporter, ni modifier les réglages, les référentiels, les administrateurs, ni modérer le forum.
3. Il reçoit « ses appels » sur son tableau de bord. [DÉFAUT] Un appel d'un utilisateur qui vise une fiche (business_id) créée par un agent sonne D'ABORD chez cet agent s'il est disponible (délai réglable, 10 s par défaut), puis, sans réponse ou s'il est indisponible, chez les autres agents habilités comme aujourd'hui. Un appel sans fiche visée sonne chez tous les agents disponibles, comme aujourd'hui. Le moteur d'appel (Jitsi ou WebRTC, selon CALL_ENGINE) reste inchangé.
4. Les rôles actuels « Validateur » et « Administrateur complet » gardent leur périmètre : l'Administrateur complet voit tout et peut réaffecter un compte à un autre agent.

TRAVAIL BACKEND (backend/apps/admin_panel, backend/apps/business, backend/apps/accounts, backend/apps/calls)
A. Droits (services/rights_service.py) : nouveau groupe « Agent » (nom exact à confirmer dans le rapport) avec les droits : voir ses demandes et ses comptes, créer des comptes, modifier ses comptes, répondre aux appels. Ajoute les nouveaux droits (`peut_creer_comptes`, `peut_modifier_comptes`) à PERMISSION_LABELS et à l'Administrateur complet, avec migration de données qui crée le groupe. `GET /api/admin/me/` renvoie aussi `scope: "own"` pour un agent et `scope: "all"` pour les autres.
B. Propriété : champ `created_by` (clé étrangère vers l'agent, SET_NULL, null autorisé) sur la fiche commerce ET sur le compte utilisateur, rempli à la création par un agent, non modifiable par l'agent. Les lignes existantes (created_by vide) ne sont visibles que des rôles « tout voir ». Route réservée à l'Administrateur complet pour réaffecter un compte à un autre agent (journalisée).
C. Création : s'il n'existe pas déjà une route pour qu'un agent crée un compte commerçant (compte + fiche) depuis le tableau de bord, ajoute `POST /api/admin/accounts/` (numéro camerounais validé et normalisé, nom, type de compte, champs de la fiche, quartier) : compte sans mot de passe utilisable pour l'instant ; created_by = l'agent ; audit.
D. Périmètre : un seul point central (ex. `scope_service.visible_accounts(admin)` / `visible_profiles(admin)` / `visible_calls(admin)`) appliqué à CHAQUE route d'administration qui liste ou lit un compte, une fiche, une demande, une pièce privée (lien signé CNI), un abonnement, l'historique, le journal d'audit (un agent ne voit que ses propres actions), les appels (seulement ceux liés à ses fiches ou répondus par lui) et les statistiques/analyses (calculées sur son périmètre, ou masquées). Accès hors périmètre = 404 (jamais 403 : on ne révèle pas l'existence). Export et pages sensibles : refus 403 pour l'agent.
E. Suppression : les routes de suppression/restauration/blocage exigent leurs droits actuels, que l'Agent n'a pas : 403. Vérifie aussi qu'aucun PATCH ne permet de changer created_by, le statut réservé ou le rôle.
F. Appels : routage « propriétaire d'abord » de la décision 3 dans le service de sonnerie, en gardant la garantie « un seul gagnant », les événements `taken`, la fiche de contexte D-30 (numéros seulement pour l'agent qui a répondu) et l'expiration ; réglage `OWNER_RING_SECONDS`.
G. Numéros : l'agent voit en entier le numéro des comptes QU'IL A CRÉÉS (lecture auditée, comme `consultation_numero`), jamais celui des autres. [DÉFAUT]
H. Tests (pytest) : matrice de permissions agent A / agent B / validateur / admin complet sur chaque route d'administration (liste, détail, création, modification, suppression, blocage, export, appels, audit, stats) avec contrôle d'IDOR (identifiants des comptes d'un autre agent → 404) ; création → created_by correct et immuable ; réaffectation ; routage des appels (propriétaire d'abord, repli, indisponible) ; mets à jour tests/test_security_routes.py et tests/test_security_phone_leak.py pour classer les nouvelles routes sans rien affaiblir ; régénère docs/api/openapi.yaml (spectacular --validate --fail-on-warn). Lance : ruff check ., python manage.py makemigrations --check --dry-run (puis crée les migrations nécessaires), pytest -q.

TRAVAIL TABLEAU DE BORD (dashboard/)
- Lis `permissions` et `scope` de `/api/admin/me/`. Pour un agent : menu réduit à « Mes comptes », « Créer un compte », « Mes demandes », « Mes appels » + bouton Disponible ; les autres pages (Réglages, Administrateurs, Référentiels, Modération, Export, Audit global…) masquées ET refusées sur la route.
- « Créer un compte » : formulaire (numéro camerounais avec validation, nom, type, activité, quartier, repère…) → création → ouverture du détail.
- Pages comptes/demandes : titres « Mes … » quand scope = own ; aucun bouton Supprimer, Restaurer, Bloquer, Exporter pour l'agent ; modification autorisée ; messages d'erreur clairs (404 « Compte introuvable »).
- Appels : la sonnerie et la fiche (T132/T132b) restent ; le tableau de bord affiche l'origine « Compte à vous » quand l'appel vise une fiche créée par l'agent.
- Tests Vitest par page et par droit (agent / validateur / admin) ; npm run typecheck && npm test && npm run build.

FIN DE TRAVAIL : rapport FINAL court en français : ce qui marche (preuves : noms des tests et résultats), les choix [DÉFAUT] que tu as appliqués et que je dois confirmer, ce qui n'a pas pu être vérifié, la liste des fichiers que TU as touchés. Ne demande jamais de mot de passe ni de clé ; ne rien inventer : si une information manque, dis-le.
```

## Points que Jeff doit confirmer après lecture du rapport
1. Le nom du rôle (« Agent », « Agent terrain »…).
2. Un agent peut-il valider une demande, bloquer un compte, accorder un abonnement ? (par défaut : non).
3. « Il reçoit ses appels » : appels visant ses commerces d'abord (puis les autres), ou SEULEMENT ceux-là ?
4. Un agent voit-il le numéro complet des comptes qu'il a créés ? (par défaut : oui, avec audit).

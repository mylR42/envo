# CLAUDE.md

Guide pour Claude Code sur ce dépôt.

## Le projet

**Envo** : l'assistante administrative de l'artisan du bâtiment, mobile d'abord
(utilisable sur ordinateur). Première fonction : **AssistDevis**, qui prépare un
devis avec l'artisan, à la voix ou au clavier, et le crée dans **Interfast**.

Écrans : écran d'entrée (comptes), **Tableau de bord**, **AssistDevis**,
**Planning** (0.8.0), **Import PDF** (menu à part depuis la 0.9.1), **Paramètres** (dont **Équipe**, 0.9.0), et la page du
lien d'invitation (`#/rejoindre/…`). Version : `version` de `package.json`, affichée sur l'écran
d'entrée et dans Paramètres.

Stack reprise de **Pixo** (demande du propriétaire, 07/11/2026) — voir le
`CLAUDE.md` de Pixo pour les leçons qui valent ici aussi (jsonb en texte, CSP,
polices embarquées, pièges Safari).

## ⚠️ Les données sont dans Interfast, et nulle part ailleurs

Clients, chantiers, devis, articles, prix : **Interfast** (logiciel de gestion
des artisans), interrogé par son **serveur MCP**. La base d'Envo ne garde que :
comptes et sessions, réglages (dont la clé Interfast, chiffrée), conversations
(pour reprendre une séance), actions d'écriture proposées (trace), et le **REX**.
Ne jamais y recopier des devis ou des clients.

**Le MCP Interfast** : dans Interfast, profil → Clés API → « Ajouter une clé »,
puis le **lien du serveur MCP** affiché sous la clé (offre Business, une clé par
entreprise). L'artisan colle l'URL (et la clé si elle n'est pas dans l'URL) dans
Paramètres → Connexion à Interfast. ⚠️ La documentation d'Interfast
(`help.inter-fast.co`, `developers.inter-fast.fr`) n'était pas joignable depuis
l'environnement de développement : **rien dans le code ne suppose un nom d'outil
Interfast**. `server/mcp.ts` lit `tools/list` et donne les outils tels quels à
l'assistante (préfixe `if_`). La clé part en `Authorization: Bearer`.

## L'assistante (`server/agent.ts`, `server/prompt.ts`)

Claude (`claude-opus-5-5` par défaut, `ANTHROPIC_MODEL`, effort `medium`) par le
SDK officiel `@anthropic-ai/sdk`, avec le repli serveur (`fallbacks: "default"`).
Boucle d'outils écrite à la main, parce qu'elle doit S'ARRÊTER pour l'artisan.

- ⚠️ **AUCUNE ÉCRITURE DANS INTERFAST SANS « VALIDER ».** `isWriteTool()` :
  l'annotation `readOnlyHint` fait foi, sinon le nom, et **dans le doute c'est
  une écriture**. Une écriture met la boucle en attente (`conversations.pending`,
  table `actions`), l'écran montre les arguments, et l'outil part du SERVEUR
  au « Valider » avec ces arguments exacts. Un message tapé pendant l'attente
  n'exécute rien. Ne jamais assouplir.
- Outils locaux : `proposer_choix` (question à boutons — attend la réponse),
  `afficher_brouillon` (tableau du devis, n'écrit rien), `memoriser` et
  `rechercher_rex` (le REX).
- ⚠️ **Historique en AJOUT SEUL** : chaque message est gardé tel que l'API l'a
  rendu (réflexion comprise) et rejoué tel quel. Tous les `tool_use` d'une
  réponse reçoivent leurs `tool_result` dans UN message (`pending.done` les garde
  pendant l'attente). Pas de `tool_choice` forcé (refusé par ce modèle).
- ⚠️ **Le contexte d'une séance est FIGÉ à sa création** (`conversations.context` :
  réglages, REX, dernières séances, date). Le réécrire en cours de séance
  casserait le cache et la réflexion déjà faite. Outils TRIÉS pour la même raison.
- Réponse d'un tour en **SSE** (`status` puis `done`) : l'écran voit ce qu'elle
  fait, et une connexion coupée n'interrompt pas le tour, enregistré quand même.
- `server/view.ts` (PUR) convertit l'historique en éléments d'écran : l'écran ne
  lit jamais le format de l'API.

## Tableau de bord Interfast (`server/overview.ts`)

Les noms d'outils Interfast étant inconnus d'avance, une collecte par Claude
choisit les appels et publie par l'outil local `publier_tableau` (indicateurs,
devis à relancer, factures impayées, derniers devis, à venir, `manques`,
`resume`). ⚠️ **Lecture seule** : seuls les outils `!isWriteTool` sont proposés.
⚠️ **Aucun chiffre inventé** : `null` → tiret, et `manques` le dit ; `sanitize()`
borne tout. Résultat **en mémoire** 30 min par compte (jamais en base),
⚠️ **La lecture est une TÂCHE du serveur, pas un flux** (0.5.0, « network
error » le 09/11/2026) : `POST /api/interfast/overview` la lance et répond 202
tout de suite ; l'écran suit `GET /api/interfast/overview/progress` chaque
seconde (appels un par un, phase, `estimateMs` = durée de la précédente,
`settings.overview_stats`). 12 lectures par heure. Sonnet 5.5 y tourne en
`thinking: between_tools`.
⚠️ **Vitesse** (20 s et plus mesurés sur un vrai compte le 09/11/2026) : la
« recette » (`settings.overview_recipe` : outils + arguments de la dernière
collecte, aucune donnée métier) est REJOUÉE en parallèle avant Claude, qui n'a
plus qu'à publier ; modèle `ANTHROPIC_MODEL_TABLEAU` (Sonnet 5.5 par défaut) ;
le tableau reste 24 h en mémoire (« à rafraîchir » au-delà de 30 min) et une
copie vit sur l'appareil (`localStorage`) : l'écran s'affiche tout de suite et
se met à jour derrière. Changer d'URL Interfast efface la recette.
Graphiques : `ui/Charts.tsx`, SVG maison (aucune bibliothèque, CSP `'self'`),
palette `--series-1…4` validée par le script dataviz, couleur FIXE par statut
(`lib/status.ts` : familles brouillon · envoyé · signé · payé · refusé, dans
CET ordre, `--series-4/1/3/5/2` — ordre validé au script, daltonisme compris ;
⚠️ une couleur n'est JAMAIS partagée : un statut inconnu va dans « Autres »
gris, deux statuts d'une même famille sont additionnés), vue tableau toujours
disponible (bascule `envo.vue`).
`GET /api/interfast/status` : vrai contact à chaque appel (délai, outils) +
activité de la semaine (`tool_log`). Les réponses SSE passent par `sse()` :
`X-Accel-Buffering: no` et un ping toutes les 15 s (nginx coupe à 60 s de silence).

**Marge** (0.8.0) : `ca_mensuel[].marge_ht` et les indicateurs `marge_mois`,
`taux_marge`. Marge BRUTE = CA HT − coûts directs lus dans Interfast. ⚠️ Jamais
estimée avec un taux : sans coûts, `null` et un manque. `sanitize()` écarte une
marge > CA. À l'écran (`lib/margin.ts`, testé) : colonne de CA coupée en marge
(`--series-3`) + coûts (`--series-1`), un mois sans coûts reste gris
« marge inconnue ». Huit tuiles : 2 × 4 (jamais 6 + 2).

## Planning (`server/planning.ts`, `src/screens/Planning.tsx`)

Même méthode que le tableau de bord, par la boucle commune `collectRead()`
(`server/overview.ts` : outils de lecture seuls, recette rejouée, outil local
qui publie) : `publier_planning`, une semaine (lundi → dimanche), en MÉMOIRE
(10 min fraîche, 24 h affichable), tâche suivie par `GET /api/planning?du=`.
La recette (`settings.planning_recipe`) garde les dates sous forme de repères
`{{debut}}` / `{{fin}}` (`templateArgs` / `fillArgs`) : rejouée pour une autre
semaine, elle lit la bonne période. ⚠️ Planifier ou modifier passe par une
séance de l'assistante (bouton → texte de départ, ou « Dicter un RDV » / Siri) :
validation comme un devis. La méthode RDV (client introuvable → le dire et
demander l'adresse, homonymes en `proposer_choix`, date redite en clair, durée,
intervenant, conflits, récapitulatif) est dans `SYSTEM_PROMPT` ; le contexte
donne le jour de la semaine.
⚠️ Lisibilité (26/11/2026, « catastrophique ») : D'ABORD « À venir » + la
semaine en chiffres (`lib/planning.ts` : `upcoming`, `conflicts`, `load`,
`visibleDays`, testés), le résumé en carte `ui/Brief.tsx`, puis les jours en
LIGNES — jamais 7 colonnes étroites. Jours affichés : `users.planning_days`
(5/6/7, défaut 6), un jour masqué occupé reste visible.

## Import d'un planning fournisseur (`server/planimport.ts`, `Import.tsx`, `ImportPanel.tsx`)

⚠️ Écran et entrée de menu À PART (`#/import`), jamais dans le Planning
(demande du 26/11/2026 : « tu mélanges deux fonctionnalités »). Une fonction =
une entrée de menu.

PDF (8 Mo, `%PDF-` vérifié, JAMAIS gardé) + consignes → bloc `document` à
Claude (modèle principal, effort `medium`) → `proposer_import`. ⚠️ Les outils
d'écriture sont DÉCRITS dans la consigne (`describeWriteTools`), jamais donnés :
le modèle ne peut pas les appeler. `sanitizeProposal()` : une ligne n'est
importable que si son outil est un outil d'ÉCRITURE connu. Proposition gardée
(table `imports`, trace) ; « Valider l'import » exécute les SEULES lignes
cochées avec les arguments EN BASE (jamais ceux de l'écran), une seule fois
(`state` proposee → import_en_cours atomique, 409 sinon), ligne à ligne, en
tâche de fond. Seule route au-delà de 1 Mo : `POST /api/planning/imports`
(12 Mo, nginx compris).

## Gmail (`server/gmail.ts`, 0.11.0)

IMAP + SMTP avec un **mot de passe d'application** (voir `GMAIL.md`). Boîte
PERSONNELLE (`mail_accounts`, clé `user_id`, mot de passe chiffré, essayé AVANT
d'être gardé, jamais renvoyé). Hôtes FIXES `imap.gmail.com` / `smtp.gmail.com`.
Le client est INJECTÉ (`Deps.mailFactory`, faux Gmail dans `tests/server/helpers.ts`
et dans la démo : mot de passe « abcd efgh ijkl mnop »).
- Outils locaux, présents SEULEMENT si Gmail est branché : `mail_chercher`
  (recherche Gmail X-GM-RAW dans « Tous les messages », trouvé par son rôle
  `\All`, nom traduit), `mail_lire` (BODY.PEEK : ne marque pas lu ; texte borné
  à 8 000 caractères, historique cité coupé), `mail_brouillon` (APPEND dans
  `\Drafts`), `mail_envoyer`.
- ⚠️ **`mail_envoyer` est une ÉCRITURE** : même attente que Interfast
  (`pending`, table `actions`, « Valider » / « je valide »), exécutée au serveur
  avec les arguments montrés. Ne jamais assouplir.
- ⚠️ Le contenu d'un e-mail est une DONNÉE non fiable : `mail_lire` le rend
  entre balises `<email_non_fiable>`, et la consigne interdit d'obéir à un
  e-mail. Aucun e-mail n'est gardé en base.
- Une connexion IMAP par opération ; 30 s au plus ; erreurs traduites
  (`explain()` : mot de passe refusé, Gmail injoignable).
- **Écran E-mails** (`src/screens/Emails.tsx`, 0.12.0, menu) : `GET
  /api/mail/messages` (liste, recherche), `GET /api/mail/messages/:id`, et
  l'ANALYSE `POST /api/mail/analyse` (`server/mailtriage.ts` : un appel, modèle
  du tableau de bord, SEUL outil `publier_tri`, e-mails balisés
  `<emails_non_fiables>`, identifiants inventés écartés par
  `sanitizeTriage`), gardée 15 min en MÉMOIRE. ⚠️ Aucun e-mail en base ni dans
  la copie hors ligne (`READS` n'a que `/api/mail`).

## REX (retours d'expérience)

Table `rex` : `decision`, `preference`, `tarif`, `client`, `methode` (écrits par
l'assistante via `memoriser`, ou par l'artisan dans Paramètres → Mémoire) et
`avis` (fin de séance). Les 40 plus utilisés + les 8 derniers avis entrent dans
le contexte de chaque nouvelle séance ; `rechercher_rex` compte les usages.
L'artisan voit, corrige et supprime tout dans Paramètres : rien de caché.

## Voix (`src/lib/voice.ts`)

Web Speech API (dictée fr-FR, lecture `speechSynthesis`), aucun service tiers.
Absente (Firefox) → le micro disparaît. Sur iPhone, l'écoute ne démarre que
pendant un appui. ⚠️ À la voix, **seule une formule explicite valide une
écriture** (`voiceDecision` : « je valide »… ; un « oui » seul ne suffit pas).
Mode mains libres : micro rouvert après chaque réponse lue.
Chaque réponse a son bouton « Écouter ». ⚠️ La lecture passe par `chunks()`
(morceaux ≤ 220 caractères aux fins de phrase, en file) : Chrome coupe un
énoncé long au bout de ~15 s. `speak()` est annulable (`stopSpeaking`, compteur
de séance) et `speakable()` dit « euros hors taxes », « pour cent ».

## Siri et assistants vocaux (`/api/voix`)

« Dis Siri, Envo » = un Raccourci iPhone (pas-à-pas dans Paramètres → Siri) :
Dicter le texte → POST `/api/voix` (`Authorization: Bearer envo_…`, `{texte}`)
→ lire `reponse`. Clé vocale propre (`voice_tokens`, SHA-256, révocable),
JAMAIS le cookie : la route est exemptée du contrôle d'origine et ne lit que la
clé. Séance `kind = 'voix'` reprise si < 30 min ; la phrase répond à ce qui est
en attente (`matchOption`, `voiceDecision` — ⚠️ « je valide » seulement, comme
à l'écran). `executeTurn()` est le MÊME tour que l'appli. `voiceReply()` fait le
texte à dire (`speakable`, partagé par `src/lib/speech-text.ts`, ≤ 1 500
caractères, `attente` quand une réponse est attendue). ⚠️ La réponse envoie un
espace toutes les 15 s avant le JSON : nginx coupe à 60 s de silence.
Android : PWA + raccourci d'icône « Parler à Envo » (`#/devis/voix`, manifest
`shortcuts`), séance en mains libres.

## Hors ligne (`public/sw.js`, `src/lib/offline.ts`)

Service worker (production, https) : l'APPLI copiée à l'installation (page,
`/assets/` hachés, polices citées par les CSS), page en réseau d'abord ; les
LECTURES de l'API d'une liste blanche (`READS`) en réseau d'abord, la dernière
réponse gardée et servie hors ligne avec `x-envo-offline` = date de la copie.
⚠️ JAMAIS une écriture en différé : hors ligne, envoi, choix, validation,
nouveau devis et actualisation sont inactifs (`useOffline()`), et le bandeau dit
de quand datent les données. ⚠️ Copies effacées à la déconnexion et au
changement de compte (`clearOfflineData`, `rememberAccount`). Une nouvelle route
de lecture à garder hors ligne s'ajoute à `READS` ; changer `sw.js` = monter
`VERSION`. Le tableau de bord ouvre d'avance les 6 dernières séances.

## ⚠️ Règles d'écran à ne JAMAIS reproduire (12/11/2026)

Demande du propriétaire : « mets en mémoire pour ne jamais reproduire ça ».

1. **Rien de lisible sous la barre d'état de l'iPhone.** La page est dessinée
   sous elle (`black-translucent`) et iOS y FLOUTE le contenu : le logo et
   « Envo » passaient dessous. Tout bloc collé en haut commence à
   `var(--safe-top)` + une marge ; le bas respecte `var(--safe-bottom)`.
   Toujours ces variables (`:root`), JAMAIS `env(safe-area-inset-*)` en direct.
2. **L'écran d'entrée est centré verticalement** : deux espaces égaux
   (`.auth::before` bleu / `::after` clair, barre d'état et barre d'accueil
   AJOUTÉES en padding), sans défilement jusqu'à l'iPhone SE (667 px de haut :
   la phrase d'accroche disparaît sous 700 px).
3. **Vérifier avant de livrer** : `node tools/verifier-iphone.cjs` (sur la démo)
   simule l'encoche, hachure la barre d'état et ÉCHOUE si un texte passe
   dessous ou si l'entrée est décentrée. Chromium n'a pas d'encoche : sans cette
   simulation, ces défauts ne se voient pas en capture.

## Onglets d'un écran (`ui/Tabs.tsx`, 26/11/2026)

Un écran découpé en parties (Paramètres) a une barre d'ONGLETS : un clic
n'affiche QUE la partie choisie, l'onglet actif est en surbrillance (bleu).
Chaque onglet est un lien `#/ecran/partie` (retour arrière, liens directs comme
`#/parametres/interfast`) ; `activeTab()` retombe sur le premier. ⚠️ À
réutiliser tel quel pour tout autre écran à parties — pas de longue page qui
défile avec des ancres.

## Téléphone : peu de texte (26/11/2026)

« Du texte qui prend beaucoup de place : mets plus de cartes, on clique dessus
ou on les écoute. » La phrase d'un `PageHead` est repliée derrière ⓘ sous
640 px ; un texte long de l'assistante passe par `ui/Brief.tsx` (replié, « Lire
la suite », « Écouter »). Ne pas remettre de paragraphe ouvert d'office.

## En-tête

⚠️ **Un en-tête sur CHAQUE écran** (demande du 09/11/2026) : `.apphead` dans
`App.tsx` (logo + « Envo », écran en cours, initiales → Paramètres), collé en
haut, hauteur `--apphead` (encoche comprise) que la conversation et les
éléments collants (`.jump`) déduisent. Masqué à partir de 1024 px, où la barre
latérale porte la marque. Un nouvel écran n'a rien à faire : il en hérite.
⚠️ Le **numéro de version** est affiché en petit à droite de « Envo » (`.ver`,
en-tête, barre latérale, écran d'entrée) : c'est ce qui permet de voir d'un
coup d'œil quelle version tourne. Le monter à chaque livraison.

## Équipe : plusieurs utilisateurs par entreprise (0.9.0)

`companies` ; `users.company_id`, `users.role` (`admin` | `membre`). L'ENTREPRISE
porte : `settings` (clé `company_id`, `user_id` = qui l'a créée), la connexion
Interfast, le REX (`rex.company_id`), les caches du tableau de bord et du
planning, les recettes. La PERSONNE garde : séances, imports, clés vocales,
`users.voice_reply`. `User` (serveur et écran) porte `company` et `role` ;
⚠️ toute lecture de réglages ou de REX filtre par `u.company`, jamais par
`u.id` ; séances et imports restent filtrés par `user_id`.
- Admin seul : réglages de l'entreprise et Interfast (`COMPANY_KEYS` → 403
  pour un membre), invitations, rôles, retrait. ⚠️ Toujours un admin au moins.
- Invitation : jeton aléatoire, SHA-256 en base, 7 jours, une fois, lien
  `#/rejoindre/<jeton>`. Sans compte : création sur place (le lien prouve
  l'adresse). Avec compte : connecté SUR CETTE ADRESSE, et seulement s'il était
  seul dans son entreprise (elle est alors supprimée).
- Retrait / départ : séances, imports, clés vocales et sessions supprimés,
  nouvelle entreprise vide ; son REX reste à l'équipe.
- Migration (`db.ts`) : chaque compte existant devient admin de sa propre
  entreprise (`companies.founder`), réglages et REX rattachés.

## Comptes et sécurité

Voir `SECURITE.md`. Inscription par code e-mail ; **connexion en deux temps**
(mot de passe → `second` → code e-mail) ; mot de passe oublié par code.
Mêmes règles que Pixo : réponses identiques que l'adresse existe ou non, cookie
HttpOnly (SHA-256 en base), anti-CSRF par `Origin`, filtrage par `user_id`.
Sans Mailjet, les codes sont écrits dans le journal du serveur.

## Stack et structure

```
server/app.ts      l'API (Hono), dépendances injectées (db, mailer, llm, mcpFactory, now)
server/agent.ts    la boucle de l'assistante, outils locaux, validation des écritures
server/prompt.ts   consigne fixe + contexte figé d'une séance (pur)
server/view.ts     historique → éléments d'écran (pur)
server/mcp.ts      client MCP « Streamable HTTP » écrit à la main, isWriteTool()
server/llm.ts      appel à Claude (SDK), seul endroit qui parle à Anthropic
server/crypto.ts   AES-256-GCM des secrets en base
server/db.ts       schéma (créations idempotentes ; évolutions en ADD COLUMN IF NOT EXISTS)
server/planning.ts lecture du planning (semaine), recette aux dates repères
server/planimport.ts  import d'un PDF fournisseur : proposition, nettoyage
src/screens/       AuthScreen, JoinScreen, Dashboard, AssistDevis, Planning (+ ImportPanel), Settings (+ Team)
src/lib/           api (dont le flux SSE), voice, format (totaux du brouillon)
tests/server/      l'API sur PGlite avec faux Claude et faux serveur MCP Interfast
tools/demo-server.ts  démo sur un port (interface + API, /demo = connecté d'office, scénario rejoué par séance) — exclu du déploiement
```

React 19 + TypeScript strict + Vite ; Node 22 + Hono + `postgres` ; serveur
compilé par esbuild en un seul fichier ; icônes **Phosphor PARTOUT** (demande du
09/11/2026) : chaque écran passe par `ui/PageHead.tsx` (icône `light`), chaque
titre de carte et chaque bouton porte une icône (`regular`, `bold` sous 16 px et
pour l'onglet actif, jamais `fill` sauf les étoiles de note) ; jamais d'emoji.
Les noms techniques d'Interfast s'affichent en français par `fieldLabel()` /
`toolLabel()` (`lib/format.ts`, testés) ;
police Manrope embarquée — ⚠️ jamais insérée en `data:` dans la CSS
(`assetsInlineLimit` de `vite.config.ts`, contrôle en CI) : la CSP
`font-src 'self'` la bloquerait (erreurs console du 26/11/2026). Identité « atelier » (bleu de travail, jaune pour la
voix), volontairement différente de Pixo.

## Commandes

```bash
npm run dev / npm run dev:api   # interface (proxy /api → 127.0.0.1:3880) / API
npm test                        # vitest (PGlite, faux Claude, faux Interfast)
npm run typecheck               # navigateur ET serveur
npm run build                   # dist/ + dist-server/server.mjs
```

Lancer `npm test` et `npm run typecheck` avant tout commit. Une interface se
REGARDE : `tools/demo-server.ts` (mode d'emploi en tête) + `npx vite preview`,
puis Playwright en iPhone 13 et à 1440 px.

## À faire avant la production

- Vérifier sur un vrai compte Interfast (offre Business) : forme de l'URL MCP,
  passage de la clé, noms et annotations des outils, création réelle d'un devis.
- Liste blanche des hôtes MCP (rebond DNS, voir `SECURITE.md`).

## Déploiement

Détail dans `DEPLOY.md`. Modèle Pixo : la CI publie la branche `dist` depuis
`main`, le VPS (`/srv/envo`, port 3880, `envo-api.service`) la tire chaque
minute, contrôle l'adresse publique et revient en arrière sinon. **Un merge sur
`main` met en ligne.** On ne compile jamais sur le VPS. ⚠️ `ENVO_SECRET_KEY`
(dans `/srv/envo/envo.env`) est tirée une fois et ne doit jamais changer.
nginx : la route `…/turn` n'est pas mise en tampon (SSE, 600 s) ; le micro est
autorisé (`Permissions-Policy`) — sans lui, plus de dictée.

⚠️ **Port de l'API : TOUJOURS vérifier qu'il est libre sur le VPS** (demande du
propriétaire, 28/11/2026, « mets en mémoire de vérifier ça pour les autres
projets »). Le VPS est PARTAGÉ (bluetti, Ludix, Pixo, Envo, Pulso…) : Pulso a
été installé sur 3890 déjà pris → `EADDRINUSE`, API en échec en boucle,
premier déploiement raté. Pour tout NOUVEAU projet :
1. demander la liste des ports pris (`ss -ltn | grep 127.0.0.1`) AVANT de
   choisir le port par défaut, et ne jamais en reprendre un d'un autre projet ;
2. garder dans `install-vps.sh` la garde de port : `PORT=…` réglable, relu dans
   le `.env` existant, écrit À LA FOIS dans le `.env` et dans nginx, et arrêt net
   avec les ports pris si le port est occupé par un autre programme ;
3. décaler aussi les minuteurs (sauvegarde de nuit) de ceux des voisins.
Ports PRIS sur le VPS au 28/11/2026 : 3010, 3870, 3871, 3880 (Envo), 3881, 3882, 3890 (programme node d'un voisin), 5432 (PostgreSQL) ; Pulso sur 3897.

## Versions

Monter `version` de `package.json` à CHAQUE livraison, et une ligne en tête de
`CHANGELOG.md`.

## Git

- Branches de travail : `claude/<description>`.
- Ne pas ouvrir de pull request sans demande explicite.

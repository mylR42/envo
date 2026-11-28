# Journal des versions

## 0.12.2 — 28/11/2026

Installation : port de l’API réglable (`PORT=…`), vérifié libre avant l’installation, identique dans `envo.env` et nginx (leçon de Pulso, port déjà pris sur le VPS partagé). Règle notée dans CLAUDE.md pour les prochains projets.

## 0.12.1 — 26/11/2026

- Plus d’erreurs « Loading the font … violates … font-src 'self' » dans la console : six petits fichiers de la police Manrope étaient insérés dans la CSS (adresses `data:`), que la politique de sécurité du site refuse. Les polices sont désormais toujours servies comme des fichiers, et la vérification automatique échoue si cela revient.

## 0.12.0 — 26/11/2026

Écran **E-mails** dans le menu.
- **Analyser** : l’IA trie vos e-mails récents (urgent, à répondre, devis, facture, planning, info, publicité), une ligne et l’action conseillée pour chacun, et « le point e-mails » à lire ou à **écouter**. Une demande d’argent ou de RIB est signalée comme possible arnaque.
- La liste : non lus, boîte de réception, recherche Gmail. Un e-mail s’ouvre sur place : le lire, l’**écouter**, ou « Traiter avec l’assistante » (réponse, devis, rendez-vous ; l’envoi attend « Valider »).
- **Dicter** : la même chose à la voix ; « Dis Siri, Envo » sans ouvrir l’appli.
- Rien n’est gardé : ni en base, ni sur l’appareil. Le tri reste 15 min en mémoire.

## 0.11.0 — 26/11/2026

Gmail branché (IMAP/SMTP, mot de passe d’application).
- **Paramètres → Gmail** : votre adresse et un mot de passe d’application Google (pas-à-pas à l’écran). Le mot de passe est essayé avant d’être gardé, chiffré, jamais réaffiché ; « Tester » dit combien d’e-mails non lus ; « Débrancher » l’efface. La boîte est PERSONNELLE : un collègue n’y a pas accès.
- **L’assistante lit vos e-mails** (à l’écran, à la voix et par Siri) : « ai-je des mails non lus ? », « qu’est-ce que Mme Leroy m’a écrit ? ». Elle cherche avec la recherche de Gmail, lit sans marquer comme lu, résume, et relie à Interfast (client, devis, chantier).
- **Répondre** : elle propose le texte ; l’envoi attend « Valider » (« je valide » à la voix), dans le même fil que l’e-mail d’origine. Ou elle le laisse en brouillon dans Gmail.
- Le contenu d’un e-mail est traité comme une donnée, jamais comme une consigne. Aucun e-mail n’est gardé par Envo.
- Tableau de bord : bouton « Mes e-mails » quand Gmail est branché.

## 0.10.0 — 26/11/2026

Planning lisible, rendez-vous à la voix, téléphone allégé.
- **Planning** : en haut, **À venir** (les prochains RDV, « Aujourd’hui », « Demain ») et la semaine en chiffres (nombre de RDV, **conflits** d’une même personne, charge de chacun, jours libres) ; le point de la semaine en carte repliée, avec « Écouter ». Les jours en lignes, heure à gauche, sur deux colonnes larges à l’ordinateur (fini les 7 colonnes étroites).
- **Jours affichés réglables** (lun.–ven., lun.–sam., 7 jours ; dimanche masqué par défaut), réglage personnel gardé sur le serveur. Un jour masqué qui a un RDV reste affiché.
- **Prendre un RDV à la voix** (« Dicter un RDV », ou « Dis Siri, Envo ») : l’assistante va jusqu’au bout et contrôle chaque point — client introuvable (« je ne retrouve pas ce client, voulez-vous me donner l’adresse ? »), homonymes, adresse, date dite en clair, durée, intervenant, conflits — puis récapitule ; rien n’est écrit sans « je valide ».
- **Téléphone** : la phrase d’explication de chaque écran est repliée derrière un bouton ⓘ ; les textes longs de l’assistante sont des cartes à ouvrir ou à écouter.

## 0.9.1 — 26/11/2026

- **Paramètres en onglets** : un clic sur Entreprise, Interfast, Équipe, Mémoire, Siri ou Sécurité n’affiche QUE cette partie ; l’onglet choisi est en surbrillance ; le retour arrière revient à l’onglet précédent.
- **Import PDF** devient une entrée de menu à part : le Planning ne montre plus que le planning.

## 0.9.0 — 26/11/2026

Plusieurs utilisateurs par entreprise.
- **Équipe** (Paramètres → Équipe) : un administrateur invite par e-mail (lien valable 7 jours, utilisable une fois), choisit le rôle, retire quelqu’un. Il reste toujours au moins un administrateur.
- **Partagés par l’équipe** : la connexion Interfast, les réglages de l’entreprise, la mémoire de l’assistante, le tableau de bord et le planning. **À chacun** : ses séances, ses imports, sa clé Siri, la lecture à voix haute.
- **Rôles** : administrateur (entreprise, Interfast, équipe) ; membre (devis, planning, imports, mémoire) — il voit les réglages sans pouvoir les changer.
- Page « Rejoindre l’équipe » : sans compte, on le crée sur place ; avec un compte, on se connecte sur la bonne adresse puis on accepte.
- Un membre retiré (ou qui quitte) perd ses séances et imports (ils contiennent les données de l’entreprise) ; la mémoire qu’il a écrite reste à l’équipe.
- Comptes existants : chacun devient administrateur de sa propre entreprise, rien n’est perdu.

## 0.8.0 — 26/11/2026

Planning, import de planning fournisseur, marge.
- **Planning** (nouvel onglet) : la semaine lue dans Interfast, jour par jour, filtrable par intervenant ; semaine précédente / suivante. Planifier ou modifier passe par l’assistante, et toute écriture se valide comme un devis.
- **Import d’un planning fournisseur en PDF** : vos consignes (au clavier ou dictées) → une proposition ligne à ligne (chantier, intervenant, doublons repérés, ce qui partira à Interfast) → « Valider l’import » pour les seules lignes cochées. Rien n’est écrit avant. Le PDF n’est pas gardé.
- **Marge** : le graphique du CA montre la marge brute dans chaque colonne, et deux indicateurs s’ajoutent (marge du mois, taux de marge). Sans coûts dans Interfast, la marge reste « – » : jamais estimée.
- Gmail : étude des façons de se connecter (`GMAIL.md`), pas encore de code.

## 0.7.1 — 12/11/2026

- iPhone : plus rien sous la barre d’état (le logo et « Envo » y étaient floutés) ; zones sûres via `--safe-top` / `--safe-bottom` partout.
- Écran d’entrée centré verticalement sur tous les téléphones, sans défilement jusqu’à l’iPhone SE.
- `tools/verifier-iphone.cjs` : contrôle automatique (encoche simulée) avant chaque livraison.

## 0.7.0 — 12/11/2026

Hors ligne, avec les dernières données.
- L’appli s’ouvre sans réseau (service worker `sw.js`) : tableau de bord, séances, paramètres et mémoire tels qu’à la dernière connexion. Les dernières séances sont lues d’avance pour s’ouvrir aussi hors ligne.
- « Hors ligne » dans l’en-tête et un bandeau qui dit de quand datent les données ; nouveau devis, envoi, choix, validation et actualisation sont inactifs : rien n’est envoyé sans réseau, ni en différé à votre insu.
- Les copies sont effacées à la déconnexion et quand un autre compte se connecte sur l’appareil.

## 0.6.0 — 10/11/2026

Parler à Envo par Siri, et en mains libres sur Android.
- « Dis Siri, Envo » : un Raccourci iPhone dicte la phrase, l’envoie à Envo (`/api/voix`) et lit la réponse. Paramètres → Siri : clé vocale personnelle (montrée une fois, révocable) et pas-à-pas du Raccourci.
- La conversation continue d’un appel à l’autre (30 min), se retrouve dans AssistDevis ; « nouvelle conversation » repart de zéro. Les questions à choix se répondent à la voix ; une création dans Interfast exige « je valide » (un « oui » ne suffit pas).
- Android : « Ok Google, ouvre Envo », et le raccourci de l’icône « Parler à Envo » ouvre une séance à la voix, mains libres.

## 0.5.2 — 09/11/2026

- Signature : « Votre assistant personnel » remplace « L’assistante de l’artisan » (écran d’entrée, barre latérale, titre de la page, raccourci d’écran d’accueil, e-mails).

## 0.5.1 — 09/11/2026

- Portefeuille de devis : une couleur par statut, jamais partagée (« Payé » avait le bleu d’« Envoyé »). Statuts rangés dans l’ordre de vie du devis (brouillon, envoyé, signé, payé, refusé), « Payé » en violet, statuts inconnus réunis en « Autres » (gris), statuts équivalents (« Accepté », « Signé ») additionnés. Ordre et couleurs validés, daltonisme compris.

## 0.5.0 — 09/11/2026

Lecture d’Interfast : plus de « network error », une vraie progression, et le temps mesuré.
- La lecture devient une tâche du serveur : l’écran la lance puis prend des nouvelles chaque seconde. Une réponse en flux de plus d’une minute ne survivait pas toujours au réseau (« network error ») ; une coupure ne perd plus rien, et une page rechargée reprend le suivi.
- Progression visible : barre (estimée d’après la lecture précédente), puis les étapes réelles — choix des lectures, chaque lecture Interfast avec sa durée, calcul des indicateurs avec son chronomètre. Pendant une actualisation, les chiffres restent affichés avec une barre compacte au-dessus.
- Durée de la dernière lecture dans « Connexion Interfast » : total, temps passé chez Interfast, temps de calcul — de quoi savoir où part le temps.
- Plus rapide : la lecture du tableau se fait sans réflexion longue (Claude Sonnet 5.5, `between_tools`).

## 0.4.5 — 09/11/2026

- Lecture à voix haute réparée (« je n’entends rien ») : Chrome laisse tomber sans erreur une lecture lancée juste après une annulation, et peut perdre la fin d’une file de phrases. Les énoncés sont gardés en mémoire, l’annulation n’a lieu que si quelque chose est lu, et la lecture repart un instant après.
- Activer « Lire les réponses » dit « Lecture activée » (on sait tout de suite si le son marche) ; une lecture bloquée par le navigateur est expliquée à l’écran.

## 0.4.4 — 09/11/2026

- Numéro de version en petit à droite de « Envo » : en-tête sur téléphone, barre latérale sur ordinateur, écran d’entrée.

## 0.4.3 — 09/11/2026

- Tableau de bord sur téléphone : la phrase de l’assistante passe dans une carte « Le point du jour », repliée sur deux lignes (« Lire la suite », « Écouter ») — elle en faisait sept et repoussait l’essentiel hors de l’écran.
- Boutons « Dicter » / « Nouveau devis » à parts égales, indicateurs et priorités plus compacts.

## 0.4.2 — 09/11/2026

- En-tête de l’appli sur chaque écran (téléphone et tablette) : logo et nom Envo, écran en cours, initiales du compte (mène aux Paramètres). Il reste en haut au défilement ; sur ordinateur, la barre latérale le porte.

## 0.4.1 — 09/11/2026

- Bouton « Écouter » sous chaque réponse de l’assistante (« Arrêter » pendant la lecture, la bulle lue est soulignée).
- « Lire les réponses » : en l’activant, la dernière réponse est lue tout de suite.
- Lecture phrase par phrase : les longues réponses ne sont plus coupées au bout de 15 s (Chrome) ; « € HT », « HT », « % » et les listes sont lus naturellement.

## 0.4.0 — 09/11/2026

Tableau de bord : l’essentiel d’abord, des graphiques, et plus vite.
- Le grand pavé « Nouveau devis » laisse la place à deux boutons dans l’en-tête (Dicter, Nouveau devis).
- « À traiter » en tête : devis à relancer (montant en jeu), impayés, séances à reprendre — un appui y mène.
- Six indicateurs sur une rangée (grand écran), à l’euro près.
- « Évolution sur 6 mois », en graphiques OU en tableaux (bascule mémorisée) : CA facturé par mois, devis émis par mois selon leur statut, portefeuille de devis par statut, impayés par ancienneté. Graphiques en SVG maison (aucune bibliothèque), palette validée, info-bulle au survol et au clavier.
- Vitesse : le dernier tableau s’affiche tout de suite (mémoire du serveur 24 h, copie sur l’appareil) et se rafraîchit derrière s’il a plus de 30 min ; les appels Interfast de la dernière lecture sont rejoués d’emblée, en parallèle, et l’assistante n’a plus qu’à calculer (un passage au lieu de deux ou trois) ; la lecture du tableau passe par un modèle plus rapide (`ANTHROPIC_MODEL_TABLEAU`, Claude Sonnet 5.5 par défaut).

## 0.3.0 — 09/11/2026

Un vrai tableau de bord, branché sur Interfast.
- « Mon activité dans Interfast » : résumé du jour, indicateurs (devis en attente et leur montant, devis acceptés ce mois, taux de transformation, CA facturé du mois, factures impayées), devis à relancer (un appui ouvre une séance de relance), factures impayées, derniers devis, planning des 14 jours.
- Lu dans Interfast en LECTURE SEULE par l’assistante (aucun outil qui modifie n’est proposé), gardé 30 minutes en mémoire (rien en base), bouton « Actualiser ». Un chiffre non fourni par Interfast est un tiret, et la liste « Ce qu’Interfast ne permet pas de savoir » le dit.
- Carte « Connexion Interfast » : état, serveur, clé, temps de réponse, outils en lecture / qui modifient, appels et erreurs de la semaine, dernier échange, outils les plus utilisés.
- Réponses en flux protégées derrière nginx (pas de mise en tampon, signal de vie toutes les 15 s).

## 0.2.0 — 09/11/2026

Icônes Phosphor partout et ergonomie revue.
- Un en-tête commun à chaque écran (icône, titre, explication, actions) ; une icône sur chaque titre de carte.
- Conversation : titre lisible sur deux lignes, état avec icône, « Terminer » en bouton visible ; la voix passe dans une barre dédiée aux libellés clairs (« Lire les réponses », « Mains libres ») au lieu de deux icônes muettes.
- Les noms techniques d’Interfast sont traduits (« create_quote » → « Créer devis », « unit_price » → « PU HT »).
- Tableau de bord : quatre tuiles compactes (deux par ligne sur téléphone), la note moyenne passe dans « Dernières séances ».
- Listes de séances : icône d’état (à votre tour, devis créé, en cours) et flèche.
- Paramètres : raccourcis vers chaque section, collés en haut pendant le défilement.
- Une séance vide s’ouvre en haut (titre, micro, suggestions) au lieu d’être défilée.

## 0.1.1 — 09/11/2026

- Déploiement sur le VPS (modèle Pixo) : la CI publie la branche `dist` depuis `main`, le VPS la tire chaque minute, contrôle public puis retour arrière en cas d’échec. Installation : `deploy/install-vps.sh`, voir `DEPLOY.md`.
- Micro autorisé par les en-têtes de sécurité ; réponses de l’assistante en flux non mises en tampon par nginx (10 min au plus).
- Sauvegarde nocturne vérifiée de la base.
- Test du scénario complet sur un vrai PostgreSQL (CI).
- Démonstration sur un seul port (`/demo`).

## 0.1.0 — 07/11/2026

Premier prototype.

- Comptes : inscription validée par code e-mail, connexion en deux temps (mot de passe puis code e-mail), mot de passe oublié par code, changement de mot de passe avec alerte.
- Paramètres : entreprise, habitudes de chiffrage (taux horaire, TVA, marge, déplacement, validité, consignes), connexion Interfast (URL du serveur MCP + clé chiffrée, test qui liste les outils), mémoire de l’assistante (REX) consultable et modifiable.
- Tableau de bord : nouveau devis (dicté ou écrit), « faire le point », séances en attente, devis créés dans Interfast, mémoire, note moyenne, état d’Interfast.
- AssistDevis : conversation avec Claude branchée sur le MCP Interfast ; questions à choix, brouillon chiffré (HT / TVA / TTC), validation obligatoire de toute écriture dans Interfast, mémorisation des décisions, avis de fin de séance réinjectés ; voix (dictée, lecture des réponses, mains libres).

# Entreprises Tunisie — annuaire (entreprises-tunisie)

## EN TOUT PREMIER (24/11/2026, problème vu par Ahmed)
- La mémoire générale, les « update workflow » et le journal de TOUS les sites sont dans le dépôt PRIVÉ **`Ah6259/projets-ahmed`**
  (le dépôt général), PAS ici. Une session ouverte sur ce seul dépôt ne voit donc pas le dernier travail d'Ahmed.
- **Au début de CHAQUE session, avant de répondre quoi que ce soit** : si `../projets-ahmed` n'existe pas, le brancher
  (`add_repo` Ah6259/projets-ahmed, puis `git clone --depth 30 https://github.com/Ah6259/projets-ahmed ../projets-ahmed`) ; sinon `git pull` ;
  puis `python3 "debut de session.py" annuaires` dans `../projets-ahmed` et en résumer le résultat à Ahmed.
- « Dernier workflow / dernière mise à jour » = regarder `git log` de projets-ahmed ET de ce dépôt (toutes branches), jamais un seul.

> **Ce site (11/12/2026, A.10 option B + A.11 solution 1 d'Ahmed ; nom choisi selon § 85)** : https://entreprises.clicvia.com/ —
> 6e annuaire, le RESTE du registre du commerce INNORPI / RNE (lot 3) : grossistes, grossistes alimentaires, fournisseurs, import-export,
> industrie, BTP, services. Les métiers des lots 1-2 restent dans Professionnels (pros.clicvia.com) ; les deux sont liés (annuaires_lies).
> Fiches du registre SANS téléphone = carte dans les listes seulement (`fiches_sans_page` du config) ; page dès qu'un téléphone arrive.
> Aucun lien vers ou depuis Prix des Eaux. Couleur bleu (#1F4E79), icône entrepôt (Tabler, MIT).

## Moteur commun (copie du CLAUDE.md du moteur au 11/12/2026)

Fichier lu par Claude Code au début de chaque session. **Dépôt PUBLIC : rien de personnel ni de secret, jamais le nom d'un concurrent.**
Répondre à Ahmed **en français**, simplement. Règles communes : `../../regles communes a tous les sites.md`.

## Principe
- Un **moteur commun** (`annuaires/moteur/`, sur le PC d'Ahmed) copié dans chaque annuaire par `python annuaires/synchroniser.py`.
  **Ne jamais modifier le moteur directement dans un site** : modifier `annuaires/moteur/`, synchroniser, puis tester chaque site.
  Exception : une session SANS le PC (téléphone, Claude en ligne) corrige directement les sites et le note ici ; le PC reporte
  ensuite dans le moteur. Depuis le 08/10/2026, `synchroniser.py` REFUSE de copier si un site a changé depuis la dernière
  synchronisation (empreintes `annuaires/.synchro/`) : faire `git pull`, reporter dans moteur/, puis relancer (`--force` après vérification).
- Propre à chaque site : `config.json` (nom, couleurs, métiers et étiquettes OpenStreetMap, liens vers nos autres sites),
  `donnees/` (osm.json = robot ; inscrits.json = fiches vérifiées ; retraits.json = fiches retirées, jamais republiées),
  `assets/logo.svg`, `assets/icons/` (famille d'icônes commune : `annuaires/icones_annuaires.py`).
- Pages fabriquées par `node tools/construire.mjs` (ne pas les modifier à la main) : accueil (recherche + filtres),
  24 gouvernorats, une page par fiche (JSON-LD), Professionnels (ajout / correction / retrait par Formspree), À propos.

## Checklist visuelle (obligatoire, bloquée par le test)
- **Photo du bandeau** : `python annuaires/photo_commons.py <id> "File:…" "alt FR" "alt AR"` (Wikimedia, licence libre, preuve
  sauvegardée dans `annuaires/preuves/`, crédit affiché ; pas de visage reconnaissable, pas d'emblème de l'État).
- **Image en couleur par métier** : `assets/metiers/<id-métier>.svg` (48 × 48, fond pastel, aplats, accent doré).
- **Image d'aperçu** : `python annuaires/apercu.py <id>` → `assets/og-image-vN.jpg` (nouveau nom à chaque fois).
- Icône : `python annuaires/icones_annuaires.py <id>` (+ `icone.json`).
- **Vraie photo par métier** (06/10/2026) : `config.metiers[].photo` (Wikimedia, 600 × 450 WebP ≤ 80 Ko dans
  `assets/metiers-photos/`), affichée sur la tuile du métier et en fond des fiches ; crédits sur À propos.

## Règles d'Ahmed pour tous les moteurs (bloquées par le test)
- **Aucune fiche vide (règle de départ, renforcée le 06/10/2026)** : une fiche sans téléphone, WhatsApp ni ADRESSE
  n'est pas publiée (nom + lien seuls = vide) ; filtres : seulement les métiers présents, avec leur nombre (`aUnContact` dans construire.mjs). Elle reste dans les données et revient seule si un contact est trouvé.
- **Au moins 3 fiches par MÉTIER et par gouvernorat, et au moins 100 fiches publiées par annuaire** (objectif ; un annuaire
  sous 100 est complété en priorité ; la routine mensuelle complète).
- **Sources** : `source` = `osm`, `web` (page publique de l'établissement lui-même), `officiel` (liste publique d'une
  administration, ex. ministère de la Justice : `source_nom` {fr, ar}, preuve dans `annuaires/preuves/`), inscrits.
  La fiche affiche toujours la vraie source. `donnees/importes.json` = nos fiches reprises d'un autre de nos annuaires.
- **Listes officielles des Ordres (règle commune § 82, 10/12/2026)** : `tools/import_ordres.py` (étape du robot `maj.yml`, tous les 28 jours,
  rouge après 40 jours sans relevé) écrit dans `donnees/manuels.json` les fiches `off-<source>-…` (ministère de la Justice : notaires, huissiers,
  traducteurs ; OECT ; Ordre des Architectes pour Professionnels) ; état dans `donnees/etat-ordres.json`. ONAT (9 290 avocats) ACTIVÉ le
  10/12/2026 avec la liste légère (ANN.LISTE-LEGERE) ; CNAM (médecins, dentistes, kinés, pharmacies : 17 706 lus) ACTIVÉE dans Professionnels le 11/12/2026. Sources refusées et preuves : `annuaires/preuves/2026-12-10/`.
- Carte de la Tunisie en haut, photo nationale, français + arabe vérifiés sur téléphone, consigne sécurité.

- **Boutons de métier (21/10/2026)** : sur l'accueil, chaque grande carte de métier (avec photo) MÈNE à la page du métier
  (`metier/<id>/`), comme la liste « Par métier » ; pas de petits boutons de métier en double sur l'accueil (ils restent
  seulement comme filtre sur les pages de gouvernorat). Bloqué par le test.

- **Organisme de chaque profession (22/10/2026, Ahmed)** : chaque métier a dans `config.json` → `metiers[].liens` le lien vers
  l'organisme qui gère ou représente la profession (Ordre, chambre, fédération UTICA, syndicat, ou l'administration qui délivre
  l'agrément), avec `"organisme": true`, affiché en « Voir aussi » en haut de la page du métier (sur l'accueil pour un annuaire à un
  seul métier). Seulement le site officiel de l'organisme, ouvert et vérifié. Rien de fiable : `"organisme_aucun": "JJ/MM/AAAA : raison"`
  (à rechercher de nouveau plus tard). Bloqué par le test. La routine « nouveau métier » le fait pour chaque métier ajouté.

## Données et loi
- Sources affichées : **OpenStreetMap** (ODbL), page publique de l'établissement lui-même, listes officielles d'une
  administration, demandes des professionnels. Les annuaires existants servent seulement à **trouver des noms**, ensuite
  vérifiés sur une source affichable (règle du 06/10/2026). **Jamais** de copie telle quelle d'une fiche d'annuaire privé,
  ni de concurrent cité, ni RNE, ni Google Maps.
- `inscriptions_ouvertes: true` dans les 5 annuaires depuis le 06/10/2026 (`config.pro.inpdp_accord` : accord de l'INPDP obtenu par
  Ahmed, loi organique 2004-63) ; un nouvel annuaire reste à `false` tant que l'accord ou la déclaration n'est pas noté. Les demandes
  d'ajout / correction / retrait restent possibles. Un retrait est définitif (`donnees/retraits.json`).
- **Espace professionnels** (06/10/2026) : fiche gratuite pour toujours ; badge « Vérifiée » ; **formule Pro** = 1er mois
  gratuit puis `config.pro` (prix_premiere_annee, prix_an), en tête du gouvernorat avec la mention « Pro » (note honnête).
  `donnees/pros.json` : {fiche, formule pro|gratuite, debut, fin_paiement, description, specialites, whatsapp}. Sans
  paiement, la fiche redevient gratuite TOUTE SEULE à la prochaine reconstruction des pages (robot `maj`, chaque nuit (depuis le 09/12/2026) ; jamais supprimée, pas de renouvellement
  automatique). Paiement par virement (`config.pro.virement` titulaire/banque/rib) + `config.pro.autres_paiements`
  (D17, IZI…), coordonnées montrées seulement après l'envoi du formulaire. Page `conditions/` quand c'est ouvert.
  Ouverture : `inscriptions_ouvertes: true` + `config.pro.inpdp` (n° de déclaration) ou `inpdp_accord` + un moyen de paiement
  (RIB ou `autres_paiements`) + `whatsapp_preuve`, sinon le test refuse.
  **Règles d'Ahmed (06/10/2026, tous les moteurs)** : bouton doré « Inscription Pro » TOUJOURS visible dans l'en-tête →
  `inscription/#offres` (prix + avantages tout de suite, « Sans engagement au-delà d'un an ») ; bouton « Paiement » qui
  déplie les modes de paiement (virement + D17…, montant, motif) ; formulaire « Ajouter une fiche » COMPLET (ville,
  adresse, téléphone, e-mail, autorisation obligatoires ; WhatsApp, site, horaires, spécialités `config.specialites`).
  Aperçu local : `PRO_OUVERT=1 node tools/construire.mjs`. Champ anti-robot : 1 px (sinon la page arabe est décalée).
- Statistiques anonymes GoatCounter (compteur prix-eaux-tunisie) : `clic-tel|whatsapp|itineraire@<annuaire>/<fiche>` (depuis le 25/11/2026 ; avant : sans `@<annuaire>`) = argument de vente Pro, et `clic/inscription-<endroit>@<annuaire>` (clics vers l'inscription, AN.4).

## Robots (sans PC)
- `maj.yml` le 1er de chaque mois (02h40 UTC, décision d'Ahmed du 10/10/2026 ; aussi à chaque modification de `config.json` et à la main) : relevé OSM (`tools/releve_osm.py` : plusieurs serveurs, nouvelles tentatives, refus si
  chute de plus de 50 % des fiches), pages, tests, publication. `tests.yml` à chaque modification. Échec → e-mail GitHub.
- **10/12/2026 — panne OSM ≠ robot arrêté** : relevé OpenStreetMap en panne = anciennes fiches OSM gardées, mais reprise des autres annuaires,
  listes officielles, pages, tests et publication tournent quand même (étape « Quelque chose a-t-il change ») ; rouges OSM / listes rendus à la fin.
  4 serveurs Overpass (overpass-api.de + 3 de secours, tous essayés). Liste officielle : rouge seulement après 40 jours sans relevé réussi (ou depuis
  le 1er essai d'une source neuve). www.oat.tn n'envoie pas son certificat intermédiaire (Linux refuse) : joint dans `tools/certificats/*.crt`.
  Tests qui bloquent : `tools/test_osm_panne.py`, `tools/test_ordres_etat.py` (1re étape de maj.yml).
- **18/10/2026 (VS.8, règle commune du 15/10)** : `maj.yml` ENREGISTRE (commit + push avec 5 essais) `donnees/osm.json` (+ `importes.json`) juste après le relevé, AVANT les pages et les tests ; les pages ne sont publiées que si les tests passent. Tout dans le même robot (un seul robot en attente par groupe de concurrence). Le `maj.yml` n'est PAS copié par `synchroniser.py` : le même fichier est dans les 5 annuaires, à modifier partout pareil.

## Tests
`node tools/construire.mjs` puis `node tools/test_site.mjs` → **TOUT PASSE** (jsdom : `npm install --no-save --no-package-lock jsdom`).

## Inscription Pro OUVERTE (06/10/2026, autorisation écrite d'Ahmed, accord INPDP obtenu par lui)
- Paiement : D17, IZI au 24 321 390 (`config.pro.autres_paiements`), preuve par WhatsApp (`config.pro.whatsapp_preuve`).
- Activation SANS PC : bouton GitHub **activer-pro** (Actions → activer-pro → Run workflow, depuis l'application GitHub du
  téléphone) → `tools/activer_pro.py` : essai (1er mois gratuit), paye (+N mois APRÈS le mois gratuit / la période payée),
  verifiee, arret ; fiche vide + nom/métier/gouvernorat/ville/téléphone = nouvelle fiche dans `donnees/inscrits.json`.
  Pas d'activation 100 % automatique possible avec D17/IZI (aucun signal au site) : il faudra Konnect.


- **Correction = partout** (règle d'Ahmed) : un défaut réglé ici est vérifié et réglé sur les autres sites (voir règles communes § 12).

- **Vidéos de présentation** (06/10/2026) : `assets/video/presentation.mp4` (visiteurs) et `presentation-pro.mp4` (professionnels), 1080 × 1920, + couvertures et aperçus 1200 × 630 (`apercu-video*.jpg`). Musique de fond : J. S. Bach, Aria des Variations Goldberg (enregistrement Musopen, CC0, Wikimedia Commons ; preuve dans le dossier privé `videos (outil)/preuves musique/`). Pages **`video/`** et **`video-pro/`** fabriquées par `tools/page_video.mjs` (appelé par construire.mjs, à partir de À propos : mêmes en-tête, pied, CSP) avec og:video / og:image. Le bouton « Partager » envoie un LIEN : la page vidéo (video-pro/ sur inscription/) + l'adresse du site dans le texte, jamais le fichier. Tests dans test_site.mjs.
  Pour refaire les vidéos : `python fabriquer.py <id-du-site>` dans le dossier PRIVÉ du PC `videos (outil)/`.

- **Langue en mémoire (06/10/2026)** : la mémoire du navigateur (localStorage) est PARTAGÉE par tous les sites d'ah6259.github.io : `page.js` n'accepte que « fr » ou « ar » (sinon langue par défaut). Ne jamais écrire une autre valeur sous la clé « langue ».

- **Visibilité Google (12/10/2026, règle commune § 8)** : liens vers nos autres sites en `https://<site>.clicvia.com/` (jamais `ah6259.github.io`), lien « Tous nos services » → https://clicvia.com/ dans le pied de page, `robots.txt` avec ligne Sitemap, `sitemap.xml` daté, JSON-LD sur l'accueil, clé IndexNow `377f054ba9c5ed40d6796adc8d87d1e8.txt` à la racine (ne pas supprimer : robot `indexnow` du portail). Contrôle : `node "outils visibilite/controle.mjs"` (dépôt projets-ahmed). Sitemap envoyé dans Search Console par Ahmed le 12/10/2026.

- **Google + Bing (12/10/2026)** : sitemap envoyé par Ahmed dans Google Search Console et dans Bing Webmaster Tools (site clicvia.com/), indexation de l'accueil demandée. Pour un nouveau site : mêmes gestes, voir `nouveau site - procedure.md` § 4 étape 5 (dépôt projets-ahmed).

- **Visiteur simulé (18/10/2026, règle générale d'Ahmed : signaler les problèmes AVANT le visiteur réel)** : `python3 tools/visiteur_simule.py`
  (outil COMMUN à tous les sites, copie identique, ne pas le modifier ici) — liens/images internes morts, puis Chrome à 390 px : page plus
  large que l'écran, image cassée, « NaN / undefined », page vide. Scénarios `tools/scenarios-visiteur.json` FABRIQUÉS par construire.mjs
  à partir des vraies fiches : recherche par nom, par gouvernorat, par métier (un filtre de plus ne donne jamais plus de résultats), page
  d'un gouvernorat, fiche avec son bouton « Appeler », accueil en arabe. Lancé par `tests.yml` et `maj.yml` (étape « Visiteur simule »).
  1re anomalie trouvée : en-tête trop large sur téléphone (Mariage 395 px, Professionnels 417 px) → corrigé dans style.css du moteur.

- **Lieux officiels (18/10/2026, règle commune § 11.11)** : test_site.mjs vérifie dans les deux sens que la liste « Gouvernorat » (accueil, formulaires, pages, carte) = les 24 gouvernorats de La Poste, rien d'autre (les annuaires ne filtrent pas par délégation ; « ville » = texte libre) ; la carte de l'accueil entoure le gouvernorat choisi dans le filtre (annuaire.js).

- **RÈGLE D'AHMED (25/10/2026, règle commune § 44) : la page « Comment fonctionne le site ? » (`a-propos/`, FR + AR) est mise à jour à CHAQUE
  modification visible, dans le même envoi.** Elle est fabriquée par le moteur commun (bloc « Comment fonctionne le site ? » de
  `tools/construire.mjs`, à modifier dans `annuaires/moteur/` du dépôt projets-ahmed) ; lien sur l'accueil (`.lien-comment`) et dans le pied
  de page de toutes les pages (`assets/page.js`). Test « FONCTIONS » dans `tools/test_site.mjs` : une fonction présente dans les pages mais
  absente de la page = test rouge = publication bloquée ; nouvelle fonction = une ligne dans `FONCTIONS` + son explication.

- **17/11/2026 (Ahmed : « les concurrents peuvent se supprimer les fiches »)** : PLUS de bouton « Retirer cette fiche » sous les fiches,
  plus de choix « Retirer une fiche » dans le formulaire (anciens liens `action=retirer` -> « Corriger ») ; À propos : une demande de retrait
  (loi sur les données personnelles) n'est traitée qu'après un appel au numéro de la fiche (personne ne fait retirer la fiche d'un autre).
  Compteur GoatCounter en `defer` (après page.js qui pose le préfixe) : en `async` il partait parfois avant -> visites « /fiche/… » sans
  préfixe -> « Page introuvable » sur clicvia.com depuis les statistiques. Les deux bloqués par test_site.mjs.

- **19/11/2026 — ACCUEIL LÉGER (Ahmed, CV.3)** : l'accueil de Professionnels écrivait ses 1 565 fiches (1,8 Mo, 26 000 éléments, 1 600 images ;
  9 s avant d'être utilisable sur un téléphone moyen). Maintenant : 24 fiches dans la page (`PREMIERES` de construire.mjs), le reste dans
  `assets/liste-accueil.json` (même HTML), chargé par annuaire.js au 1er geste (recherche, gouvernorat, catégorie, « Voir les N fiches ») puis
  filtre rejoué ; vrai total affiché avant ; « recherche sans résultat » jamais comptée sur la liste partielle ; images des cartes en
  loading=lazy. Tests : `accueilComplet()` (page + reste) et faux `fetch` dans jsdom. Accueils : 46 à 73 Ko (avant 111 Ko à 1,8 Mo).

- **25/11/2026 — AN.1, AN.2, AN.4 (« ok fais » d'Ahmed ; pas de nouvelle gratuité)** :
  - **AN.4** : chaque lien vers `inscription/` porte `data-inscription="<endroit>"` (construire.mjs, page.js) ; annuaire.js compte
    `clic/inscription-<endroit>@<annuaire>`. Endroits : `entete`, `pied`, `fiche`, `fiche-corriger`, `accueil-haut`, `accueil-pro`, `accueil-gratuite`,
    `gouvernorat-pro`, `gouvernorat-gratuite`, `gouvernorat-vide`, `metier-pro`, `metier-gratuite` (liste `LIEUX` du test : un lien sans endroit connu = rouge).
    Les contacts deviennent `clic-<type>@<annuaire>/<fiche>` : une même fiche peut être dans deux annuaires (fiches reprises par Professionnels).
  - **AN.2** : encadré `.encadre-pro` dans le bandeau d'une fiche sans Pro (inscriptions ouvertes), sous le nom : « C'est votre établissement ?
    Vérifiez votre fiche gratuitement, ou passez en tête de <gouvernorat> avec la formule Pro. » + bouton « Vérifier ma fiche » (nom pré-rempli).
    L'ancien lien « Vérifiez votre fiche gratuitement » du bas (`data-clic="reclamer"`) a disparu. Au téléphone (390 px), Appeler reste visible sans défiler (bas ~460 px).
  - **AN.1** : `donnees/contacts.json` = { mois, lu_le, source, fiches: {id: n} } écrit chaque nuit (depuis le 09/12/2026) par le robot `annuaires` de projets-ahmed
    (`annuaires/contacts_goatcounter.py` + essai sans réseau `annuaires/test_contacts_goatcounter.py`), UNE lecture GoatCounter pour les 5 annuaires,
    secret `GOATCOUNTER_CLE` (lecture seule) de projets-ahmed. construire.mjs l'affiche seulement si `mois` = mois précédent et n >= 1 entier :
    dans l'encadré (« 📞 N contacts par notre site en <mois> ») ou, pour une fiche Pro, sous les boutons. Sans clé : une ligne au journal, pas de rouge.
    Le robot `maj.yml` des annuaires n'a PAS changé (pas besoin d'un secret par annuaire).
  - Page « Comment fonctionne le site ? » : lignes « Contacts du mois » et « Encadré C'est votre établissement ? », GoatCounter (clics vers l'espace
    professionnels) ; FONCTIONS du test. `--vert` passé de #1E8E4E à #1A7F45 (bouton WhatsApp 4,2 -> lisible au seuil 4,5 du mode clair).

- **30/11/2026 (Ahmed : « voir le nombre de fiches ajoutées par les visiteurs »)** : l'envoi d'un formulaire est compté
  `envoi-<formulaire>[-<formule>][-<action>]@<annuaire>` (ex. `envoi-demande-ajouter@professionnels-tunisie` = fiche proposée par un visiteur,
  `envoi-pro-pro@…` = inscription Pro) ; lu chaque matin par le tableau de bord (GOATCOUNTER_CLE). Avant le 30/11 : sans action ni annuaire. Test dans test_site.mjs.

- **03/12/2026 (Ahmed : « oui ajoute-le ») — position sur la carte** : sous l'adresse des formulaires de `inscription/` (`#p-adresse`, `#d-adresse`),
  bouton « Placer ma boutique sur la carte » / « حدّد مكان محلّك على الخريطة » (`choixPosition` de construire.mjs, code dans annuaire.js).
  Leaflet 1.9.4 en copie LOCALE `assets/leaflet/` (licence BSD, fichier LICENSE), chargé SEULEMENT au clic ; tuiles `tile.openstreetmap.org`
  (seul ajout à la CSP img-src), attribution « © OpenStreetMap » visible ; centre = gouvernorat choisi ; « Ma position » (géolocalisation au clic) ;
  épingle déplaçable / toucher la carte ; hors Tunisie refusé. Champs cachés `lat` / `lng` (5 décimales) DÉSACTIVÉS tant que rien n'est choisi
  -> envoyés à Formspree seulement si le pro choisit ; « Position choisie ✓ » + « Retirer ». Facultatif. Tests « carte de position » de test_site.mjs.
  **Reprise à l'activation (même jour)** : case « position » du bouton activer-pro (facultative, `latitude,longitude` copiées des champs lat / lng
  de l'e-mail Formspree) -> `activer_pro.py --position` : format (points décimaux) et cadre de la Tunisie contrôlés AVANT toute écriture
  (refus clair, rien modifié) ; vide = comme avant. Gardée dans `donnees/pros.json` (`lat`, `lon` : priment sur OpenStreetMap, appliquées par
  construire.mjs même pour une fiche gratuite vérifiée) et dans la nouvelle fiche de `inscrits.json` -> bouton Itinéraire + JSON-LD geo.
  `.github/workflows/activer-pro.yml` est dans le moteur (copié par synchroniser.py). Tests « activer-pro : position… » de test_site.mjs.

- **07/12/2026 (« fais » d'Ahmed) — carnet des fiches proposées + e-mails au visiteur** : « Ajouter une fiche » (page `inscription/`) envoie,
  APRÈS Formspree et sans jamais bloquer, un JSON à `https://api-email.clicvia.com/fiche` (`envoyerFiche` de annuaire.js ; CSP connect-src).
  Le service commun (`outils communs/email-clients/` du dépôt projets-ahmed, réglages `annuaires.json` fabriqués depuis les config.json par
  `annuaires.py`) garde la fiche dans le carnet privé de Clicvia (KV Cloudflare `email-clients-fiches`, état à vérifier / publiée / refusée)
  et envoie l'e-mail n° 1 « Merci d'avoir fait confiance à Clicvia » (référence F-XXXXXX, vérification sous 48 h), Ahmed en copie.
  Publication par le bouton **activer-pro** (fiche créée ou vérifiée) : `activer_pro.py` écrit l'état (variable `PREVENIR`), la dernière étape
  `tools/prevenir_fiche.py` attend que la page de la fiche réponde puis l'envoie à `/fiche-etat` (secret `FICHES_JETON` de chaque annuaire)
  -> e-mail n° 2 : lien de la fiche + « Être vu en premier dans le gouvernorat » (formule Pro, prix, bouton vers `inscription/?fiche=<id>#offres`).
  Le lien se fait par le TÉLÉPHONE de la fiche (8 chiffres). Nouveau choix **refusee** (+ téléphone) : fiche notée refusée, rien ne change sur le site.
  Langue de l'e-mail = langue de la page (fr / ar). Conditions (6. Données personnelles) mises à jour. Tests dans test_site.mjs et test_worker.mjs.
- **07/12/2026 (soir, « 2 fais » d'Ahmed, règle commune § 79) — PUBLICATION AUTOMATIQUE après confirmation de l'e-mail** : l'e-mail n° 1 porte le
  bouton « Confirmer ma fiche » (`/confirmer` du service, clé propre à chaque fiche) -> état « confirmee ». Robot **fiches-confirmees.yml**
  (chaque heure, 23 min) -> `tools/publier_confirmees.py` lit le carnet, publie chaque fiche confirmée par `activer_pro.py --action verifiee`
  (adresse, WhatsApp, horaires, site web http(s) seulement, nom arabe, position), puis pages, tests, publication et e-mail n° 2 (`prevenir_fiche.py`,
  liste). PAS publiée seule (état « attente » + e-mail à Ahmed SEUL avec le geste activer-pro) : téléphone ou WhatsApp déjà dans l'annuaire,
  même identifiant `ins-<gouvernorat>-<nom>`, métier ou gouvernorat inconnu. Journal public : références et nombres seulement.
  Page Professionnels (après l'envoi) et « Comment fonctionne le site ? » le disent (FONCTIONS du test). Tests § 79 de test_site.mjs (sabotage vu).
- **08/12/2026 (« oui fais le » d'Ahmed) — INSCRIPTION PROFESSIONNELLE dans le circuit § 79** : le formulaire « pro » (gratuit ou Pro) part au carnet
  (`type: pro`, `formule`, `fiche_existante`, `presentation`, ville facultative) ; e-mail n° 1 « Confirmer ma fiche et mon e-mail » ; après le clic,
  `publier_confirmees.py` : fiche déjà sur le site reprise SEULEMENT avec le même téléphone (sinon attente), formule Pro -> `activer_pro --action essai`
  (1er mois offert à la mise en ligne ; fiche déjà Pro = attente), `--description` gardée (jamais écrasée). E-mail n° 2 Pro = fin du mois offert +
  bouton paiement ; `activer-pro paye` -> état `pro_paye` (+ `fin`) -> e-mail n° 3 « Votre formule Pro est active jusqu'au … ». Ahmed en copie.
- 08/12/2026 (Ahmed) : e-mail n° 1 = la CONFIRMATION EN PREMIER (« Il vous reste une seule étape », bouton « Confirmer ma fiche et mon e-mail »,
  « Sans ce clic… »), récapitulatif de la fiche ensuite ; objet « Confirmez votre fiche … ». Test d'ordre dans test_worker.mjs.

- **10/12/2026 — ANN.FILTRE + ANN.LISTE-LEGERE** : annuaire à plusieurs catégories = filtre « Catégorie -> Métier ou commerce » (liste Métier
  groupée par catégorie, un métier choisit sa catégorie, `?cat=`) + arbre « Tous les métiers » replié sur l'accueil. LISTE LÉGÈRE sur TOUTE page
  à plus de 24 fiches (accueil, gouvernorat, métier, métier dans un gouvernorat) : 24 cartes dans la page, puis un PETIT INDEX
  (`<page>/liste/index.json`, accueil : `assets/liste/index.json` ; gouvernorat, métier, nom + ville + adresse, mots du métier et du gouvernorat
  une seule fois) pour chercher et compter, et les cartes en PAQUETS de 50 (`c<k>.json`) chargés seulement pour la page affichée (10/20/50).
  Avant : `assets/liste-accueil.json` de 3,5 Mo avec toutes les cartes. Tests : `listeComplete()` de test_site.mjs (page + paquets), nombre
  trouvé dans `#liste[data-n]`. Mot « recherche sans résultat » du test : xqzxqzxqz (zzzzqqq trouvait Zekri au son).

- **10-11/12/2026 — ANN.FILTRES.BEAUX + ANN.SOUS3 (Ahmed, captures pros.clicvia.com : « les filtres doivent être bien présentés » ; « des
  sous-sous-catégories comme pour les médecins » ; « pour tous les métiers tous les niveaux, surtout la médecine »)** :
  - **Choix en puces** (annuaire.js « CHOIX EN PUCES », style.css `.cc-*`) : un champ « Catégorie et métier » (ou « Métier », « Spécialité ») ouvre
    un panneau sous la barre : catégories en puces avec icône Tabler (MIT, dessins dans annuaire.js, `ICONE_CAT` / `config.categories[].icone`), puis
    les métiers de la catégorie, puis les spécialités du métier (rangées par groupe : Médecine, Chirurgie…), nombre entre parenthèses, jamais une
    puce à (0) ; recherche dans le panneau (mot connu sans fiche = « Pas encore de fiche ici pour : … », grâce à `assets/classement.json` chargé
    seulement à la 1re frappe) ; nombres recomptés avec le gouvernorat et la recherche quand toute la liste est chargée ; une feuille choisie ferme le
    panneau ; « Voir les N résultats », « Effacer », Échap ; puce choisie colorée + ✓, 44 px. Les listes natives `#choix-cat` `#choix-m` `#choix-s`
    restent dans la page, CACHÉES (`.cc-natifs[hidden]`) : valeur du filtre, liens `?cat=` `?m=` `?s=`, visiteur simulé.
  - Listes « Gouvernorat » et « Afficher » : notre liste (`.sj-*`) REPRISE de l'Immobilier (page.js « listes en couleurs », 19/10) au lieu de la liste
    grise du téléphone ; la vraie liste reste cachée et reçoit « change ».
  - **3e niveau** : `tools/classement.json` (COMMUN, 116 métiers, 463 spécialités ; médecins = 46 spécialités qui couvrent la liste officielle de la
    CNAM, données ouvertes, preuve `annuaires/preuves/2026-12-10/data.gov.tn_cnam-specialites-comptees.json`). Une ligne = [id, FR, AR, expression,
    groupe]. Rangement seul (construire.mjs) : expression lue dans nom + nom arabe + `specialites` de la source officielle + `source_nom` + `etiq`
    (étiquettes OSM gardées par `releve_osm.py` depuis le 10/12 : healthcare:speciality, cuisine, brand, operator, shop, craft, sport ; remplies au
    prochain relevé). Une fiche peut avoir plusieurs spécialités (`data-s`, 4e case de l'index). Spécialité sans fiche = jamais affichée, apparaît
    seule à sa 1re fiche. `import_ordres.py` garde aussi la spécialité CNAM des dentistes, pharmacies (jour / nuit) et kinés. Métiers sans 3e niveau
    utile : liste fermée `SANS_3E` du test (médecin légiste, liquidateur, visite technique, pompes funèbres).
  - Tests qui bloquent (test_site.mjs) : chaque métier a son 3e niveau, expressions lisibles + noms AR, toutes les spécialités CNAM placées,
    « cardiologue » reconnu, aucune liste native montrée pour ces filtres, puces (ouverture, icônes, catégorie -> métiers, spécialité -> fiches,
    mot inconnu = message, Effacer, Échap), liste Gouvernorat remplacée ; ligne « Choix en puces et spécialités » de « Comment fonctionne le site ? ».
  - Questions à Ahmed (A FAIRE PAR AHMED.md) : A.1 lien vers les annuaires spécialisés au lieu de copier leurs fiches dans Pros ; A.2 activer la CNAM.

- **11/12/2026 — ANN.LIEN-SPECIALISES + ANN.CNAM + ANN.GROSSISTES (décisions d'Ahmed : « lien oui, CNAM oui dans Pros », « grossistes oui »)** :
  - `config.annuaires_lies` = [{url, depot, metiers, fr, ar, cat}] : ces métiers sont RETIRÉS du site (construire.mjs et test_site.mjs les ôtent de
    `C.metiers` et des catégories : ni fiches, ni pages, ni puces). À la place : encadré `#lies` « Sur nos annuaires spécialisés » sous les filtres de
    l'accueil (lien + nombre de fiches), puces-liens `.cc-lie` dans le panneau (catégorie choisie, ou mot cherché), et la recherche (« avocat »,
    « comptable ») met le lien en avant (`.lie-trouve`). Nombres : `donnees/annuaires-lies.json`, écrit par `tools/importer_annuaires.py` de
    Professionnels depuis `assets/liste/index.json` publié de chaque annuaire lié (panne = ancien nombre gardé) ; maj.yml l'enregistre.
    Professionnels : avocats, notaires, huissiers, traducteurs -> avocats.clicvia.com ; comptables, conseillers fiscaux -> comptables.clicvia.com.
  - CNAM : `EN_ATTENTE` vide dans import_ordres.py ; spécialité officielle gardée -> 3e niveau.
  - Grossistes : spécialités « Grossistes eaux » et « Grossistes boissons gazeuses » (classement commun) ; Professionnels relève aussi shop=beverages,
    wholesale=water / beverages / drinks et les noms « grossiste, dépôt de boissons… » ; étiquette `wholesale` gardée par releve_osm.py.
    Confidentialité : aucun lien vers ou depuis Prix des Eaux (test).
  - Tests qui bloquent : « annuaires liés » (aucune fiche / page / puce de ces métiers, encadré + nombres, recherche et panneau proposent le lien),
    « grossistes eaux, boissons », « aucun lien vers prix-eau » ; ligne « Annuaires spécialisés » de « Comment fonctionne le site ? ».
  - **§ 82.9 (Ahmed, 11/12/2026)** : une ADRESSE EXACTE suffit pour publier une fiche (téléphone pas obligatoire, bouton « Appeler » seulement
    avec un numéro) ; ville, gouvernorat ou code postal seuls = pas de fiche. Outil commun `tools/adresse.mjs` (`adresseExacte`), lu par
    construire.mjs (`aUnContact`) et test_site.mjs (test qui bloque). Vaut pour OSM, CNAM, INNORPI et toutes les listes. Effet le 11/12 :
    -3 auto-écoles, -6 mariage, -3 avocats.
  - **INNORPI / RNE (« publier les sociétés de l'INNORPI maintenant », Ahmed 11/12/2026)** : source `innorpi` de import_ordres.py (Professionnels),
    fichier ouvert « TN Personnes morales » de catalog.data.gov.tn (2016) téléchargé par le robot ; 8 colonnes lues seulement (dénomination FR / AR,
    activité, adresse du siège, gouvernorat ; n° de registre = identifiant haché), JAMAIS gérant ni bénéficiaires ; source affichée « INNORPI / RNE,
    données 2016 ». MÉTIER PAR MÉTIER (décision d'Ahmed, ANN.INNORPI.METIERS) : `INNORPI_ACTIVITES` = seulement les grossistes eaux / boissons /
    alimentaire (2 135 sociétés) ; tout le fichier = 161 489 sociétés, ~106 Mo, ~1,9 Go de pages : jamais en bloc. Test sans réseau `tools/test_innorpi.py`
    (robots tests et maj).

- **11/12/2026 — UNE ADRESSE PAR LANGUE (A.9 d'Ahmed ; règles communes § 73 et § 73.6 ; contrôle complet points 11 et 16)** : l'accueil, les
  24 gouvernorats, les métiers et les métiers × gouvernorat existent en DEUX pages : français à l'adresse habituelle, arabe sous `ar/` (même chemin).
  Découpe par `tools/langues.mjs` (appelé à l'écriture par construire.mjs) : `bi()` gardé pour le texte visible, `L2(fr, ar)` (marque invisible) pour
  les textes cachés (title, meta, aria-label, alt, titres de la carte) ; chaque page n'a qu'UNE langue. Liens : `<link rel="alternate" hreflang>`
  fr / ar / x-default, vrai `<a hreflang>` lisible sans script sous l'en-tête (`.autre-langue`), content-language, plan du site avec xhtml:link.
  Titres <= 60 caractères (70 en arabe) sans « … », descriptions <= 155 (titreSeo / descSeo). La page arabe RÉUTILISE les index et paquets de cartes
  de la page française (`<base href>` vers la page française + liens réécrits en chemins absolus ; liens vers une page double -> sa version arabe) :
  aucune copie (~2 Mo pour Mariage). page.js : `data-fixe` = langue fixe, le bouton ع / Fr mène à l'autre page (jamais de renvoi automatique).
  Fiches, inscription, À propos, vidéos : une page bilingue comme avant (content-language fr). Test qui bloque « une adresse par langue » de test_site.mjs.

- **11/12/2026 — FICHES MANUELLES EN MORCEAUX (règle commune § 84, modèle `stock_annonces` de l'Immobilier)** : `donnees/manuels.json` (36,5 Mo dans
  Professionnels avec l'INNORPI) devient le dossier `donnees/manuels/` : `index.json` (ordre des fiches, tailles) + 16 morceaux `fiches-NN.json`
  (une fiche toujours dans le même morceau : crc32 de son identifiant). TOUT passe par `tools/manuels.py` (lire / ecrire : import_ordres,
  activer_pro, publier_confirmees) ou `tools/manuels.mjs` (construire, test_site) ; sans dossier, l'ancien fichier unique est lu. Professionnels :
  `importer_annuaires.py` lit aussi les morceaux des autres annuaires. Tests qui bloquent : `tools/test_manuels.py` (robots tests et maj ; aucun
  morceau > 40 Mo) et « § 84 : aucun fichier de données > 40 Mo » de test_site.mjs. maj.yml enregistre le dossier.


- **16/12/2026 — carte des établissements** (moteur commun, ANN.CARTE) : page `carte/` + `ar/carte/` avec chaque fiche qui a une vraie position (OpenStreetMap ou position choisie par l'établissement) ; Leaflet local et positions chargés au 1er geste ; fiches sans position jamais placées (comptées sur la page). Détail : CLAUDE.md du moteur.

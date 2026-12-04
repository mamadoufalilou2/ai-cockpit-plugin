# Plugin Claude AI Cockpit · journal des changements

Le numéro du plugin est celui du cockpit embarqué (`.claude-plugin/plugin.json`), fixé par la conversation principale.

## 1.37.0 · 4 décembre 2026

- Cockpit embarqué réassemblé (fichier 1.36.0 réécrit sur place) : SIREN donné à l’agent utilisé par la carte d’ajout, nom du registre, « Réessayer » sur erreur du registre, champ « SIREN » sur les cartes sans SIREN, saisies de SIREN normalisées (voir `coquilles/claude/CHANGEMENTS.md`). Aucune capacité nouvelle.

## 1.36.0 · 4 décembre 2026

- Cockpit embarqué réassemblé (fichier 1.35.0 réécrit sur place) : tous les agents savent lire un site (`lire_site`, voir `coquilles/claude/CHANGEMENTS.md`). `aicockpit_lire_site_v1` ajouté aux capacités (`capacites.json`) : à reprendre à la réinstallation, sinon l’outil est refusé (`not_in_manifest`) et l’agent le dit simplement.

## 1.35.0 · 3 décembre 2026

- Cockpit embarqué réassemblé (fichier 1.34.0 réécrit sur place, numéro à fixer) : page Prospects avec un seul Agent commercial, filtres toujours visibles, une seule liste avec « Trouvée par » (voir `coquilles/claude/CHANGEMENTS.md`). Dans Claude, le groupe « Internet » est masqué (pas de recherche web pour la page, décision 130) : l’agent ne remplit que le registre et le dit.
- Intitulés des codes d’activité dans la liste (registre) et dans les puces (libellé court de l’agent).


## 1.34.0 · 3 décembre 2026

- Cockpit embarqué réassemblé : page Prospects avec l’Agent commercial, « ✦ Demander à l’IA », filtres remplis par l’agent, premier filtre « Nom ou SIREN » et une seule liste, labels publics retirés (voir `coquilles/claude/CHANGEMENTS.md`). Le bouton « Chercher aussi en ligne avec ces mots » n’apparaît pas dans Claude : `sample` n’offre pas de recherche web à la page. Le plugin n’a pas de compétence de recherche en ligne de prospects ; `trouver-mes-concurrents` cherche des concurrents, des clients ou des fournisseurs, hors du cockpit. À trancher par la conversation principale.

## 1.33.0 · 2 décembre 2026

- Cockpit embarqué réassemblé : trente sites de marché au plus dans Réglages › Brief de la semaine (aide « Trente au plus. »). Le bouton « Demander à l’IA de trouver des sites » n’apparaît pas dans Claude : `sample` du compte Claude n’offre pas de recherche web à la page, et la règle P1 exige des sites venus de pages réellement trouvées. À trancher par la conversation principale (par exemple une compétence du plugin qui cherche dans la conversation, comme `trouver-mes-concurrents`).

## 1.32.1 · 2 décembre 2026

- Guide d'installation : le fichier à télécharger s'appelle `ai-business-cockpit.plugin` (avec son manifeste et son connecteur ; les fichiers 1.31.0 et 1.32.0 publiés sans eux ne déclaraient pas le connecteur).

- Cockpit embarqué réassemblé  : carnet commun et résumé plus robustes (voir `coquilles/claude/CHANGEMENTS.md`). Aucun changement visible.
- Cockpit embarqué réassemblé  : « Masquer » de la boîte de l'agent fonctionne dans Claude (il ne faisait rien, faute de stockage du navigateur dans l'artefact) et cache tous les messages ; espace autour de « Aucune actualité pour l'instant. » (voir `coquilles/claude/CHANGEMENTS.md`).

## 1.32.0 · 2 décembre 2026

- Nouvelle compétence `publier-en-ligne` (`/ai-business-cockpit:publier-en-ligne`) : guide d'un client en Propriété qui publie son cockpit modifié sur son propre compte Cloudflare (compte, connecteur Cloudflare ajouté à la déclaration de l'artefact sans le republier, publication depuis Réglages, branchement du site avec la clé du plugin sur la page d'AI Cockpit, clé d'API Claude posée comme secret du Worker). Aucune clé dans la conversation. `README.md` et `INSTALLATION.md` (section 7 ter).
- Cockpit embarqué réassemblé (fichier encore nommé 1.31.0 : numéro à fixer) : Réglages › « Publier sur votre compte Cloudflare » (voir `coquilles/claude/CHANGEMENTS.md`). `capacites.json` : nouvel outil `aicockpit_site_propre_v1` (déclaration de l'adresse du site, servi par le serveur de la branche de l'autre agent) ; le connecteur Cloudflare n'y est pas (ajouté par la compétence, à la publication).

## 1.31.0 · 2 décembre 2026

- Demande du fondateur : le plugin s’appelle « AI Business Cockpit ». Identifiant `ai-business-cockpit` (plugin et marketplace) ; les commandes deviennent `/ai-business-cockpit:installer-cockpit`, `/ai-business-cockpit:analyser-un-marche`, etc. (compétences, README, INSTALLATION, administration et tests). Un plugin installé sous l’ancien nom « ai-cockpit » est un autre plugin pour Claude : le retirer avant d’installer le nouveau (`INSTALLATION.md`, section 3). Inchangés : le connecteur « ai-cockpit » (`.mcp.json`, cockpit), l’artefact « AI Cockpit », le fichier `ai-cockpit-<version>.html`, le fichier téléchargeable `ai-cockpit.plugin` et le dépôt public.
- Description du plugin et de la marketplace corrigée (décision 122) : les données sont dans le compte Claude du client, avec une copie sur les serveurs européens d’AI Cockpit dès que la clé est activée.
- `installer-cockpit` et `INSTALLATION.md` : second cockpit dans le même compte Claude pour une autre entreprise (nouvel artefact, titre distinct « AI Cockpit · Client B », le premier n’est pas touché). Chaque cockpit reste relié à l’entreprise de sa première synchronisation.
- Cockpit embarqué réassemblé : clé d’une autre entreprise que celle du cockpit, rien n’est synchronisé (voir `coquilles/claude/CHANGEMENTS.md`).

## 1.30.0

- Cockpit embarqué réassemblé : « Agent économies » (au lieu d’« Agent achats ») sur Optimisation des coûts, nouveau récit de l’achat groupé, agent d’analyse sur Derniers avis (voir `coquilles/claude/CHANGEMENTS.md`).
- Compétences `economies`, `comparateur`, `demande-devis` et `agent-ai-cockpit` : l’achat groupé se présente simplement, « les agents AI Cockpit de plusieurs entreprises se regroupent sur ce besoin ; AI Cockpit négocie ensuite l’achat groupé pour tout le groupe », sans prix ni économie chiffrée. Parcours inchangé (« Rejoindre le groupe » ou « Être rappelé », accord au téléphone).

## 1.29.0

- Cockpit embarqué réassemblé : agents, étapes 2 et 3 (décision 126). Cinq agents, chacun avec sa couleur, son bandeau et sa conversation ; carnet commun relu par chaque agent ; passage de relais par une carte « Continuer avec l’agent … » ; l’Agent central confie des tâches aux agents spécialisés, qui préparent des propositions que le client valide d’un clic. Les conversations restent dans le compte Claude du client (jamais copiées sur le serveur). Voir `coquilles/claude/CHANGEMENTS.md`.

## 1.28.0 · 2 décembre 2026

- Cockpit embarqué réassemblé : agents de la section Marchés publics (bandeau et couleur, agent de recherche qui remplit les filtres, agent d’analyse réduit par défaut), bloc « Optimisation des coûts » de la Vue d’ensemble en bannière ambre. Voir `coquilles/claude/CHANGEMENTS.md`.

## 1.27.2 · 1er décembre 2026

- Correction : « Claude n’a pas pu répondre (invalid_request) » dans les zones d’IA du cockpit. La fonction `lire_autre_page` avait une description de 1 209 octets, au-delà de la limite de 1 Ko de Claude, qui refusait alors tout l’appel ; le détail des lectures passe dans son paramètre. Un échange sans réponse n’est plus redit à Claude, et les options vides ne sont plus envoyées.

## 1.27.1 · 1er décembre 2026

- Sans clé activée, le cockpit affiche « Activez votre clé du plugin » avec les étapes (les données sont réservées aux clients, serveur 1.44.0, décision 124). Compétences `agent-ai-cockpit` et `installer-cockpit` alignées.

## 1.27.0 · 1er décembre 2026

- Copie en ligne du cockpit (décision 122) : avec la clé du plugin activée, le cockpit garde une copie de ses données dans l'espace de l'entreprise sur les serveurs européens d'AI Cockpit, par deux nouveaux outils du connecteur (`aicockpit_espace_v1`, `aicockpit_espace_ecrire_v1`, contrat 21), déclarés dans `capacites.json`. Veille du dimanche et e-mail du lundi comme pour le site ; passage Abonnement → Propriété sans perte. Sans clé : inchangé, en local.
- `/ai-cockpit:installer-cockpit` : la phrase sur les serveurs européens est dite à l'installation ; Claude n'appelle jamais lui-même les deux outils de la copie en ligne.
- `INSTALLATION.md` : section 7 bis (copie en ligne) et contrôle dans Réglages.
- Cockpit embarqué et `capacites.json` réassemblés.

## 1.26.1 · 1er décembre 2026

- Les commandes `analyser-un-marche` et `go-no-go` passent du format `commands/` au format `skills/*/SKILL.md` (Claude signalait l'ancien format à l'installation). Mêmes noms : `/ai-cockpit:analyser-un-marche`, `/ai-cockpit:go-no-go`.
- Guide : installation par téléchargement du fichier `ai-cockpit.plugin`.

## 1.26.0 · 30 novembre 2026
- Connecteur : le cockpit déclare le connecteur sous le nom « ai-cockpit », clé de `.mcp.json` (il cherchait « AI Cockpit » et restait sur « Branchez les données »). La recherche du connecteur dans le cockpit ignore majuscules, espaces et tirets (`acces/plateforme/runtime.js`, comme `acces/communes/connecteur.js`). Le README et `INSTALLATION.md` donnent le nom exact à saisir à la main.
- Capacités : `aicockpit_indice_v1`, `aicockpit_analyse_attributions_v1` et `aicockpit_bodacc_v1`, appelés par l'agent du cockpit, sont déclarés (ils étaient refusés `not_in_manifest`). Cockpit embarqué et `capacites.json` réassemblés, même numéro.
- `/ai-cockpit:installer-cockpit` : prérequis écrits au début (ordinateur ou web, compte payant, exécution de code, publication d'artefacts), message simple au client si la publication n'est pas possible, plus d'attente si `aicockpit_info_v1` ne répond pas, plus de « quotas gratuits ».
- Textes alignés sur les écrans réels : `/ai-cockpit:go-no-go` rend la grille dans la conversation ; plus de « Vos dossiers », « Réponses », « Demandes », « Services », « Laisser Claude remplir », « Radar concurrentiel », « Agent Malin » ni « Réglages › Sauvegardes » ; la recherche de concurrents renvoie à la conversation du cockpit et à ses cartes (décision 105) ; désinstallation : « Réglages › Copie de sécurité ».
- Agent : plus de « Ce cockpit est gratuit » ; accord explicite « Oui, envoyez » pour une demande envoyée depuis la conversation, clic et téléphone dans le cockpit (121) ; jamais une source annoncée indisponible (110) ; plus de chiffre « signalé » (108) ; plus d'« avocat partenaire ».
- Détails : mots-clés (site, vidéo, visibilité, BTP, RGE, recrutement retirés), licence `LicenseRef-AI-Cockpit` (décision 101), noms réels des commandes (`/ai-cockpit:…`), `cockpitVersion` lu dans `plugin.json`, README à jour (plus de `npm run paquet`), mode d'emploi `INSTALLATION.md`.
- Tests (`outils/test/plugin.test.mjs`) : nom du connecteur, outils appelés déclarés, libellés cités présents dans les textes du cockpit, plus de gratuité ni d'écran disparu.

# Plugin Claude AI Cockpit · journal des changements

Le numéro du plugin est celui du cockpit embarqué (`.claude-plugin/plugin.json`), fixé par la conversation principale.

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

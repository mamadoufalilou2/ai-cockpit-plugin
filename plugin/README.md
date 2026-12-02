# AI Business Cockpit (plugin Claude)

Identifiant du plugin : `ai-business-cockpit` (commandes `/ai-business-cockpit:…`). Le connecteur garde son nom « ai-cockpit », et le cockpit installé s'appelle toujours « AI Cockpit ».

Version 1.32.1 (la version fait foi dans `.claude-plugin/plugin.json`, qui est toujours celle du cockpit embarqué) · marché France, en français · un seul cockpit par client : entreprises suivies (Vue d’ensemble, Concurrents, Clients, Prospects, Fournisseurs, Partenaires, Actions), Marchés publics, Actualités et Optimisation des coûts. Données réelles ; les données du client restent dans son compte Claude, avec une copie dans l'espace de son entreprise sur les serveurs européens d'AI Cockpit quand la clé du plugin est activée (décision 122).

Pas à pas pour installer, vérifier et réinstaller : `INSTALLATION.md`.

Dans Claude Code (2.1.275 ou plus récent), en une ligne :

```
/plugin install ai-business-cockpit --marketplace mamadoufalilou2/ai-cockpit-plugin
```

## Prérequis

- **Compte Claude payant** (Pro, Max, Team ou Enterprise) : les plugins ne sont pas proposés au niveau gratuit.
- **Claude sur ordinateur (application) ou sur le web.** L'installation du cockpit (`/ai-business-cockpit:installer-cockpit`) publie un fichier d'environ 1 Mo comme artefact : elle demande **l'exécution de code activée** (Paramètres › Capacités) et **la publication d'artefacts avec capacités**. Sans cela, la compétence le dit au client et s'arrête, sans rien installer.

## Le connecteur

Le plugin crée le connecteur **« ai-cockpit »** (clé de `.mcp.json`), à l'adresse `https://ai-cockpits.spring-morning-332e.workers.dev/mcp`. Le cockpit déclare ce même nom dans ses capacités (`skills/installer-cockpit/assets/capacites.json`) : la plateforme relie l'artefact au connecteur par ce nom.

**Si le connecteur doit être ajouté à la main** (Paramètres › Connecteurs › Ajouter un connecteur personnalisé), donnez-lui exactement le nom « ai-cockpit », en minuscules, avec le tiret, et collez l'adresse ci-dessus. Un autre nom (« AI Cockpit » par exemple) peut laisser le cockpit sur « Branchez les données ».

## Contenu

| Chemin | Rôle |
|---|---|
| `.claude-plugin/plugin.json` | Nom, version (la même que le cockpit embarqué), licence |
| `.mcp.json` | Connecteur « ai-cockpit » (serveur des données, des demandes de service et de la copie en ligne du cockpit) |
| `skills/installer-cockpit/` | `/ai-business-cockpit:installer-cockpit` : publie le cockpit comme artefact dans le compte du client |
| `skills/installer-cockpit/assets/` | Le fichier du cockpit, son empreinte SHA-256 et `capacites.json` |
| `skills/desinstaller-cockpit/` | `/ai-business-cockpit:desinstaller-cockpit` : supprime le cockpit, après l'avertissement « toutes les données seront perdues » et une confirmation écrite |
| `skills/agent-ai-cockpit/` | Règles de l'agent : données réelles, une offre par carte, accord avant toute demande |
| `skills/economies/`, `skills/comparateur/`, `skills/demande-devis/` | `/ai-business-cockpit:economies`, `/ai-business-cockpit:comparateur`, `/ai-business-cockpit:demande-devis` : dans toute conversation, Claude interroge d'abord le connecteur, suit une méthode fixe et n'envoie une demande qu'avec l'accord du client |
| `skills/trouver-mes-concurrents/` | `/ai-business-cockpit:trouver-mes-concurrents` : recherche en ligne hors du cockpit, chaque entreprise vérifiée au registre, liste à ajouter page « Concurrents » |
| `skills/memoire-technique/`, `skills/verification-mensuelle/` | Mémoire technique et vérification mensuelle des marchés publics |
| `skills/publier-en-ligne/` | `/ai-business-cockpit:publier-en-ligne` : Propriété, publie le cockpit modifié sur le compte Cloudflare du client (connecteur Cloudflare, protection Access, clé d'API Claude posée dans Cloudflare) ; aucune clé dans la conversation |
| `skills/analyser-un-marche`, `skills/go-no-go` | `/ai-business-cockpit:analyser-un-marche` et `/ai-business-cockpit:go-no-go` (grille rendue dans la conversation) |

## Règles

- Données réelles uniquement ; les données du client restent dans son compte Claude ; avec la clé du plugin activée, le cockpit en garde une copie sur les serveurs européens d'AI Cockpit (veille de la semaine, e-mail du lundi, cockpit retrouvé sur le site).
- Le cockpit installé n'est jamais mis à jour : le client garde sa version et peut la modifier.
- Le fichier de `assets/` est l'artefact AI Cockpit, produit par `node outils/assembler-artefact.mjs entreprises` à la racine du dépôt (avec `capacites.json` et l'empreinte). Ne le modifiez jamais à la main.
- `.mcp.json` donne l'adresse du serveur. Elle est écrite dans chaque installation : si le serveur change d'adresse, l'ancienne doit continuer de répondre.
- Licence : licence d'utilisation d'AI Cockpit, dans les conditions générales (décision 101) : usage interne, sans revente, sans mise à disposition d'un tiers ; la clé du plugin ne sort pas de l'entreprise.

## Distribuer le plugin

Claude ajoute un plugin depuis une « marketplace » : un dépôt qui contient `.claude-plugin/marketplace.json` et le dossier du plugin. Ce dépôt-ci est privé : la marketplace des clients doit venir d'un dépôt public qui ne contient que le plugin (voir `INSTALLATION.md`, section « Pour le fondateur »).

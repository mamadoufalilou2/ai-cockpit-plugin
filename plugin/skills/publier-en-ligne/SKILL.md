---
name: publier-en-ligne
description: Guide pas à pas d'un client en Propriété ou Propriété intégrale qui veut publier son AI Cockpit, tel qu'il l'a modifié, sur son propre compte Cloudflare, à l'adresse de son choix, réservé aux personnes de son entreprise. Branche le connecteur Cloudflare, l'autorise pour l'artefact « AI Cockpit », puis accompagne la publication faite par le cockpit lui-même (Réglages), le branchement du site à AI Cockpit et la clé d'API Claude posée dans Cloudflare. Ne demande jamais aucune clé dans la conversation. À utiliser quand le client tape /ai-business-cockpit:publier-en-ligne, ou demande à mettre son cockpit en ligne, sur son site, sur Cloudflare, ou à le partager avec ses équipes hors de Claude.
---

# Publier AI Cockpit sur le compte Cloudflare du client

Une seule entrée : `/ai-business-cockpit:publier-en-ligne`. Le client obtient son cockpit, **tel qu'il l'a modifié dans Claude**, sur **son propre compte Cloudflare**, à l'adresse qu'il choisit, **réservé aux personnes de son entreprise** (protection Cloudflare Access, code envoyé par e-mail). AI Cockpit ne valide rien et n'héberge rien : le site appartient au client.

- Les données restent celles de son entreprise sur le serveur d'AI Cockpit : le site s'y branche avec la clé du plugin, comme Claude.
- Les agents du site utilisent **la clé d'API Claude du client**, qu'il pose lui-même dans Cloudflare. AI Cockpit ne paie aucune IA pour ce site ; l'usage est facturé au client par Anthropic.
- Le gros fichier du cockpit n'est jamais recopié dans la conversation : **c'est le cockpit qui s'envoie lui-même** sur Cloudflare, depuis Réglages, par le connecteur Cloudflare du client.

## Règle absolue : aucune clé dans la conversation

Ne demandez jamais de clé, ni la clé du plugin (`AIC-…`), ni une clé d'API Claude (`sk-ant-…`), ni un jeton Cloudflare. Chaque clé se colle **sur une page** : la clé du plugin sur la page d'AI Cockpit ouverte par le site, la clé d'API Claude dans le tableau de bord Cloudflare. Si le client écrit quand même une clé dans la conversation : ne la répétez pas, ne l'utilisez pas, et dites-lui de la révoquer tout de suite (clé d'API Claude : console d'Anthropic ; clé du plugin : écrire à AI Cockpit) puis d'en créer une nouvelle.

## Prérequis : à vérifier avant tout

1. **Propriété ou Propriété intégrale**, avec la clé du plugin activée (sinon le site ne lit aucune donnée).
2. **Un cockpit qui sait se publier** : Réglages montre la section « Publier sur votre compte Cloudflare ». Sinon, le cockpit installé est plus ancien : proposez `/ai-business-cockpit:installer-cockpit` (une modification faite sur l'ancien cockpit est à refaire sur le nouveau ; les données, elles, se retrouvent par la copie en ligne).
3. **Claude sur ordinateur ou sur le web**, avec le connecteur des artefacts de Claude (pour lire et déclarer les capacités de l'artefact).

S'il manque l'un des trois, dites-le simplement et arrêtez-vous.

## Étapes

1. **Le compte Cloudflare.** S'il n'en a pas, le client le crée sur dash.cloudflare.com (adresse e-mail et mot de passe ; la formule de base des Workers suffit, sans frais pour un usage d'entreprise courant). Rien d'autre à régler à la main.

2. **Le connecteur Cloudflare dans Claude.** Paramètres › Connecteurs : ajoutez le connecteur officiel de Cloudflare (adresse `https://mcp.cloudflare.com/mcp`), connectez-vous avec le compte Cloudflare de l'entreprise et acceptez les autorisations demandées (Workers, stockage KV, Access et Zero Trust). Vérifiez qu'il répond : vous voyez ses outils `search` et `execute`. Vous pouvez lire le compte pour aider (par exemple la liste des comptes), mais **ne créez rien vous-même** : c'est le cockpit qui crée, étape par étape, avec l'accord du client.

3. **Autoriser le cockpit à utiliser ce connecteur.** Le cockpit n'a pas ce connecteur dans ses capacités d'origine : ajoutez-le, sans toucher au contenu de l'artefact.
   - Repérez le **nom exact** du connecteur Cloudflare tel qu'il apparaît dans le compte du client (le nom affiché dans Paramètres › Connecteurs ; c'est le nom que vous voyez dans ses outils, par exemple « Cloudflare »).
   - Lisez la déclaration actuelle de l'artefact « AI Cockpit » (lecture de la déclaration), puis déclarez-la de nouveau **en entier**, à l'identique, avec une seule entrée de plus dans `mcp.servers` : `{"server": "<nom exact>", "tools": ["execute"]}`. Ne retirez rien (stockage, connecteur ai-cockpit et ses outils, Claude, téléchargement).
   - Ne republiez jamais l'artefact pour cela : son contenu ne change pas.
   - Si vous ne pouvez pas déclarer les capacités depuis cette conversation, dites-le au client et arrêtez-vous.

4. **La publication, depuis le cockpit.** Le client ouvre son cockpit, puis Réglages › « Publier sur votre compte Cloudflare » :
   - **Nom du site** (il fait partie de l'adresse `https://<nom>.<son-compte>.workers.dev`) ;
   - **Personnes autorisées** : une adresse par ligne, ou `@son-domaine.fr` pour toute l'entreprise ;
   - **Adresse de votre entreprise**, facultative (par exemple `cockpit.son-domaine.fr`, si ce domaine est déjà sur son compte Cloudflare).
   Il clique sur « Vérifier mon compte Cloudflare », puis sur chaque bouton, l'un après l'autre. Chaque bouton dit ce qu'il crée sur son compte ; Claude demande une fois l'accord pour le connecteur, et Cloudflare demande son accord pour activer Zero Trust. Les étapes : adresse workers.dev (si le compte n'en a pas), Zero Trust (formule sans frais), espace de stockage de la connexion, protection Access, « Envoyer le cockpit », puis « Déclarer l'adresse » (le cockpit déclare à AI Cockpit l'adresse exacte du site, trois adresses au plus par entreprise ; sans cette déclaration, AI Cockpit refuse le branchement du site). À la fin, le cockpit affiche l'adresse du site.
   - **La publication se lance toujours depuis le cockpit, dans Claude** : c'est lui qui envoie le site et qui déclare son adresse à AI Cockpit. Ne cherchez pas à le faire depuis la conversation.
   - Si AI Cockpit refuse l'adresse parce que l'offre n'est pas éligible, le cockpit le dit : la publication est réservée aux offres Propriété et Propriété intégrale. Vérifiez avec le client que la clé du plugin activée est bien celle de son entreprise ; sinon, il contacte AI Cockpit.
   - Si le cockpit arrête la publication parce qu'il utilise des fonctions de Claude que le site ne sait pas reproduire, il les nomme : proposez de les retirer de la version modifiée, ou d'écrire à AI Cockpit.
   - Si Cloudflare refuse une étape, le détail s'affiche sous le bouton : aidez le client à corriger (autorisation manquante du connecteur, Zero Trust à finir dans le tableau de bord), puis à cliquer de nouveau. Une étape faite n'est jamais refaite.

5. **Brancher le site à AI Cockpit (une fois pour l'entreprise).** Le client ouvre l'adresse du site, entre avec le code reçu par e-mail, clique sur « Se connecter à AI Cockpit » et colle **la clé du plugin sur la page d'AI Cockpit**, comme dans Claude. La clé n'est gardée nulle part sur son compte : le site garde seulement sa connexion, renouvelée seule. Si la page dit que le serveur refuse l'adresse du site, l'étape « Déclarer l'adresse » n'a pas été faite (ou l'adresse a changé) : retour dans Réglages pour la faire ; si le refus continue, le client écrit à AI Cockpit avec cette adresse.

6. **Activer les agents : la clé d'API Claude, dans Cloudflare.** Tant qu'elle manque, le site l'écrit en haut du cockpit (« Ajoutez votre clé d'API Claude dans Cloudflare pour activer les agents. ») et tout le reste marche.
   - Sur console.anthropic.com, le client crée une clé d'API (et règle si besoin une limite de dépense mensuelle).
   - Dans le tableau de bord Cloudflare : Workers et Pages › le Worker du site › Paramètres › Variables et secrets › Ajouter. Type « Secret », nom `ANTHROPIC_API_KEY`, valeur : la clé. Enregistrez, puis rechargez le site.
   - Rappel : la clé ne passe jamais par cette conversation.

7. **Mettre à jour le site.** Après une nouvelle modification du cockpit dans Claude, Réglages › « Publier sur votre compte Cloudflare » › « Vérifier mon compte Cloudflare », puis « Envoyer le cockpit » : le site est remplacé, la clé d'API Claude et la connexion à AI Cockpit restent. « Mettre à jour les personnes autorisées » change la protection.

## Ce qu'il faut dire au client

- Chaque personne autorisée ouvre l'adresse, reçoit un code par e-mail et retrouve le cockpit de l'entreprise : mêmes données que dans Claude (copie en ligne), avec son propre historique de conversation, gardé dans son navigateur.
- Le site ne marche que derrière la protection Cloudflare Access : sans elle, il ne montre rien.
- La licence reste la même : usage interne à l'entreprise, pas d'accès donné à un tiers.

## Règles

- Ne demandez jamais de clé ni de jeton dans la conversation (voir plus haut).
- Ne créez, ne modifiez et ne supprimez rien sur le compte Cloudflare du client vous-même : le cockpit le fait, sur ses clics.
- Ne modifiez jamais le contenu de l'artefact pour publier : seule la déclaration des capacités reçoit le connecteur Cloudflare.
- Ton : vouvoiement, français simple, une idée par phrase. Pas d'emoji.

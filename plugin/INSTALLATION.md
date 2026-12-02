# Installer AI Business Cockpit dans Claude · mode d'emploi

Pour le fondateur, qui installe le plugin comme un client, et pour les clients. Mis à jour le 1er décembre 2026 (copie en ligne du cockpit, décision 122 ; numéro du plugin fixé par la conversation principale).

## 1. Avant de commencer

- **Un compte Claude payant** : Pro, Max, Team ou Enterprise. D'après l'aide de Claude, les plugins sont proposés à tous les comptes payants, pas au niveau gratuit.
- **Claude sur ordinateur (application, onglet de conversation) ou sur le web.** Pas l'application mobile pour l'installation.
- **L'exécution de code activée** : Paramètres › Capacités, « Exécution de code et création de fichiers ». L'installation en a besoin pour lire le fichier du cockpit et vérifier son empreinte.
- **La clé du plugin** (elle commence par `AIC-`), remise par AI Cockpit avec le plugin. Elle reste dans l'entreprise.

## 2. Pour le fondateur : la marketplace publique (une fois, puis à chaque version)

Claude ajoute un plugin depuis une « marketplace » : un dépôt GitHub qui contient `.claude-plugin/marketplace.json` et le dossier du plugin. Le dépôt AI-Business-Cockipt est privé : un client ne peut pas s'en servir. Il faut un dépôt **public** qui ne contient **que** le plugin.

1. Le dépôt public est `mamadoufalilou2/ai-cockpit-plugin` (choix du fondateur du 30 novembre 2026, à déplacer plus tard dans une organisation). La conversation principale le met à jour à chaque version.
2. Copiez-y, depuis AI-Business-Cockipt, le fichier `.claude-plugin/marketplace.json` et le dossier `plugin/` en entier (sans rien d'autre du dépôt) :

   ```
   ai-cockpit-plugin/
   ├── .claude-plugin/marketplace.json   (« source »: « ./plugin »)
   └── plugin/                           (le dossier du plugin, tel quel)
   ```

3. Vérifiez avec Claude Code, à la racine de ce dépôt : `claude plugin validate ./plugin` doit finir par « Validation passed ».
4. À chaque nouvelle version publiée par la conversation principale, recopiez le dossier `plugin/` et `marketplace.json`. Ne publiez jamais un fichier sous un numéro déjà publié.
5. Fichier à télécharger : à la racine du dépôt public, `ai-business-cockpit.plugin`, une archive zip du contenu du dossier `plugin/` (`cd plugin && zip -qr -X ../ai-business-cockpit.plugin . -x "*.DS_Store"`), refaite à chaque version.

## 3. Retirer une ancienne version

À faire si un plugin AI Cockpit est déjà installé (par exemple une version d'essai). Le plugin s'appelle désormais « ai-business-cockpit » (AI Business Cockpit) : un ancien plugin « ai-cockpit » est un autre plugin pour Claude, qui ne se met pas à jour vers le nouveau nom. Retirez-le avant d'installer le nouveau, pour ne pas avoir deux plugins qui déclarent le même connecteur « ai-cockpit ». Les commandes deviennent `/ai-business-cockpit:…` ; le connecteur, lui, garde son nom « ai-cockpit », et les cockpits déjà installés n'ont rien à changer.

1. Dans Claude : menu **Customize** (barre de gauche) › onglet **Plugins** : retirez l'ancien plugin (« ai-cockpit » ou « AI Cockpit »).
2. Dans la même page, retirez sa marketplace : menu « … » de la marketplace › **Remove**.
3. Paramètres › Connecteurs : si un connecteur AI Cockpit a été ajouté à la main autrefois et que vous n'utilisez plus d'ancien cockpit, retirez-le, pour ne pas avoir deux connecteurs qui font la même chose.
4. Un ancien artefact « AI Cockpit » garde ses données. Téléchargez d'abord sa copie (« Réglages », « Copie de sécurité », « Télécharger une copie ») si vous voulez la reprendre dans le nouveau.

## 4. Installer le plugin

**Par téléchargement (le plus simple)** : téléchargez https://github.com/mamadoufalilou2/ai-cockpit-plugin/raw/main/ai-business-cockpit.plugin, puis **Customize** › **Plugins** › **Add** › **Upload plugin** et choisissez ce fichier. Un plugin installé par fichier ne se met pas à jour tout seul : à chaque nouvelle version, réinstallez le nouveau fichier.

**Par la marketplace (mises à jour automatiques)** :

1. **Customize** › **Plugins** › **Add** › **Add marketplace** › « Add from a repository » : saisissez `mamadoufalilou2/ai-cockpit-plugin` (le dépôt public de la section 2).
2. **Customize** › **Plugins** › **Discover** : choisissez « ai-business-cockpit » (AI Business Cockpit), puis **Add**.

## 5. Vérifier le connecteur

1. Ouvrez une nouvelle conversation.
2. Écrivez : « Appelle aicockpit_info_v1 ».
3. Claude doit répondre en quelques secondes avec la version du serveur AI Cockpit. Si Claude demande d'autoriser l'outil, acceptez.
4. **Authentification du connecteur : Se connecter maintenant.** Depuis le serveur 1.44.1, Claude la détecte et la propose tout seul ; si un ancien écran propose encore Aucune connexion, choisissez quand même Se connecter maintenant. Une fenêtre AI Cockpit s'ouvre, sans compte ni mot de passe : collez votre clé du plugin (AIC-…) dans le champ **Votre clé du plugin**, puis choisissez **Valider**. La fenêtre se ferme seule et la clé est activée. Sans clé sous la main, choisissez **Continuer sans clé** : les données d'AI Cockpit ne s'afficheront pas tant que la clé n'est pas activée (serveur 1.44.0) ; vous l'ajouterez plus tard (étape suivante). Sans cette connexion, la clé du plugin ne peut pas être activée. Laissez les en-têtes vides et le transport sur HTTP streamable. N'ajoutez pas un second connecteur à la main si le plugin en fournit déjà un : deux connecteurs ai-cockpit font échouer les questions (code invalid_request).
5. Le connecteur créé par le plugin s'appelle « ai-cockpit ». S'il n'apparaît pas (Paramètres › Connecteurs), ajoutez-le à la main : « Ajouter un connecteur personnalisé », nom exact « ai-cockpit » (minuscules, avec le tiret), adresse `https://ai-cockpits.spring-morning-332e.workers.dev/mcp`.
5. En secours seulement (clé non saisie dans la fenêtre de connexion) : écrivez « Active ma clé du plugin AI Cockpit : AIC-… », avec votre clé. Une fois la clé activée, la connexion le reste : Claude la renouvelle seul, et si AI Cockpit vous remet une nouvelle clé, les connexions déjà branchées continuent sans rien refaire (serveur 1.44.0). Seule une suspension de votre accès par AI Cockpit coupe les données ; rétabli, il revient de lui-même.

## 6. Installer le cockpit

1. Dans la même conversation, tapez `/ai-business-cockpit:installer-cockpit`.
2. Claude vérifie le connecteur (sans l'attendre s'il est lent), vérifie l'empreinte du fichier, puis publie l'artefact « AI Cockpit » avec ses capacités.
3. Si Claude répond qu'il ne peut pas installer le cockpit depuis cette conversation : vérifiez la section 1 (ordinateur ou web, exécution de code), puis recommencez dans une nouvelle conversation.

### Un second cockpit dans le même compte Claude (une autre entreprise)

Par exemple un cockpit par client suivi, chacun avec sa clé du plugin.

1. Tapez de nouveau `/ai-business-cockpit:installer-cockpit` et dites clairement que vous voulez un **second cockpit pour une autre entreprise**, avec son nom (par exemple « Client B »).
2. Claude publie un **nouvel** artefact, avec un titre distinct, par exemple « AI Cockpit · Client B ». Le premier cockpit n'est ni remplacé ni modifié : chaque artefact a son propre espace privé, et les données des deux ne se mélangent pas.
3. Chaque cockpit reste relié à l'entreprise avec laquelle il s'est synchronisé la première fois. Changez la clé du connecteur (section 5) selon le cockpit que vous ouvrez : si la clé active est celle de l'autre entreprise, le cockpit le dit en haut de la page et dans Réglages (« Ce cockpit est celui de … La clé active est celle de … : rien n'est synchronisé. ») et ne synchronise rien, dans un sens ni dans l'autre ; il garde et affiche ses propres données. Dès que sa clé revient, la synchronisation reprend, modifications en attente comprises.
4. Un cockpit neuf se relie à l'entreprise de la clé active lors de sa première synchronisation : activez la bonne clé avant de l'ouvrir la première fois.

## 7. Ouvrir le cockpit

1. Ouvrez l'artefact « AI Cockpit » (lien donné par Claude, ou liste de vos artefacts).
2. Claude demande une seule fois l'accord pour le stockage, le connecteur, Claude et les téléchargements : acceptez.

## 7 bis. Copie en ligne du cockpit (décision 122)

Dites au client, à l'installation : « Vos données sont aussi gardées sur les serveurs européens d'AI Cockpit (Cloudflare), pour la veille de la semaine, l'e-mail du lundi et pour retrouver votre cockpit sur le site si vous quittez Claude. »

1. La copie en ligne marche dès que la clé du plugin est activée sur la connexion (section 5). Le serveur reconnaît l'entreprise par cette clé, rien d'autre.
2. À chaque ouverture, le cockpit lit sa copie en ligne et la réunit avec ses données ; à chaque modification, il garde d'abord dans le compte Claude, puis envoie la copie. Sans réseau, il réessaie seul.
3. Un client qui avait un cockpit sur le site (passage Abonnement → Propriété) retrouve tout dans le plugin à la première ouverture ; ce que le plugin avait déjà est gardé aussi.
4. Sans clé activée : le cockpit s'ouvre, dans le compte Claude seulement, mais les données d'AI Cockpit ne s'affichent pas (serveur 1.44.0) ; le premier écran « Activez votre clé du plugin » dit comment faire, et la page Réglages dit que la copie en ligne n'est pas active. La copie démarre à l'ouverture suivante, une fois la clé activée.
5. L'historique des conversations avec l'agent reste dans le compte Claude : il n'est pas copié.
6. Pour l'e-mail du lundi : le réglage des destinataires apparaît dans Réglages quand la copie en ligne est active.
7. Un cockpit installé avant le plugin 1.27.0 n'a pas cette copie : réinstallez-le (`/ai-business-cockpit:installer-cockpit`) après avoir téléchargé sa copie de sécurité.
8. Le cockpit reste relié à l'entreprise de sa première synchronisation. Avec la clé d'une autre entreprise, rien n'est synchronisé et un bandeau le dit (voir « Un second cockpit », section 6).

## 7 ter. Publier le cockpit sur le compte Cloudflare du client (Propriété)

Un client en Propriété ou Propriété intégrale peut publier son cockpit, tel qu'il l'a modifié dans Claude, sur **son propre compte Cloudflare**, à l'adresse de son choix, réservé aux personnes de son entreprise. AI Cockpit ne valide rien et n'héberge rien. Commande : `/ai-business-cockpit:publier-en-ligne`.

1. Le client crée son compte Cloudflare s'il n'en a pas.
2. Il branche le connecteur officiel de Cloudflare dans Claude (Paramètres › Connecteurs, adresse `https://mcp.cloudflare.com/mcp`).
3. La compétence ajoute ce connecteur (outil `execute`, sous son nom exact dans le compte du client) à la déclaration des capacités de l'artefact « AI Cockpit », sans republier l'artefact. Les capacités d'origine (`assets/capacites.json`) ne le contiennent pas : un client qui ne publie pas n'a rien à autoriser.
4. Dans le cockpit, Réglages › « Publier sur votre compte Cloudflare » : nom du site, personnes autorisées (adresses ou `@domaine`), adresse de l'entreprise facultative, puis un bouton par étape (adresse workers.dev, Zero Trust, stockage de la connexion, protection Access, « Envoyer le cockpit », « Déclarer l'adresse »). Le cockpit s'envoie lui-même, compressé, sans les données du client ; rien ne passe par les serveurs d'AI Cockpit. **La publication se lance toujours depuis le cockpit dans Claude** : c'est lui qui déclare à AI Cockpit l'adresse exacte du site (`https://<adresse>/brancher/retour`, outil `aicockpit_site_propre_v1`, trois adresses au plus, offres Propriété et Propriété intégrale seulement). Sans cette déclaration, le serveur refuse le branchement du site ; une offre non éligible reçoit un message clair.
5. Sur le site, une personne autorisée clique sur « Se connecter à AI Cockpit » et colle la clé du plugin sur la page d'AI Cockpit (une fois pour l'entreprise). Le site garde sa connexion dans son espace KV, jamais la clé.
6. Le client pose sa clé d'API Claude comme secret `ANTHROPIC_API_KEY` du Worker, dans le tableau de bord Cloudflare. Sans elle, le site le dit en haut du cockpit et les agents restent éteints.

Aucune clé ne passe jamais par la conversation. Le site refuse toute requête sans jeton Cloudflare Access valide : un mauvais réglage d'Access ne publie rien. Le cockpit doit venir d'un plugin qui contient cette publication (version à venir) ; un cockpit plus ancien est à réinstaller.

## 8. Contrôles

- L'accueil affiche « Votre société ». Saisissez le nom ou le SIREN, puis « Chercher » : la société apparaît avec son SIREN ; cliquez sur « Choisir ».
- Le menu apparaît : « Vue d’ensemble », « Concurrents », « Clients », « Prospects », « Fournisseurs », « Partenaires », « Actions », « Actualités », « Marchés publics », « Optimisation des coûts », « Réglages ».
- Si l'accueil affiche « Branchez les données » après « Chercher » : le connecteur n'est pas relié. Vérifiez son nom (« ai-cockpit », section 5), rechargez la page.
- « Marchés publics » › « Recherche » : une recherche par mot-clé et département affiche des avis datés, avec leur source.
- « Réglages » › « Copie de sécurité » › « Télécharger une copie » : un fichier est téléchargé.
- « Réglages » › « Brief de la semaine » : avec la clé activée, la phrase sur les serveurs européens d'AI Cockpit et la liste des destinataires de l'e-mail du lundi ; sans clé, une phrase dit que la copie en ligne n'est pas active.
- Pour une copie existante : « Importer une copie de sécurité » à l'accueil, ou « Réglages » › « Copie de sécurité » › « Importer une copie ».

## 9. Points encore incertains

- **Dépôt public** : il n'existe pas encore. Le fondateur doit le créer (section 2) avant de donner le plugin aux clients ; d'après l'aide de Claude, les dépôts github.com sont acceptés, sans dire si un dépôt privé l'est.
- **Nom du connecteur** : dans une session de Claude où le plugin est installé, le connecteur apparaît sous le nom « ai-cockpit », et le cockpit déclare ce nom. Le nom affiché dans l'écran des connecteurs reste à confirmer au premier essai. Le cockpit cherche le connecteur sans tenir compte des majuscules, des espaces ni des tirets, mais la plateforme relie l'artefact au connecteur par le nom déclaré : en cas de doute, le connecteur ajouté à la main s'appelle « ai-cockpit ».
- **Texte du cockpit** : l'écran « Branchez les données » dit encore de nommer le connecteur « AI Cockpit » ; la correction est demandée au chantier du cockpit. Suivez ce mode d'emploi (« ai-cockpit »).
- **Surfaces** : les compétences marchent dans les conversations sur le web et dans l'application ; l'installation du cockpit demande en plus l'exécution de code et la publication d'artefacts. Le comportement sur mobile n'est pas vérifié.
- **Taille du fichier** : le cockpit pèse environ 1 Mo. Si Claude refuse de publier un fichier de cette taille par son chemin, AI Cockpit fait la mise en service avec le client.
- **Clé du plugin pour la Propriété** : la date de fin affichée à l'activation de la clé suit l'abonnement ; le cas de la Propriété (sans date de fin) reste à décider.

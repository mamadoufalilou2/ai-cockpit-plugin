# Installer AI Cockpit dans Claude · mode d'emploi

Pour le fondateur, qui installe le plugin comme un client, et pour les clients. Mis à jour le 30 novembre 2026 (plugin 1.25.0).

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
5. Fichier à télécharger : à la racine du dépôt public, `ai-cockpit.plugin`, une archive zip du contenu du dossier `plugin/` (`cd plugin && zip -qr -X ../ai-cockpit.plugin . -x "*.DS_Store"`), refaite à chaque version.

## 3. Retirer une ancienne version

À faire si un plugin AI Cockpit est déjà installé (par exemple une version d'essai).

1. Dans Claude : menu **Customize** (barre de gauche) › onglet **Plugins** : retirez le plugin AI Cockpit.
2. Dans la même page, retirez sa marketplace : menu « … » de la marketplace › **Remove**.
3. Paramètres › Connecteurs : si un connecteur AI Cockpit a été ajouté à la main autrefois et que vous n'utilisez plus d'ancien cockpit, retirez-le, pour ne pas avoir deux connecteurs qui font la même chose.
4. Un ancien artefact « AI Cockpit » garde ses données. Téléchargez d'abord sa copie (« Réglages », « Copie de sécurité », « Télécharger une copie ») si vous voulez la reprendre dans le nouveau.

## 4. Installer le plugin

**Par téléchargement (le plus simple)** : téléchargez https://github.com/mamadoufalilou2/ai-cockpit-plugin/raw/main/ai-cockpit.plugin, puis **Customize** › **Plugins** › **Add** › **Upload plugin** et choisissez ce fichier. Un plugin installé par fichier ne se met pas à jour tout seul : à chaque nouvelle version, réinstallez le nouveau fichier.

**Par la marketplace (mises à jour automatiques)** :

1. **Customize** › **Plugins** › **Add** › **Add marketplace** › « Add from a repository » : saisissez `mamadoufalilou2/ai-cockpit-plugin` (le dépôt public de la section 2).
2. **Customize** › **Plugins** › **Discover** : choisissez « ai-cockpit », puis **Add**.

## 5. Vérifier le connecteur

1. Ouvrez une nouvelle conversation.
2. Écrivez : « Appelle aicockpit_info_v1 ».
3. Claude doit répondre en quelques secondes avec la version du serveur AI Cockpit. Si Claude demande d'autoriser l'outil, acceptez.
4. **Authentification du connecteur : choisissez Se connecter maintenant**, jamais Aucune connexion, même si Claude affiche Détecté à côté. Une fenêtre AI Cockpit s'ouvre, sans compte ni mot de passe : collez votre clé du plugin (AIC-…) dans le champ **Votre clé du plugin**, puis choisissez **Valider**. La fenêtre se ferme seule et la clé est activée. Sans clé sous la main, choisissez **Continuer sans clé** : données de base seulement, vous ajouterez la clé plus tard (étape suivante). Sans cette connexion, la clé du plugin ne peut pas être activée. Laissez les en-têtes vides et le transport sur HTTP streamable. N'ajoutez pas un second connecteur à la main si le plugin en fournit déjà un : deux connecteurs ai-cockpit font échouer les questions (code invalid_request).
5. Le connecteur créé par le plugin s'appelle « ai-cockpit ». S'il n'apparaît pas (Paramètres › Connecteurs), ajoutez-le à la main : « Ajouter un connecteur personnalisé », nom exact « ai-cockpit » (minuscules, avec le tiret), adresse `https://ai-cockpits.spring-morning-332e.workers.dev/mcp`.
5. En secours seulement (clé non saisie dans la fenêtre de connexion) : écrivez « Active ma clé du plugin AI Cockpit : AIC-… », avec votre clé.

## 6. Installer le cockpit

1. Dans la même conversation, tapez `/ai-cockpit:installer-cockpit`.
2. Claude vérifie le connecteur (sans l'attendre s'il est lent), vérifie l'empreinte du fichier, puis publie l'artefact « AI Cockpit » avec ses capacités.
3. Si Claude répond qu'il ne peut pas installer le cockpit depuis cette conversation : vérifiez la section 1 (ordinateur ou web, exécution de code), puis recommencez dans une nouvelle conversation.

## 7. Ouvrir le cockpit

1. Ouvrez l'artefact « AI Cockpit » (lien donné par Claude, ou liste de vos artefacts).
2. Claude demande une seule fois l'accord pour le stockage, le connecteur, Claude et les téléchargements : acceptez.

## 8. Contrôles

- L'accueil affiche « Votre société ». Saisissez le nom ou le SIREN, puis « Chercher » : la société apparaît avec son SIREN ; cliquez sur « Choisir ».
- Le menu apparaît : « Vue d’ensemble », « Concurrents », « Clients », « Prospects », « Fournisseurs », « Partenaires », « Actions », « Actualités », « Marchés publics », « Optimisation des coûts », « Réglages ».
- Si l'accueil affiche « Branchez les données » après « Chercher » : le connecteur n'est pas relié. Vérifiez son nom (« ai-cockpit », section 5), rechargez la page.
- « Marchés publics » › « Recherche » : une recherche par mot-clé et département affiche des avis datés, avec leur source.
- « Réglages » › « Copie de sécurité » › « Télécharger une copie » : un fichier est téléchargé.
- Pour une copie existante : « Importer une copie de sécurité » à l'accueil, ou « Réglages » › « Copie de sécurité » › « Importer une copie ».

## 9. Points encore incertains

- **Dépôt public** : il n'existe pas encore. Le fondateur doit le créer (section 2) avant de donner le plugin aux clients ; d'après l'aide de Claude, les dépôts github.com sont acceptés, sans dire si un dépôt privé l'est.
- **Nom du connecteur** : dans une session de Claude où le plugin est installé, le connecteur apparaît sous le nom « ai-cockpit », et le cockpit déclare ce nom. Le nom affiché dans l'écran des connecteurs reste à confirmer au premier essai. Le cockpit cherche le connecteur sans tenir compte des majuscules, des espaces ni des tirets, mais la plateforme relie l'artefact au connecteur par le nom déclaré : en cas de doute, le connecteur ajouté à la main s'appelle « ai-cockpit ».
- **Texte du cockpit** : l'écran « Branchez les données » dit encore de nommer le connecteur « AI Cockpit » ; la correction est demandée au chantier du cockpit. Suivez ce mode d'emploi (« ai-cockpit »).
- **Surfaces** : les compétences marchent dans les conversations sur le web et dans l'application ; l'installation du cockpit demande en plus l'exécution de code et la publication d'artefacts. Le comportement sur mobile n'est pas vérifié.
- **Taille du fichier** : le cockpit pèse environ 1 Mo. Si Claude refuse de publier un fichier de cette taille par son chemin, AI Cockpit fait la mise en service avec le client.
- **Clé du plugin pour la Propriété** : la date de fin affichée à l'activation de la clé suit l'abonnement ; le cas de la Propriété (sans date de fin) reste à décider.

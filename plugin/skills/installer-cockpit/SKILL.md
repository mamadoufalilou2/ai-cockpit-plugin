---
name: installer-cockpit
description: Installe AI Cockpit dans le compte Claude du client (entreprises suivies, marchés publics, actualités, optimisation des coûts). Crée l'artefact à partir du fichier HTML embarqué, à l'identique, avec ses capacités (stockage privé, connecteur AI Cockpit, Claude du compte, téléchargement), puis guide le client vers le premier lancement. Demande Claude sur ordinateur ou sur le web, avec l'exécution de code et la publication d'artefacts. À utiliser quand le client tape /installer-cockpit (ou /ai-business-cockpit:installer-cockpit), ou demande à installer, réinstaller ou ouvrir son AI Cockpit.
---

# Installer AI Cockpit

C'est la seule entrée d'installation de ce plugin : `/ai-business-cockpit:installer-cockpit`. AI Cockpit est **un seul artefact par entreprise cliente**, pour la France, en français (un second cockpit dans le même compte Claude est possible pour une autre entreprise, voir l'étape 1). Il réunit :
- **Entreprises suivies** : vue d'ensemble, concurrents, clients, prospects, fournisseurs, partenaires, actions, fiches d'entreprise (registre des entreprises, BODACC, comptes publiés, marchés gagnés, résultats BOAMP) ;
- **Marchés publics** : derniers avis (d'après les recherches enregistrées), recherche, recherches enregistrées, marchés suivis, marchés attribués (qui gagne quoi, « Analyser » un acheteur) ;
- **Actualités** : le brief de la semaine sur les entreprises suivies ;
- **Optimisation des coûts** : frais généraux, « Rejoindre le groupe » et « Être rappelé ».

Ne promettez aucun autre module.

## Prérequis : à vérifier avant tout

L'installation publie un fichier d'environ 1 Mo, par son chemin, comme artefact avec des capacités. Il faut donc, dans cette conversation :
1. **Claude sur ordinateur (application) ou sur le web**, avec un compte payant (Pro ou plus). L'application mobile ne sait pas installer le cockpit.
2. **L'exécution de code activée** (dans Claude : Paramètres › Capacités, « Exécution de code et création de fichiers »), pour lire le fichier du plugin et calculer son empreinte.
3. **Un outil de publication d'artefact qui publie un fichier par son chemin et déclare ses capacités** (connecteur des artefacts de Claude).

S'il manque l'un des trois, ne tentez rien d'autre : ne recopiez pas le fichier, ne publiez pas une version réduite. Dites simplement au client :

> « Je ne peux pas installer votre cockpit depuis cette conversation. Ouvrez Claude sur votre ordinateur ou sur le web, vérifiez que l'exécution de code est activée (Paramètres › Capacités), puis tapez de nouveau /ai-business-cockpit:installer-cockpit. Si cela ne marche toujours pas, AI Cockpit fait la mise en service avec vous. »

Le cockpit est une page HTML complète, déjà prête, rangée dans `assets/`. Votre rôle : la publier comme artefact dans le compte du client, **sans en changer un seul caractère**, puis l'accompagner vers le premier lancement.

## Fichiers

| Fichier | Rôle |
|---|---|
| `assets/ai-cockpit-1.33.0.html` | Le cockpit. Aucune donnée de client. |
| `assets/ai-cockpit-1.33.0.html.sha256` | Empreinte SHA-256 du fichier, pour vérifier qu'il est intact. |
| `assets/capacites.json` | Les capacités à déclarer, avec le nom du connecteur (« ai-cockpit ») et la liste exacte de ses outils utilisés par le cockpit. |

## Étapes

1. **Ne créez pas de doublon.** Si le client a déjà un artefact « AI Cockpit », ouvrez-le plutôt que d'en créer un autre : ses données vivent dans ce premier artefact. Ne le remplacez pas de vous-même : il peut l'avoir modifié.

   **Second cockpit, pour une autre entreprise.** Seulement si le client le demande clairement (par exemple un cockpit par client qu'il suit, chacun avec sa propre clé du plugin) : publiez un **nouvel** artefact (une nouvelle publication, jamais une nouvelle version du premier : le premier et ses données restent intacts), avec un titre distinct qui nomme l'entreprise, par exemple « AI Cockpit · Client B ». Chaque artefact a son propre espace privé : les données des deux cockpits ne se mélangent pas. Dites-lui que chaque cockpit reste relié à l'entreprise de sa première synchronisation : quand la clé active du connecteur est celle de l'autre entreprise, ce cockpit le dit en haut de la page et ne synchronise rien jusqu'au retour de sa clé.

2. **Vérifiez le connecteur, sans attendre.** Appelez une fois `aicockpit_info_v1`. S'il répond, tout va bien. S'il ne répond pas tout de suite, ou répond une erreur, **continuez l'installation sans attendre ni réessayer** : le cockpit explique lui-même, à son premier lancement, comment brancher le connecteur. Le connecteur créé par le plugin s'appelle « ai-cockpit » ; s'il faut l'ajouter à la main, il porte ce nom exact (voir le `README.md` du plugin).

   **Clé du plugin.** AI Cockpit remet au client, avec le plugin, une clé qui commence par `AIC-`. Si `aicockpit_info_v1` a répondu sans montrer d'accès client (`acces.niveau` différent de `payant`), demandez-lui sa clé, puis appelez `aicockpit_activer_abonnement_v1` avec la clé qu'il a écrite lui-même, telle quelle. Ne devinez jamais une clé, et ne la recopiez dans aucun fichier ni aucune réponse. Sans clé, avec une clé refusée, ou si le connecteur ne répond pas, continuez l'installation : le client pourra activer sa clé plus tard, et la demander à AI Cockpit s'il ne l'a pas. Dites-lui que, tant que la clé n'est pas activée, le cockpit s'ouvre mais n'affiche aucune donnée d'AI Cockpit (registre des entreprises, marchés publics, BODACC) : son premier écran explique comment l'activer.

3. **Vérifiez que le fichier est intact, sans le recopier.** Ne recopiez jamais le fichier à la main et ne le résumez pas. Calculez son empreinte SHA-256 avec l'exécution de code (par exemple `sha256sum`) et comparez-la au fichier `.sha256`. Si elle ne correspond pas, arrêtez-vous et dites-le au client.

4. **Publiez l'artefact à l'identique :**
   - contenu : le fichier HTML **verbatim**, publié directement à partir de son chemin dans `assets/` (jamais retapé). Ne reformatez rien, ne traduisez rien, n'ajoutez ni exemple ni donnée ;
   - titre : « AI Cockpit » (pour un second cockpit : « AI Cockpit · » suivi du nom de l'entreprise, voir l'étape 1) ;
   - capacités : celles de `assets/capacites.json`, telles quelles (pour une nouvelle page : publier, puis déclarer les capacités) :
     - `db` et `user` : toutes les données du cockpit vont dans l'**espace privé** de la personne, dans son compte Claude. Personne d'autre ne les voit, même si l'artefact est partagé ;
     - `mcp` : le connecteur « ai-cockpit » et la liste exacte de ses outils (dont la copie en ligne du cockpit, voir l'étape 5) ;
     - `sample` : Claude du compte du client (conversation en haut de chaque page, analyse d'un marché ou d'un acheteur, lecture d'une facture ou d'un contrat), toujours à relire ;
     - `downloads` : « Télécharger une copie » (copie de sécurité).
   - Ne déclarez jamais `permissions` : cette capacité est intégrée.
   - Si la publication par le chemin ou la déclaration des capacités échoue, dites au client le message de la section « Prérequis », et dites en une phrase ce qui a échoué.

5. **Accompagnez le premier lancement**, en quelques phrases simples :
   - le cockpit demande le nom ou le SIREN de la société (« Votre société »), cherche dans le registre des entreprises et fait choisir la bonne fiche ;
   - un client qui a une copie de sécurité (de ce cockpit ou des anciens artefacts Marchés publics et Concurrents) peut l'importer : sur la page d'accueil (« Importer une copie de sécurité ») ou dans Réglages › Copie de sécurité (« Importer une copie ») ;
   - Claude demande **une seule fois** son accord pour le connecteur, Claude et le stockage. S'il refuse, le cockpit fonctionne quand même et dit ce qui manque.
   - dites-lui, avec cette phrase exacte : « Vos données sont aussi gardées sur les serveurs européens d'AI Cockpit (Cloudflare), pour la veille de la semaine, l'e-mail du lundi et pour retrouver votre cockpit sur le site si vous quittez Claude. » Cette copie en ligne marche dès que la clé du plugin est activée sur la connexion ; sans clé, le cockpit reste dans son compte Claude et le dit dans Réglages. L'historique de ses conversations avec l'agent reste dans son compte Claude.

## Règles

- Données réelles uniquement : n'écrivez jamais de données dans le fichier, même « pour montrer ».
- Pas de mise à jour automatique : la version installée reste celle du client, qui peut la modifier.
- Installez le fichier à l'identique. Si le client demande une modification du cockpit, dites en une phrase qu'elle peut empêcher l'import de ses copies de sécurité de fonctionner, et attendez son accord.
- Après l'installation, montrez au client « Télécharger une copie » (Réglages › Copie de sécurité) : sans clé du plugin activée, ses données n'existent que dans ce cockpit. Le cockpit rappelle la copie en orange après 30 jours, en rouge après 60.
- N'appelez jamais vous-même `aicockpit_espace_v1` ni `aicockpit_espace_ecrire_v1` : ils sont réservés au cockpit, qui garde lui-même sa copie en ligne.
- Pour supprimer le cockpit, une seule entrée : `/ai-business-cockpit:desinstaller-cockpit` (avertissement « toutes les données seront perdues » et confirmation écrite). Ne supprimez jamais un cockpit depuis cette compétence.
- Ne proposez ni commande `/mon-point`, ni tâche planifiée. Seule exception : le suivi d'une demande de devis, proposé par `/ai-business-cockpit:demande-devis`.
- Ton : vouvoiement, français simple, encourageant mais honnête. Pas d'emoji.
- N'installez jamais une version modifiée ou réduite à la place du fichier.

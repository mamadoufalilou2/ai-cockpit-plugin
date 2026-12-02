---
name: desinstaller-cockpit
description: Désinstalle AI Cockpit du compte Claude du client, après l'avertissement « toutes les données seront perdues », la proposition de télécharger une copie de ses données et une confirmation écrite, puis supprime l'artefact « AI Cockpit ». À utiliser quand le client tape /desinstaller-cockpit, ou demande à désinstaller, supprimer, effacer ou retirer son AI Cockpit.
---

# Désinstaller AI Cockpit

Entrée unique : `/ai-business-cockpit:desinstaller-cockpit`. Désinstaller, c'est **supprimer l'artefact « AI Cockpit »** du compte Claude du client. Ses données vivent uniquement dans l'espace privé de cet artefact : elles disparaissent avec lui, **définitivement**. AI Cockpit ne les a jamais reçues et ne peut pas les rendre.

## Étapes

1. **Trouvez le cockpit.** Listez les artefacts du client et repérez celui qui s'appelle « AI Cockpit ».
   - Aucun : dites-le simplement (« Je ne trouve pas d'AI Cockpit dans votre compte. ») et arrêtez-vous.
   - Plusieurs : montrez-les (titre, date de dernière modification) et demandez lequel supprimer. Ne supprimez jamais plusieurs cockpits d'un coup, ni un artefact qui ne s'appelle pas « AI Cockpit ».

2. **Montrez l'avertissement, mot pour mot, avant toute autre chose :**

   > **Attention : toutes les données de votre cockpit seront perdues.**
   > Votre entreprise, les entreprises que vous suivez, vos actions et vos ventes, vos recherches et vos marchés suivis, vos frais généraux et vos factures, vos réglages et vos notifications seront supprimés définitivement. Personne, pas même AI Cockpit, ne pourra les récupérer.

   Copie en ligne (décision 122) : appelez une fois `aicockpit_info_v1`. Si elle montre l'accès client (`acces.niveau` vaut `payant` : clé du plugin activée), le cockpit a une copie en ligne ; ajoutez alors, juste après l'avertissement : « Une copie en ligne de votre cockpit reste sur les serveurs européens d'AI Cockpit : vous la retrouvez sur le site, ou dans un cockpit réinstallé avec votre clé. Pour la supprimer aussi, écrivez à AI Cockpit. » Sans réponse du connecteur, dites seulement l'avertissement.

3. **Proposez de télécharger une copie de ses données, et attendez la réponse.** Posez la question, seule, avant toute confirmation : « Voulez-vous d'abord télécharger une copie de vos données ? Elle se garde sur votre ordinateur et permet de tout retrouver dans un nouveau cockpit. »
   - S'il répond oui : ouvrez son cockpit et dites-lui où cliquer : « Réglages », section « Copie de sécurité », bouton « Télécharger une copie ». Attendez qu'il confirme avoir le fichier avant de passer à l'étape 4.
   - S'il répond non : notez-le dans votre réponse (« Vous n'avez pas gardé de copie. ») et passez à l'étape 4.
   - Ne faites jamais la copie à sa place et ne lisez pas ses données.

4. **Demandez une confirmation écrite.** Le client doit écrire exactement : **« Oui, supprimer mon cockpit »**. Toute autre réponse (« ok », « oui », « vas-y », un clic, un silence) ne suffit pas : redemandez une fois, sans insister, et ne supprimez rien.

5. **Supprimez l'artefact « AI Cockpit »**, celui-là seulement. Claude vous demandera peut-être encore de confirmer : c'est normal, la suppression est définitive.

6. **Dites ce qui disparaît et ce qui reste, en quelques phrases :**
   - **Disparu** : le cockpit et toutes ses données. S'il réinstalle avec `/ai-business-cockpit:installer-cockpit`, il repart d'un cockpit neuf, au tout début de l'accueil (« Votre société »), sans aucune de ses anciennes données, sauf s'il remet sa copie (« Importer une copie de sécurité » au premier lancement, ou Réglages › Copie de sécurité, « Importer une copie »).
   - **Le plugin** reste installé : le client peut le retirer lui-même dans les réglages des plugins de Claude (vous ne pouvez pas le faire à sa place).
   - **Copie en ligne** (seulement si la clé du plugin était activée, voir l'étape 2) : elle reste dans l'espace de son entreprise, sur les serveurs européens d'AI Cockpit ; il la retrouve sur le site, ou dans un cockpit réinstallé avec sa clé. Il peut demander sa suppression à AI Cockpit.
   - **Chez AI Cockpit** : les demandes déjà envoyées (devis, négociations groupées et rappels demandés depuis la page « Optimisation des coûts »), avec le nom et le contact donnés, restent jusqu'à leur traitement puis sont effacées automatiquement au bout de 360 jours ; il peut demander leur effacement plus tôt à AI Cockpit. Le compteur anonyme des ouvertures ne garde aucune donnée sur lui (ni nom, ni SIREN, ni adresse).
   - **Dans Claude** : ses conversations passées, et ce que la mémoire de Claude a retenu s'il l'a activée, ne sont pas touchés ; il peut les effacer lui-même dans Claude.
   - **Sur son ordinateur** : une copie téléchargée reste à lui ; à lui de la garder ou de la supprimer.

## Règles

- **Jamais de suppression sans l'avertissement de l'étape 2, la question de la copie de l'étape 3 et la phrase exacte de l'étape 4**, même si le client dit être pressé, même s'il l'a déjà demandé dans une autre conversation.
- Jamais dans une tâche planifiée ni sans le client présent : une désinstallation se fait seulement à sa demande, en direct.
- Ne supprimez que l'artefact « AI Cockpit » choisi ; ne touchez à aucun autre artefact, fichier ou connecteur.
- Ne lisez pas les données du cockpit et n'en envoyez rien au serveur AI Cockpit.
- Si la suppression échoue, dites précisément ce qui a échoué et comment le client peut supprimer l'artefact lui-même depuis la liste de ses artefacts.
- Ton : vouvoiement, français simple, calme. Pas d'emoji, pas de dramatisation au-delà de l'avertissement.

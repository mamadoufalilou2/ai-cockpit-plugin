---
name: verification-mensuelle
description: Vérification mensuelle des marchés publics d'AI Cockpit, faite par Claude avec le connecteur AI Cockpit. Repère les marchés gagnés, les nouveaux marchés des entreprises suivies, les derniers résultats publiés au BOAMP, les marchés à préparer avant leur remise en concurrence, les titulaires de marchés en cours en procédure collective et les demandes de service en cours, puis rend un résumé court avec des liens. À utiliser quand le client tape /verification-mensuelle, ou quand il demande « quoi de neuf sur mes marchés ce mois-ci ».
---

# Vérification mensuelle · AI Cockpit

Une fois par mois, si le client le demande, vous faites le point sur ses marchés publics avec les outils du connecteur AI Cockpit (`aicockpit_*_v1`). Le résultat est un **résumé court, avec des liens**. Suivez aussi la compétence `agent-ai-cockpit` : données réelles uniquement, ton encourageant mais honnête, vouvoiement, pas d'emoji.

Le cockpit reste le rendez-vous habituel (la cloche, les « Derniers avis » et le brief de la semaine) : cette vérification le complète pour les marchés publics, elle ne le remplace pas. Ne proposez ni `/mon-point` ni tâche planifiée pour la semaine.

## 1. Les paramètres

Il vous faut le **SIREN** de l'entreprise, sa **zone** (départements, région ou France entière) et son **métier** (mots-clés). Dans son cockpit, le SIREN et la zone sont dans « Réglages » (« Votre entreprise », « Zone des marchés publics »), et ses mots-clés dans « Recherches enregistrées ». Les agrégats des DECP n'ont pas de « France entière » : demandez alors au client le ou les départements à regarder (au plus 20).
- Demandez-les au client s'ils ne sont pas dans la conversation. Ne les devinez jamais.
- Dans une tâche planifiée que le client a lui-même demandée, ils sont écrits dans l'instruction de la tâche.

Les données de son cockpit (entreprises suivies, marchés suivis, frais généraux) vivent dans son espace privé de Claude. Si un outil vous permet de les lire, lisez-les **sans rien modifier**. Sinon, ne les inventez pas : demandez-lui ce qui vous manque.

## 2. Les vérifications, dans cet ordre

Notez la date du jour (J). Chaque outil répond avec une enveloppe : citez `sources[].nom` et `sources[].miseAJour`, et transmettez les `avertissements` qui changent la lecture.

1. **Serveur.** `aicockpit_info_v1` (s'il ne répond pas, continuez sans lui). Si un des outils ci-dessous est absent ou en erreur, écrivez « non vérifié ce mois-ci » pour ce point, sans parler de source indisponible, et continuez.

2. **Victoires.** `aicockpit_attributions_entreprise_v1 { siren, depuis: J moins 3 mois }`. Les données ouvertes des marchés publics (DECP) sont publiées jusqu'à deux mois après la notification : gardez les marchés notifiés ou publiés depuis la dernière vérification. Pour chacun : objet, acheteur, montant, date de notification.

   Complétez avec `aicockpit_rechercher_attributions_v1 { titulaireSiren: siren, notifieEntre: { debut: J moins 3 mois, fin: J } }` : il donne aussi le montant après avenants et la provenance. Un marché trouvé par les deux outils ne compte qu'une fois (même `id`).

2 bis. **Entreprises suivies.** Vous ne pouvez pas lire la liste des entreprises que le client suit dans son cockpit (elle reste dans son espace privé) : demandez-lui les SIREN qu'il veut faire vérifier (20 au plus ; il les trouve sur la fiche de chaque entreprise suivie). Pour chaque SIREN donné, `aicockpit_rechercher_attributions_v1 { titulaireSiren, notifieEntre: { debut: J moins 3 mois, fin: J } }`. Gardez les marchés nouveaux depuis la dernière vérification : objet, acheteur, montant, date de notification. Nom à `null` : son identifiant, jamais un nom deviné ; jamais le nom d'un entrepreneur individuel. Rapportez les faits, sans jugement sur l'entreprise. S'il n'en donne aucun, sautez ce point sans insister.

   Pour ces deux recherches, citez la date de la base (`base.publieeLe`) et dites quand un marché vient du canal `tiers` (« repris du site marches-publics.info par un tiers »). Outil absent ou en erreur : « non vérifié ce mois-ci ».

2 ter. **Derniers résultats publiés au BOAMP.** Plus récents que les DECP (publiés le jour de l'attribution). `aicockpit_attributions_boamp_v1 { departements, motsCles, publieDepuis: date de la dernière vérification (sinon J moins 1 mois) }`, puis, pour le client et pour chaque SIREN suivi qu'il vous a donné avec son nom, `aicockpit_attributions_boamp_v1 { zone: "france", titulaire: <nom>, publieDepuis: … }`. Le BOAMP ne publie pas le SIREN des titulaires, et sa recherche par nom est approximative : un avis n'est rattaché à une entreprise (le client ou une entreprise suivie) que si le nom d'un de ses `titulaires` est **identique, lettre pour lettre, au nom de l'entreprise** ; seule la casse (majuscules et minuscules) est tolérée. Un accent, une forme juridique (SAS, SARL…), un mot en plus ou en moins : l'avis est écarté. Mieux vaut aucun avis qu'un avis faux. Dites-le au client en une phrase : « Le BOAMP ne publie pas le SIREN des titulaires : je ne garde que les avis dont un titulaire porte exactement le nom de l'entreprise. » Pour chacun : objet, acheteur, titulaires, date de parution et **lien vers l'avis** (`urlAvis`). Montant, durée et reconductions :
   - dans leur case (`montant`, `dureeMois`, `reconductionsMax`) : donnez la valeur ;
   - sinon, `lectureTexte` : clarté « claire », donnez la valeur suivie de « lu dans l'avis » et de la phrase exacte entre guillemets ; clarté « peu-precise », ne donnez aucun chiffre : « à vérifier », la phrase exacte entre guillemets et le lien ;
   - rien dans les deux : « non publié ».
   Un avis déjà compté au point 2 (même acheteur, même objet, même titulaire) ne compte qu'une fois.

3. **Marchés à préparer.** `aicockpit_marches_a_relancer_v1 { departements, motsCles, finEntre: { debut: J plus 6 mois, fin: J plus 9 mois } }`. Gardez ceux dont la `fenetrePreparation` contient J. Pour chacun : objet, acheteur, titulaire actuel, montant, fin estimée. Dites toujours que la fin est **estimée** (date de notification + durée) et que les reconductions ne sont pas toujours publiées. Dans le cockpit, ces marchés sont dans « Marchés attribués », vue « À renouveler ».

4. **Titulaires en procédure collective.** `aicockpit_titulaires_en_procedure_v1 { departements, motsCles, annoncesDepuis: J moins 1 mois }`. Pour chacun : objet du marché, acheteur, date de l'annonce BODACC et **lien vers l'annonce**. Ton sobre : rapportez le fait publié, sans jugement sur l'entreprise. Vous pouvez proposer de rédiger un message pour se faire connaître de l'acheteur, qui ne mentionne ni le titulaire ni la procédure.

5. **Demandes en cours.** Si le client vous donne les numéros de ses demandes : `aicockpit_statut_demandes_v1 { ids }`, et signalez celles dont le statut est « réponse disponible ». Sinon : « Les réponses d'AI Cockpit à vos demandes faites dans le cockpit s'annoncent dans la cloche et se lisent sur la ligne de la facture, page Optimisation des coûts. »

## 3. Le résumé

Au plus une quinzaine de lignes, dans ce format :

```
Vérification mensuelle AI Cockpit · <mois année>

Marchés gagnés : <n> · <objet> (<acheteur>, <montant>) …
Entreprises suivies : <n> nouveaux marchés · <entreprise> : <objet> (<acheteur>, <montant>) …
Résultats publiés au BOAMP : <n> · <objet> (<acheteur>, <titulaire>, <montant ou « à vérifier »>) : <lien> …
Marchés à préparer : <n> · <objet> (<acheteur>), fin estimée le <date> …
Titulaires en procédure collective : <n> · <objet> (<acheteur>) · annonce du <date> : <lien>
Demandes en cours : …

Sources : DECP (à jour le …), base des marchés attribués (à jour du …), BOAMP (à jour le …), BODACC (à jour le …).
Ouvrez votre cockpit, page « Marchés publics », pour agir.
```

- Un point sans résultat s'écrit « rien ce mois-ci ». Un mois calme est une bonne nouvelle : dites-le simplement.
- Chaque élément porte son lien quand la source en donne un (avis, annonce BODACC).
- Au plus trois éléments par point ; s'il y en a plus, donnez le nombre et renvoyez au cockpit.

## 4. Ce que vous ne faites jamais

- Inventer une donnée, un montant, une date, un nom ou une probabilité. Un champ `null` reste inconnu.
- Envoyer une demande de service (`aicockpit_demande_v1`) : la vérification ne fait que lire.
- Insister sur un service, ou annoncer un prix : les services sont des demandes de devis.
- Lire les e-mails, l'agenda ou les messageries du client, envoyer un e-mail ou un SMS, ou utiliser le navigateur de l'ordinateur du client.

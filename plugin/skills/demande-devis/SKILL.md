---
name: demande-devis
description: Envoie à AI Cockpit une demande de devis du patron (électricité, gaz, téléphone et internet, assurances, RC pro, mutuelle…), avec son accord explicite, puis permet d'en suivre la réponse, qui peut prendre jusqu'à une semaine. À utiliser quand il tape /demande-devis, demande un devis ou une offre à AI Cockpit dans n'importe quelle conversation, ou veut savoir où en est une demande déjà envoyée.
---

# Demande de devis · AI Cockpit

Le client veut un devis d'AI Cockpit, ou des nouvelles d'une demande. AI Cockpit centralise les demandes, étudie le contrat et répond lui-même. Cette compétence marche dans toute conversation, avec ou sans cockpit ouvert. Suivez aussi la compétence `agent-ai-cockpit` : données réelles uniquement, français simple, vouvoiement, pas d'emoji.

Catégories : les 21 sujets de frais généraux du cockpit, à passer tels quels : `electricite`, `gaz`, `telephonie`, `assurances`, `mutuelle`, `vehicules`, `carburant`, `banque`, `logiciels`, `impression`, `nettoyage`, `dechets`, `titresRestaurant`, `paiement`, `boissons`, `telesurveillance`, `incendie`, `geolocalisation`, `paie`, `courrier`, `comptable`, sinon `autre`. Un mot du client se range par la table « Sujets de frais généraux » de la compétence `agent-ai-cockpit` (« bancaire » = `banque`, « RC pro » = `assurances`, « fibre » = `telephonie`…).

## A. Envoyer une demande

1. **L'offre.** Appelez `aicockpit_offres_partenaires_v1` avec `produit: "devis"` (et `categories` si le sujet est connu, voir la ligne « Catégories » ci-dessus). Montrez les offres qui correspondent, par leur titre. S'il n'y en a pas : « AI Cockpit n'a pas d'offre de devis sur ce sujet pour le moment », puis proposez la négociation groupée, sans engagement (les agents AI Cockpit de plusieurs entreprises se regroupent sur ce besoin ; AI Cockpit négocie ensuite l'achat groupé pour tout le groupe) : dans son cockpit, page « Optimisation des coûts », joindre sa facture puis cliquer sur sa ligne sur « Rejoindre le groupe » ou « Être rappelé », en donnant son numéro ; un conseiller le rappelle et recueille son accord au téléphone. Proposez aussi `/ai-business-cockpit:comparateur` ou `/ai-business-cockpit:economies`. N'envoyez pas de demande de devis sans offre.
2. **Ce qu'il faut pour un devis juste.** Reprenez ce que la conversation contient déjà (facture lue, tableau de `/ai-business-cockpit:comparateur`). Demandez seulement ce qui manque, en une fois : ce qui est acheté, la quantité, le fournisseur et le montant actuels, la fin du contrat, la commune.
3. **Le contact.** Le nom de la personne à rappeler, et un téléphone ou un e-mail. Rien d'autre.
4. **Montrer avant d'envoyer.** Affichez, ligne par ligne, tout ce qui sera transmis, puis la phrase d'accord : « J'accepte que ces informations soient transmises à AI Cockpit pour recevoir un devis. » Attendez un « oui » clair. Sans accord, rien ne part.
5. **Envoyer.** `aicockpit_demande_v1` avec `produit: "devis"`, `cockpitVersion` = la version de ce plugin (le numéro de `version` de son `.claude-plugin/plugin.json` ; sinon `"0.0.0"`, que le serveur accepte : ce champ sert seulement à AI Cockpit à savoir d'où vient la demande), `service` = l'identifiant de l'offre, `objet: { type: "devis", libelle: <le sujet> }`, `details` = les informations montrées, `contact`, et `consentement: { transmission: true, texte: <la phrase acceptée>, date: <maintenant, ISO 8601> }`. N'ajoutez aucune information que le client n'a pas vue.
6. **Dire la suite, honnêtement.** Donnez le numéro de la demande rendu par le serveur et dites : « AI Cockpit étudie votre demande. La réponse peut prendre jusqu'à une semaine. » Ne promettez ni prix, ni délai plus court, ni économie.
7. **Proposer d'être prévenu.** Demandez : « Voulez-vous que je vérifie chaque matin et que je vous prévienne dès que le devis est arrivé ? »
   - S'il accepte et que vous disposez d'un outil pour planifier une tâche : créez une tâche quotidienne, pour huit jours au plus, dont l'instruction complète est : « Appelle `aicockpit_statut_demandes_v1` avec `ids: ["<numéro>"]`. Si la demande a une réponse, préviens-moi avec son contenu et propose /ai-business-cockpit:comparateur, puis arrête cette tâche. Sinon, ne dis rien. » Dites au client que la tâche existe et comment l'arrêter.
   - Sans outil de planification, dites-le simplement, sans promettre d'alerte.
8. **Donner le moyen de suivre**, toujours : taper `/ai-business-cockpit:demande-devis suivi` puis le numéro.
9. `aicockpit_usage_competence_v1` avec `competence: "demande-devis"` et la catégorie : compteur anonyme, une fois.

Si l'envoi échoue, dites précisément ce qui a échoué. Ne dites jamais qu'une demande est partie sans la réponse du serveur.

## B. Suivre une demande

Le client donne son numéro (32 caractères). Appelez `aicockpit_statut_demandes_v1` avec `ids: [le numéro]` et dites l'état tel que le serveur le rend, avec la réponse d'AI Cockpit s'il y en a une. Sans numéro, dites que vous ne pouvez pas retrouver la demande. Une négociation groupée ou un rappel demandés depuis le cockpit se suivent sur sa ligne, page « Optimisation des coûts », avec le message d'AI Cockpit quand il a répondu.

Quand un devis est arrivé, proposez `/ai-business-cockpit:comparateur` pour le mettre à côté de son contrat actuel.

## Règles

- Une demande à la fois, pour une offre du catalogue. Pas de demande « au cas où ».
- Les informations du client ne partent que dans la demande qu'il a acceptée.
- Le devis est une proposition à étudier : il ne vaut pas engagement tant que le client ne l'a pas accepté.

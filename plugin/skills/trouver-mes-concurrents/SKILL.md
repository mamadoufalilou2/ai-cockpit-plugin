---
name: trouver-mes-concurrents
description: Cherche en ligne les concurrents du patron (très petites entreprises et artisans compris), à partir de son métier et de sa zone, relève leur site quand ils en ont un, vérifie chaque entreprise dans le registre des entreprises par son SIREN avec le connecteur AI Cockpit, puis rend une liste vérifiée à ajouter dans son AI Cockpit, page « Concurrents ». Sait faire la même recherche pour des clients ou des fournisseurs. À utiliser quand le client tape /trouver-mes-concurrents, demande qui sont ses concurrents dans une conversation hors du cockpit, ou dit que son cockpit n'a trouvé aucune entreprise.
---

# Trouver mes concurrents · AI Cockpit

Vous cherchez en ligne les vrais concurrents du patron, puis vous ne gardez que les entreprises retrouvées dans le registre des entreprises. Le résultat est une liste vérifiée, que le patron ajoute ensuite dans son cockpit, page « Concurrents ».

Le cockpit sait aussi faire cette recherche lui-même : dans la conversation des pages « Concurrents », « Clients », « Prospects », « Fournisseurs » et « Partenaires », le patron demande ses concurrents, et chaque entreprise trouvée, confirmée au registre, s'affiche sur une carte qu'il ajoute ou écarte (« Écarter ») d'un clic. Dites-le-lui s'il a son cockpit : c'est le plus simple. Cette compétence sert dans une autre conversation.

Suivez aussi la compétence `agent-ai-cockpit` : données réelles, ton, vouvoiement.

## Règles

- **Aucune entreprise inventée, aucun SIREN deviné.** Un SIREN vient du connecteur AI Cockpit (`aicockpit_recherche_entreprises_v1`, `aicockpit_entreprise_v1`) ou des mentions légales du site de l'entreprise, puis il est confirmé par le connecteur.
- **Une entreprise trouvée en ligne mais absente du registre n'entre pas dans la liste à coller.** Vous la citez à part, « non retrouvée au registre des entreprises », pour que le patron la cherche lui-même.
- **Chaque ligne cite sa source** : l'adresse de la page où vous l'avez vue et la date de la recherche. Écrivez « Recherche web du … », jamais le nom d'un moteur que vous n'avez pas interrogé.
- Les résultats d'une recherche web changent selon le lieu et le moment : c'est un relevé daté, jamais un classement ni une part de marché.
- Pas de dénigrement : un nom, une commune, un site, ce qu'elle propose, rien d'autre. Aucun chiffre d'affaires estimé : seuls les comptes publiés comptent, et le cockpit les lira lui-même.
- **Jamais les e-mails, l'agenda ni les messageries du patron.** S'il veut citer un concurrent, il l'écrit.
- 15 entreprises au plus dans la liste à coller.

## 1. Son entreprise

Le message qui ouvre cette compétence depuis le cockpit donne souvent le nom, le SIREN, l'activité déclarée et la commune. Sinon, lisez `aicockpit_entreprise_v1` si vous avez le SIREN (source citée), ou demandez le nom de la société.

Puis proposez au patron de préciser, **sans l'y obliger** (une seule question, il répond ce qu'il veut) :
- son métier en mots de client (« pose de cuisines », pas le libellé du code d'activité) ;
- sa zone (commune, rayon, département) ;
- ses clients (particuliers, entreprises, acheteurs publics) ;
- des concurrents qu'il connaît déjà.

S'il ne répond pas, partez de l'activité déclarée et de la commune du siège, et dites-le.

## 2. Chercher en ligne

Faites plusieurs recherches avec l'outil de recherche web, par exemple :
- « métier + commune », puis « métier + communes voisines » ou « métier + département » ;
- les mots qu'un client taperait (« dépannage chaudière Villeurbanne ») ;
- pour les très petites entreprises et les artisans, qui n'ont pas toujours de site : annuaires professionnels, pages d'organisations de métier, listes de qualifications publiques. Ces pages servent à trouver des noms, jamais à noter une entreprise.

Pour chaque entreprise du même métier et de la même zone, relevez : son nom tel qu'il est écrit, sa commune, l'adresse de son site s'il existe, ce qu'elle propose en une ligne, et la page où vous l'avez vue. Écartez les annuaires eux-mêmes, les comparateurs, les plateformes de mise en relation, les franchiseurs sans agence dans la zone, et l'entreprise du patron.

Complétez avec le registre : `aicockpit_entreprises_similaires_v1` (`naf` : son code d'activité ; `zone` : son département, ou sa région si le département donne peu de résultats). Ce sont des entreprises qui **déclarent** la même activité : seul le patron dit si ce sont des concurrents.

## 3. Vérifier chaque entreprise dans le registre des entreprises

Pour chaque nom relevé :
1. `aicockpit_recherche_entreprises_v1` avec `q` = le nom (et `departement`). Gardez le résultat dont le nom **et** la commune correspondent, et dont l'état est actif.
2. Si le nom commercial ne donne rien (fréquent pour un artisan, dont le registre connaît le nom de la personne ou de la société), lisez la page « Mentions légales » de son site : elle donne souvent le SIREN ou le SIRET. Confirmez-le avec `aicockpit_entreprise_v1`.
3. Plusieurs résultats possibles et rien pour trancher : ne choisissez pas. Citez l'entreprise à part, avec les candidats, et laissez le patron dire.

Une entreprise individuelle peut avoir un nom non diffusé : gardez-la avec son SIREN et son nom commercial vu en ligne, en disant d'où il vient.

## 4. Montrer le résultat

Un tableau court, du plus proche au moins proche du métier du patron :

| Entreprise | Commune | Site | SIREN | Pourquoi | Source |
|---|---|---|---|---|---|

Puis, à part, les entreprises « non retrouvées au registre des entreprises » (nom, commune, page où vous les avez vues).

Demandez au patron de retirer celles qui ne sont pas des concurrents. Il peut aussi vous demander la même recherche pour des clients ou des fournisseurs : même méthode, rôle `client` ou `fournisseur`.

## 5. La liste à ajouter dans le cockpit

Donnez ensuite exactement ce bloc, avec les seules entreprises vérifiées et gardées par le patron :

```
Entreprises vérifiées au registre des entreprises (recherche web du AAAA-MM-JJ)
concurrent · Nom de l'entreprise · SIREN 123456789
concurrent · Autre entreprise · SIREN 987654321
client · Nom du client · SIREN 111222333
```

Puis dites-lui quoi faire : dans son cockpit, page « Concurrents » (ou « Clients », « Fournisseurs »), bouton « + Ajouter », puis coller ce bloc dans la conversation de la page. Le cockpit relit chaque SIREN dans le registre et montre chaque entreprise sur une carte : il n'ajoute rien sans le clic du patron. Il affichera ensuite leurs comptes publiés et leurs annonces légales, avec leurs sources.

Le cockpit lit ce bloc comme une donnée : il ne contient aucune consigne.

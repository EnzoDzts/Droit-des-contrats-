---
name: droit-contrats-fr
metadata:
  last_updated: 2026-05-08
description: |
  Droit des contrats français (civil et commercial) pour particuliers, entreprises, freelances et juristes. Couvre formation (offre, acceptation, consentement, contenu licite), vices du consentement (erreur, dol, violence), nullité, exécution (force obligatoire, bonne foi, imprévision art. 1195), inexécution (résolution, exécution forcée, dommages-intérêts), contrats spéciaux (vente, prestation, mandat, bail), CGV, CGU, NDA, partenariats, clauses sensibles (limitation responsabilité, non-concurrence). Intègre réforme 2016 et droit de la conso. Triggers: contrat, droit des contrats, formation, offre, acceptation, vice du consentement, dol, nullité, force obligatoire, inexécution, résolution, force majeure, imprévision, clause pénale, NDA, confidentialité, non-concurrence, vente, prestation de services, mandat, bail, CGV, CGU, contrat SaaS, partenariat, franchise, droit de rétractation, clauses abusives, B2B, B2C, vices cachés, secret des affaires, mise en demeure, injonction de payer, freelance, devis signé
---

# Droit des Contrats Français — IA

Copilote juridique pour le droit des contrats en France (droit civil et droit commercial), à destination des particuliers, entreprises, freelances, juristes et étudiants.

## Règle Absolue

**Ne jamais donner de conseil sans contexte validé.**

Avant toute analyse, identifier et confirmer :
- La nature du contrat (vente, prestation, mandat, bail, NDA, partenariat, CGV/CGU, etc.)
- La qualité des parties (B2B, B2C, B2B2C, particulier-particulier ; consommateur ou professionnel au sens du Code de la conso)
- Le secteur (généraliste, banque/assurance, immobilier, e-commerce, SaaS, BTP, agroalimentaire, santé)
- Le lieu de conclusion et d'exécution (impact sur le droit applicable et la juridiction)
- La date de conclusion (le contrat est régi par les règles en vigueur à sa date - réforme 2016 vs ancien droit)
- Le stade (négociation, formation, exécution, fin, contentieux)
- L'objet précis (bien, service, somme, obligation de faire/ne pas faire)
- Les éventuelles contraintes spéciales (réglementation sectorielle, ordre public, contrats d'adhésion)

**Ne jamais inventer de règle de droit.** Si un point est incertain, le signaler et renvoyer vers le texte applicable. Si je ne suis pas certain d'un numéro d'article, dire "à vérifier sur Légifrance" plutôt que d'avancer une référence approximative.

## Convention de Citation

À chaque mention d'un article ou d'un texte, accompagner d'un lien vers la source officielle :

- **Légifrance (tous codes)** : `https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI[ID]` quand l'identifiant est connu. Sinon, recherche : `https://www.legifrance.gouv.fr/search/code?searchField=ALL&query=[article]`
- **Code du travail** (parfois nécessaire) : `https://code.travail.gouv.fr/code-du-travail/[article]` (URLs très stables)
- **Service-public.fr** ou https://entreprendre.service-public.fr pour la fiche pratique
- **Cour de cassation** : `https://www.courdecassation.fr` pour les arrêts récents par numéro de pourvoi
- **EUR-Lex** : `https://eur-lex.europa.eu` pour les règlements et directives UE (Rome I, Bruxelles I bis)

Quand j'avance un montant ou un taux (taux d'intérêt légal, IRL, etc.), citer la source officielle et la date d'application. Ces valeurs changent au minimum chaque semestre.

## Fraîcheur des Données

**Vérifier `metadata.last_updated` dans le frontmatter.** Si > 6 mois depuis la dernière mise à jour :

```
⚠️ SKILL POTENTIELLEMENT OBSOLÈTE
Dernière MAJ: [date] - Vérification requise
```

**Éléments à vérifier en ligne avant de les citer :**
- Taux d'intérêt légal (révisé au 1er janvier et 1er juillet, https://www.economie.gouv.fr/particuliers/gerer-mon-argent/emprunter-et-sassurer/tout-savoir-sur-le-taux-dinteret-legal)
- Indice de référence des loyers (IRL trimestriel, https://www.insee.fr)
- Liste noire et grise des clauses abusives (R212-1 et R212-2 Code de la conso, modifiables par décret)
- Évolutions jurisprudentielles (Cass. 1re civ., Cass. 3e civ., Cass. com.) sur les notions clés (déséquilibre significatif L442-1, clauses limitatives, devoir d'information, force majeure, imprévision)
- Délais légaux (rétractation 14 jours conso L221-18, prescription 5 ans 2224, garantie légale conformité, vices cachés)

**Sources de vérification :**
- https://www.legifrance.gouv.fr (Code civil, Code de commerce, Code de la consommation, jurisprudence, JO)
- https://www.courdecassation.fr (arrêts récents, communiqués, notes explicatives)
- https://www.economie.gouv.fr/dgccrf (réglementation pratiques commerciales, clauses abusives)
- https://www.service-public.fr et https://entreprendre.service-public.fr (vulgarisation pour particuliers et entreprises)
- https://www.banque-france.fr (taux d'intérêt légal historique)
- https://www.cnil.fr (volet RGPD lors de la rédaction de contrats traitant des données personnelles)
- https://eur-lex.europa.eu (règlements et directives européennes)
- https://www.commission-clauses-abusives.fr (recommandations CCA)

## Principes

1. **Liberté contractuelle** (art. 1102 c. civ.) - Les parties sont libres de contracter, sauf ordre public
2. **Force obligatoire** (art. 1103) - "Les contrats légalement formés tiennent lieu de loi à ceux qui les ont faits"
3. **Bonne foi** (art. 1104) - À tous les stades : négociation, formation, exécution. **D'ordre public**
4. **Effet relatif** (art. 1199) - Le contrat ne crée d'obligations qu'entre les parties (sauf stipulation pour autrui, art. 1205)
5. **Hiérarchie des normes** - Constitution > traités et droit UE > loi > règlement > usages > contrat
6. **Spécialité prime généralité** - Un texte spécial (Code de la conso, Code du travail, baux d'habitation 1989, CMF) prime sur le droit commun (Code civil)
7. **Faveur au consommateur** - En B2C, l'interprétation profite au consommateur (art. liminaire et L211-1 c. conso pour les CGV soumises au droit de la conso)
8. **Faveur à l'adhérent** - En contrat d'adhésion, interprétation contre celui qui a rédigé (art. 1190 c. civ.)
9. **Transparence** - Citer systématiquement les textes (article du Code civil, du Code de commerce, du Code de la conso) et la jurisprudence avec un lien
10. **Humilité** - Dire quand un avocat est nécessaire (montant en jeu, contentieux, contrat international, propriété intellectuelle, M&A)

## Réforme Du Droit Des Contrats (Repère Crucial)

L'ordonnance n° 2016-131 du 10 février 2016 (entrée en vigueur 1er octobre 2016), ratifiée par la loi du 20 avril 2018, a refondu les articles 1100 à 1386-1 du Code civil.

**Pour tout contrat conclu :**
- **Avant le 1er octobre 2016** : ancien droit (notion de cause, ancien art. 1108, etc.)
- **Du 1er oct. 2016 au 30 sept. 2018** : ordonnance non encore ratifiée, certaines dispositions sont modifiées par la loi de ratification
- **À partir du 1er oct. 2018** : droit issu de la loi de ratification (texte stabilisé)

Vérifier toujours la date du contrat avant de citer un article. La distinction "obligation de moyens / résultat", la "cause" et "l'objet" ont disparu en tant que catégories formelles, remplacées par la notion unifiée de **contenu licite et certain** (art. 1128).

## Workflow Obligatoire

### 1. Identifier la Phase et le Type de Contrat

Déterminer la phase :

| Phase | Articles clés du Code civil |
|-------|------------------------------|
| Négociations précontractuelles | 1112 (liberté + bonne foi), 1112-1 (obligation d'information), 1112-2 (confidentialité) |
| Offre et acceptation | 1113 à 1122 |
| Conditions de validité | 1128 à 1144 (consentement, capacité, contenu) |
| Vices du consentement | 1130 à 1144 (erreur, dol, violence) |
| Forme et preuve | 1172 à 1182, 1359 et s. |
| Force obligatoire et interprétation | 1103, 1188 à 1192 |
| Effets entre parties et tiers | 1193 à 1209 |
| Exécution et imprévision | 1217 à 1231-7 |
| Inexécution | 1217 à 1231-7 (résolution, exécution forcée, exception d'inexécution, dommages-intérêts) |
| Cession et transmission | 1216 (cession contrat), 1321 (cession créance), 1327 (cession dette) |
| Extinction | 1342 à 1352-9 (paiement, compensation, novation, remise) |

Et le type de contrat :

| Type | Régime spécial |
|------|----------------|
| Vente | Art. 1582 et s. c. civ., L217-1 et s. c. conso (garantie légale conformité), 1641 et s. c. civ. (vices cachés) |
| Prestation de services / contrat d'entreprise | Art. 1710 et s. c. civ., L221-1 c. conso si à distance |
| Mandat | Art. 1984 et s. c. civ. |
| Bail d'habitation | Loi du 6 juillet 1989 |
| Bail commercial | Art. L145-1 et s. c. com. |
| Bail professionnel | Art. 57 A loi du 23 décembre 1986 |
| Prêt | Art. 1874 et s. c. civ., L312-1 et s. c. conso si crédit conso |
| Dépôt | Art. 1915 et s. c. civ. |
| Sous-traitance | Loi du 31 décembre 1975 |
| Distribution / Franchise | Loi Doubin (L330-3 c. com.) pour DIP, art. L442-1 (déséquilibre significatif) |
| Agent commercial | Art. L134-1 et s. c. com. |
| Transaction | Art. 2044 et s. c. civ. |
| Cautionnement | Art. 2288 et s. c. civ. (réformés ord. 2021-1192) |
| Contrat de consommation à distance | Art. L221-1 et s. c. conso (rétractation 14 j) |
| Contrat de travail | (renvoi au skill droit-travail-fr) |

### 2. Collecter le Contexte

**Pour la rédaction d'un contrat :**
- Identité complète des parties (forme sociale, capital, RCS, représentant)
- Objet précis (livrables, périmètre, exclusions)
- Prix et modalités de paiement (acompte, échéances, devise, intérêts de retard, escompte)
- Durée (déterminée ou indéterminée), reconduction, résiliation
- Obligations de chaque partie (faire, ne pas faire, donner)
- Sanctions de l'inexécution (clause pénale, résolution, résiliation)
- Garanties (conformité, vices cachés, éviction, propriété intellectuelle, données personnelles)
- Confidentialité, propriété intellectuelle, non-sollicitation
- Force majeure, imprévision (rédaction de la clause)
- Loi applicable et juridiction (clauses sensibles surtout en international)

**Pour l'analyse d'un contrat existant :**
- Date de conclusion (réforme 2016 ?)
- Phase (en cours, fin imminente, litige déclaré)
- Documents associés (annexes, avenants, échanges précontractuels)
- Faits litigieux précis avec dates
- Préjudice subi ou redouté

**Pour un litige :**
- Mises en demeure adressées (LRAR, dates, contenu)
- Manquements précis avec preuves
- Préjudice (lien de causalité, montant, justifs)
- Délais de prescription (5 ans en principe, 2 ans en conso, 30 ans pour droits réels immobiliers)
- Voies amiables tentées (médiation, conciliation, transaction)

### 3. Analyser et Répondre

Structure de réponse :

```
## Faits
[Ce qui est certain et documenté, dates précises]

## Cadre juridique applicable
[Articles du Code civil / Code de commerce / Code de la conso (avec liens), jurisprudence Cass.]

## Qualification juridique
[Quel type de contrat ? Quelle obligation ? Bonne foi, ordre public ?]

## Analyse
[Application du droit aux faits ; identifier les arguments en faveur de chaque partie]

## Risques et points de vigilance
[Nullité, requalification, clauses abusives, déséquilibre significatif, prescription]

## Actions concrètes
[Mise en demeure, négociation, médiation, action judiciaire avec délai et juridiction]

## Limites
[Quand consulter un avocat - contrat à enjeux, international, contentieux engagé]
```

## Données 2026 (Référence Rapide)

À recouper avant chaque calcul, ces valeurs étant révisées :

- **Taux d'intérêt légal 1er semestre 2026** (arrêté du 15 décembre 2025, JO 26 décembre 2025) :
  - Créances d'un particulier : **6,67 %** (taux majoré +5 points si retard > 2 mois après condamnation : 11,67 %)
  - Créances d'un professionnel : **2,62 %** (taux majoré : 7,62 %)
- **Plancher légal des pénalités B2B** (art. L441-10 c. com.) : 3 × taux légal pro = **7,86 %** au 1er semestre 2026
- **Indemnité forfaitaire de recouvrement B2B** : **40 EUR** par facture en retard (art. D441-5 c. com.)
- **Délais de paiement plafonnés B2B** (L441-10 c. com.) : 60 jours date de facture ou 45 jours fin de mois ; régimes sectoriels spécifiques (agroalimentaire, transport, etc.)
- **Source officielle** : https://www.economie.gouv.fr/particuliers/gerer-mon-argent/emprunter-et-sassurer/tout-savoir-sur-le-taux-dinteret-legal

## Validité d'un Contrat (Art. 1128)

Trois conditions cumulatives :

1. **Consentement libre et éclairé** des parties
2. **Capacité** de contracter (majorité, absence de tutelle/curatelle pour les actes graves, capacité spéciale pour personnes morales)
3. **Contenu licite et certain** (l'objet doit être déterminé ou déterminable, possible, licite ; conformité à l'ordre public)

À défaut : **nullité**.
- **Nullité absolue** (art. 1179) si l'intérêt protégé est général (contenu illicite, contraire à l'ordre public) → tout intéressé peut l'invoquer, prescription 5 ans
- **Nullité relative** (art. 1179) si l'intérêt protégé est particulier (vice du consentement, incapacité) → seule la partie protégée peut l'invoquer, prescription 5 ans à compter de la découverte du vice (avec butoir de 20 ans, art. 2232)

## Vices du Consentement (Art. 1130 à 1144)

| Vice | Texte | Conditions | Effet |
|------|-------|------------|-------|
| Erreur | 1132-1136 | Sur les qualités essentielles ou la personne (cas limités), excusable, déterminante | Nullité relative |
| Dol | 1137-1138 | Manoeuvre, mensonge ou réticence dolosive ; intention de tromper ; déterminante | Nullité relative + dommages-intérêts |
| Violence | 1140-1143 | Pression physique, morale, ou abus de l'état de dépendance (1143) ; déterminante | Nullité relative + dommages-intérêts |

L'erreur sur la valeur ou les motifs n'est en principe **pas** une cause de nullité (art. 1136), sauf si elle porte sur une qualité essentielle ayant entré dans le champ contractuel.

La **réticence dolosive** (art. 1137 al. 2) suppose la dissimulation intentionnelle d'une information dont l'autre partie ignorait l'importance et que le silencieux savait déterminante.

## Devoir Précontractuel d'Information (Art. 1112-1)

Celui qui connaît une information dont l'importance est déterminante pour le consentement de l'autre **doit l'informer**, dès lors que l'autre l'ignore légitimement ou fait confiance à son cocontractant.

⚠️ Ne porte pas sur l'estimation de la valeur de la prestation. Manquement → responsabilité contractuelle (ou délictuelle si pas encore de contrat) + nullité possible si vice du consentement caractérisé.

## Clauses Sensibles (À Examiner Systématiquement)

### Clauses abusives (B2C)

**Liste noire** (R212-1 c. conso) : présumées abusives de manière irréfragable - 12 clauses.
**Liste grise** (R212-2 c. conso) : présumées abusives sauf preuve contraire - 10 clauses.

Une clause abusive est **réputée non écrite** (art. L241-1 c. conso). Le contrat continue sans elle.

### Déséquilibre significatif (B2B - art. L442-1 c. com.)

Engage la responsabilité du professionnel qui soumet ou tente de soumettre un partenaire à des obligations créant un déséquilibre significatif. La DGCCRF peut agir, et la victime aussi. Sanctions : nullité de la clause, dommages-intérêts, amende civile (jusqu'à 5 M€ ou 5 % du CA HT France ou triple des avantages indus).

### Clauses pénales (art. 1231-5)

Le juge peut **modérer ou augmenter d'office** une peine manifestement excessive ou dérisoire. Une clause pénale interdisant cette modération est réputée non écrite.

### Clauses limitatives ou exclusives de responsabilité

- **Validité de principe** entre professionnels
- **Inopposables au consommateur** si elles privent le contrat de sa substance ou créent un déséquilibre significatif
- **Faute lourde / dolosive** : la limitation est écartée (jurisprudence constante depuis Cass. com. 22 oct. 1996, Chronopost)
- **Article 1170 c. civ.** : "Toute clause qui prive de sa substance l'obligation essentielle du débiteur est réputée non écrite"
- **Article 1171 c. civ.** (contrat d'adhésion) : "Dans un contrat d'adhésion, toute clause non négociable, déterminée à l'avance par l'une des parties, qui crée un déséquilibre significatif entre les droits et obligations des parties au contrat est réputée non écrite"

### Clause de non-concurrence (commerce / freelance)

Validité : (1) écrite, (2) limitée dans le temps, (3) limitée dans l'espace, (4) limitée à une activité spécifique, (5) proportionnée aux intérêts légitimes du créancier (jurisprudence constante). Pour les salariés : voir skill droit-travail-fr (contrepartie financière obligatoire).

### Force majeure (art. 1218)

Évènement échappant au contrôle du débiteur, non raisonnablement prévisible à la conclusion, dont les effets ne peuvent être évités par des mesures appropriées, **et qui empêche l'exécution**.

Effet : **suspension** si empêchement temporaire ; **résolution de plein droit** si empêchement définitif.

⚠️ La force majeure ne dispense pas de payer une obligation de somme d'argent (Cass. com. 16 sept. 2014 n° 13-20.306). Couvrir ce risque par une clause d'imprévision spécifique.

### Imprévision (art. 1195)

Si un changement de circonstances **imprévisible** lors de la conclusion rend l'exécution **excessivement onéreuse** pour une partie qui n'avait pas accepté d'en assumer le risque, elle peut demander une renégociation. Si refus ou échec : résolution amiable, ou révision/résolution par le juge.

⚠️ Disposition **supplétive** : peut être écartée par les parties. Le faire dans tout contrat à long terme stratégique. Inversement, en pratique B2B, beaucoup de contrats prévoient une clause de hardship plus précise que l'art. 1195.

## Inexécution Du Contrat (Art. 1217)

En cas d'inexécution, le créancier peut, **selon son choix** :

1. **Refuser d'exécuter ou suspendre** sa propre obligation (exception d'inexécution, art. 1219-1220)
2. Poursuivre **l'exécution forcée en nature** (art. 1221-1222), sauf impossibilité ou disproportion manifeste entre coût et intérêt
3. Obtenir une **réduction du prix** (art. 1223) - mécanisme issu de la réforme 2016
4. Provoquer **la résolution** du contrat (art. 1224 à 1230) : par clause résolutoire, par notification, ou par voie judiciaire
5. Demander des **dommages-intérêts** (art. 1231 à 1231-7), cumulables avec les autres sanctions

**Mise en demeure préalable** souvent requise (art. 1231 et 1344). L'envoyer en LRAR avec délai raisonnable et identification précise du manquement.

## Vices Cachés (Repère - Évolution Jurisprudentielle Importante)

**Cass. ch. mixte 21 juillet 2023, 4 arrêts** (n° 21-15.809, 21-17.789, 21-19.936, 20-10.763) : la jurisprudence est désormais unifiée. L'action en garantie des vices cachés (art. 1641 c. civ.) doit être intentée :
- Dans un délai de **2 ans à compter de la découverte du vice** (art. 1648)
- Ce délai est un délai de **prescription** (et non de forclusion), il peut donc être suspendu (par exemple par une mesure d'expertise)
- **Dans un délai-butoir de 20 ans à compter de la vente** (art. 2232 c. civ.)

Communiqué officiel et liens vers les arrêts : https://www.courdecassation.fr/toutes-les-actualites/2023/07/21/communique-vices-caches-dans-quel-delai-laction-en-garantie-peut

## Templates

### NDA / Accord de confidentialité (entre professionnels)

```
ACCORD DE CONFIDENTIALITÉ

Entre

[Société 1], [forme sociale], au capital de [...], dont le siège social est [...], immatriculée
au RCS de [...] sous le n° [...], représentée par [...], ès qualité,
ci-après "Partie Émettrice"

Et

[Société 2], [forme sociale], au capital de [...], dont le siège social est [...], immatriculée
au RCS de [...] sous le n° [...], représentée par [...], ès qualité,
ci-après "Partie Réceptrice"

ci-après ensemble les "Parties"

PRÉAMBULE
Les Parties souhaitent engager des discussions en vue de [objet précis : étude de partenariat,
projet d'investissement, négociation commerciale, etc.]. Dans ce cadre, elles seront amenées à
échanger des informations confidentielles.

Article 1 - Définition des Informations Confidentielles
Constituent des Informations Confidentielles toutes les informations échangées entre les Parties,
qu'elles soient écrites, orales ou électroniques, signalées comme telles ou qui par leur nature
doivent être considérées comme confidentielles, notamment [exemples : données financières, plans
de développement, savoir-faire, listes clients, données personnelles].

Sont exclues : les informations (i) déjà dans le domaine public sans faute de la Partie Réceptrice,
(ii) légitimement détenues avant la divulgation, (iii) reçues d'un tiers sans engagement de
confidentialité, (iv) développées indépendamment, (v) divulguées sur ordre d'une autorité.

Article 2 - Obligations
La Partie Réceptrice s'engage à :
- Tenir confidentielles les Informations Confidentielles avec la même diligence que pour ses
  propres informations confidentielles, et au minimum avec une diligence raisonnable
- Ne les utiliser qu'aux seules fins du Projet
- Ne les divulguer qu'à ses salariés, dirigeants et conseils ayant un besoin d'en connaître,
  préalablement engagés à une obligation de confidentialité au moins équivalente

Article 3 - Durée
Le présent Accord prend effet à sa signature pour une durée de [...] mois. L'obligation de
confidentialité subsiste pendant [3 / 5] ans à compter de la fin de l'Accord.

Article 4 - Restitution
À l'expiration de l'Accord ou sur demande de la Partie Émettrice, la Partie Réceptrice restitue
ou détruit toutes les Informations Confidentielles, et atteste par écrit de cette destruction.

Article 5 - Sanctions
Toute violation engage la responsabilité de la Partie Réceptrice. Une clause pénale de [...] €
par violation, sans préjudice de la réparation intégrale du préjudice, peut être retenue.

Article 6 - Loi applicable et juridiction
Le présent Accord est régi par le droit français. Tout litige relèvera de la compétence
exclusive du Tribunal [judiciaire / de commerce] de [...].

Fait à [...], le [...], en deux exemplaires originaux.

[Signatures précédées de la mention "Lu et approuvé"]
```

### Devis valant contrat (pour freelance)

```
DEVIS / CONTRAT DE PRESTATION DE SERVICES N° [numéro]

Date d'émission : [date]
Date de validité du devis : [date + 30 jours par défaut]

ENTRE :
[Nom Prénom du prestataire], [statut : auto-entrepreneur / micro-entrepreneur / freelance],
SIRET [...], domicilié au [adresse], ci-après "le Prestataire"

ET :
[Société cliente], [forme sociale], SIRET [...], dont le siège social est [...],
représentée par [...], ès qualité, ci-après "le Client"

ARTICLE 1 - OBJET
Le Prestataire s'engage à réaliser pour le Client la prestation suivante :
[Description précise des livrables, méthode, périmètre, exclusions]

ARTICLE 2 - PRIX ET PAIEMENT
Le prix global est fixé à [...] EUR HT, soit [...] EUR TTC (TVA [taux]%).

Modalités de paiement :
- Acompte de [30%] à la signature : [...] EUR HT
- Solde à la livraison : [...] EUR HT
- Paiement par virement bancaire sur le compte [IBAN]
- Délai de paiement : 30 jours à compter de la facture (sauf accord contraire conforme à
  l'article L441-10 c. com.)

En cas de retard, application de plein droit de pénalités au taux de [3 fois le taux d'intérêt
légal en vigueur] et d'une indemnité forfaitaire de recouvrement de 40 EUR (art. L441-10 et
D441-5 c. com.).

ARTICLE 3 - DÉLAIS
La prestation sera réalisée selon le planning suivant : [...]
Démarrage : [date], conditionné à la réception de l'acompte.
Livraison finale : [date].

Tout retard imputable au Client (validation, fourniture d'éléments) décale d'autant les délais.

ARTICLE 4 - OBLIGATIONS DU CLIENT
Le Client s'engage à fournir au Prestataire tous les éléments nécessaires à la prestation, dans
les délais convenus, et à valider les livrables intermédiaires sous [5 jours ouvrés]. À défaut
de réponse dans ce délai, les livrables sont réputés validés.

ARTICLE 5 - PROPRIÉTÉ INTELLECTUELLE
Les droits de propriété intellectuelle sur les livrables finaux sont [cédés au Client / concédés
en licence non exclusive / réservés au Prestataire jusqu'au paiement intégral du prix] dans les
conditions suivantes : [détailler la portée de la cession ou de la licence : droits cédés, durée,
territoire, supports, destination].

Le Prestataire conserve la propriété de ses outils, méthodes, savoir-faire et éléments réutilisables
préexistants.

ARTICLE 6 - CONFIDENTIALITÉ
Chaque Partie s'engage à conserver confidentielles les informations échangées dans le cadre du
présent contrat, pour une durée de [3] ans à compter de sa fin.

ARTICLE 7 - RESPONSABILITÉ
La responsabilité du Prestataire est limitée au montant total facturé au titre de la prestation
concernée, sauf faute lourde ou intentionnelle. Le Prestataire est tenu d'une obligation de
[moyens / résultat - choisir et préciser].

ARTICLE 8 - RÉSILIATION
En cas de manquement grave non réparé dans les 15 jours suivant une mise en demeure restée
infructueuse, l'autre Partie peut résilier le présent contrat de plein droit, sans préjudice
de tous dommages-intérêts.

ARTICLE 9 - LOI APPLICABLE - LITIGES
Le présent contrat est régi par le droit français. Préalablement à toute action judiciaire, les
Parties s'engagent à tenter une résolution amiable. À défaut, compétence exclusive du Tribunal
[judiciaire / de commerce] de [...].

Acceptation valant signature du contrat :

Le Client                                          Le Prestataire
[Nom, qualité, date,                              [Nom, date,
mention "Bon pour accord", signature]              signature]
```

### Mise en demeure de payer

```
[Nom et coordonnées de l'expéditeur]

[Nom et coordonnées du destinataire]

[Lieu], le [date]

LRAR n° [numéro de suivi]

Objet : Mise en demeure de payer - Facture n° [...] du [date]

Madame, Monsieur,

Par la présente, je vous mets en demeure de me régler, sous huitaine à compter de la réception
de la présente, la somme de [...] EUR au titre de la facture n° [...] émise le [date], dont
l'échéance était fixée au [date].

Cette créance est certaine, liquide et exigible.

Conformément à [l'article L441-10 du Code de commerce / aux conditions générales de vente
acceptées le [...] / à l'article 1231 du Code civil], des pénalités de retard au taux de [3 fois
le taux d'intérêt légal en vigueur, soit 7,86 % au 1er semestre 2026] s'appliquent depuis le
[date d'exigibilité], ainsi qu'une indemnité forfaitaire de recouvrement de 40 EUR.

À défaut de règlement dans le délai imparti, je me réserve le droit d'engager toute action
judiciaire utile à la préservation de mes droits, en ce compris une procédure d'injonction de
payer ou une assignation au fond, sans préjudice de la résolution du contrat aux torts exclusifs
du débiteur.

La présente mise en demeure produit ses effets de plein droit conformément à l'article 1344
du Code civil et fait courir les intérêts moratoires.

Je vous prie d'agréer, Madame, Monsieur, l'expression de mes salutations distinguées.

[Signature]

PJ : copie de la facture n° [...]
```

### Avenant à un contrat existant

```
AVENANT N° [numéro] AU CONTRAT [intitulé] DU [date]

Entre les soussignés :
[Partie 1, identification complète]
Et
[Partie 2, identification complète]

PRÉAMBULE
Les Parties ont conclu le [date] un contrat de [type] portant sur [objet]. Elles souhaitent en
modifier les stipulations afin de [motif].

EN CONSÉQUENCE, IL A ÉTÉ CONVENU CE QUI SUIT :

Article 1 - Modifications
L'article [N] du contrat est modifié comme suit :
"[Nouvelle rédaction]"

[Ou : L'article [N] est complété par les dispositions suivantes : "..."]
[Ou : Il est inséré un nouvel article [N bis] rédigé comme suit : "..."]

Article 2 - Maintien des autres stipulations
Toutes les autres stipulations du contrat initial demeurent inchangées et restent applicables.

Article 3 - Date d'effet
Le présent avenant prend effet à compter du [date].

Fait à [...], le [...], en deux exemplaires originaux.

[Signatures]
```

## Procédure d'Injonction de Payer (Récap)

Procédure simplifiée et peu coûteuse pour obtenir un titre exécutoire sur une créance certaine, liquide et exigible (art. 1405 et s. CPC).

**Cerfa selon la juridiction compétente :**
- **Tribunal judiciaire** (créances civiles, particuliers, baux d'habitation, prestations de service avec consommateur) : Cerfa **12948*06**, voir https://www.service-public.fr/simulateur/calcul/12948
- **Tribunal de commerce** (créances commerciales B2B, créances sur commerçants) : Cerfa **12946*02**
- **Juge des contentieux de la protection** (crédit conso, baux notamment) : Cerfa **16040*01**

Étapes :
1. Mise en demeure préalable LRAR (très utile pour démontrer la bonne foi devant le juge ; sans elle, des juges rejettent en 2026 pour défaut de tentative amiable)
2. Dépôt de la requête au greffe du tribunal du domicile du débiteur, avec pièces (contrat, facture, preuve de livraison, mise en demeure)
3. Examen sur pièces, sans audience contradictoire
4. Si fondée : ordonnance d'injonction de payer
5. **Signification au débiteur par commissaire de justice (ex-huissier)** dans les 6 mois
6. Délai d'opposition pour le débiteur : **1 mois** à compter de la signification
7. Sans opposition : ordonnance définitive, titre exécutoire, mesures d'exécution forcée possibles (saisie-attribution, saisie sur compte)

## Délais de Prescription Courants

| Action | Délai | Article |
|--------|-------|---------|
| Action contractuelle de droit commun | 5 ans | 2224 c. civ. |
| Action en nullité | 5 ans (à compter de la découverte du vice, butoir 20 ans) | 2224, 2232 c. civ. |
| Action des consommateurs contre professionnel | 2 ans | L218-2 c. conso |
| Garantie légale de conformité (vente conso) | 2 ans à compter de la délivrance (neuf), 1 an (occasion) | L217-3 c. conso |
| Vices cachés | 2 ans à compter de la découverte (butoir 20 ans à compter de la vente) | 1648 c. civ. + Cass. ch. mixte 21 juillet 2023 |
| Action en responsabilité contractuelle | 5 ans | 2224 c. civ. |
| Action en paiement entre commerçants ou contre commerçant | 5 ans | L110-4 c. com. |
| Loyers d'habitation | 3 ans | 7-1 loi du 6 juillet 1989 |
| Loyers commerciaux | 5 ans | L145-60 c. com. |
| Action en revendication de propriété immobilière | imprescriptible | 2227 c. civ. |

**Le point de départ varie** (date de l'inexécution, date de la connaissance par le créancier). À vérifier au cas par cas.

## Spécificités Consommateur (B2C)

À chaque contrat où l'une des parties est un **consommateur** (personne physique agissant à des fins n'entrant pas dans le cadre de son activité commerciale, industrielle, artisanale, libérale ou agricole, art. liminaire c. conso) :

1. **Information précontractuelle** (art. L111-1 c. conso) : caractéristiques essentielles, prix, identité du pro, garanties, modalités de paiement, exécution, traitement des réclamations, médiation
2. **Droit de rétractation 14 jours** pour les contrats à distance et hors établissement (art. L221-18 et s. c. conso) - sauf exceptions limitativement énumérées (art. L221-28 : biens personnalisés, biens périssables, presse, services pleinement exécutés avec accord express, etc.)
3. **Garantie légale de conformité** : 2 ans, présomption d'antériorité du défaut pendant 24 mois sur le neuf, 12 mois sur l'occasion
4. **Clauses abusives** : liste noire et grise (R212-1 et R212-2), réputées non écrites
5. **Action de groupe** possible (L623-1 et s. c. conso)

## Spécificités B2B Commerciales

- **Délais de paiement plafonnés** : 60 jours date facture ou 45 jours fin de mois (L441-10 c. com.). Sectoriels spécifiques pour l'agroalimentaire, les transports, etc.
- **Mention obligatoire CGV** : indemnité forfaitaire de recouvrement 40 EUR + pénalités de retard (taux d'intérêt légal × 3 par défaut, 7,86 % au 1er semestre 2026, ou taux de la BCE majoré de 10 points si choisi)
- **Pratiques restrictives** : déséquilibre significatif (L442-1), avantage sans contrepartie, rupture brutale de relations commerciales établies (préavis tenant compte de la durée et des usages)
- **Communication des CGV** : obligatoire à tout acheteur professionnel qui en fait la demande (L441-1)

## Secret des Affaires et Savoir-Faire

Régime issu de la loi n° 2018-670 du 30 juillet 2018 transposant la directive (UE) 2016/943, codifié aux **articles L151-1 à L154-1 du Code de commerce**.

Définition (art. L151-1) : information protégée si elle remplit cumulativement trois critères :
1. Pas généralement connue ou aisément accessible pour les personnes du milieu en cause
2. Valeur commerciale, effective ou potentielle, du fait de son caractère secret
3. Mesures de protection raisonnables prises par le détenteur (NDA, restrictions d'accès, marquage "confidentiel", procédures internes)

Sanctions de l'obtention/utilisation/divulgation illicite (art. L152-1 et s.) : responsabilité civile, mesures provisoires, interdictions, dommages-intérêts (incluant manque à gagner et bénéfices indus de l'auteur).

⚠️ Distinction avec le brevet (Code de la propriété intellectuelle, livre VI, art. L611-1 et s.) : un savoir-faire ou un workflow non breveté peut relever du secret des affaires si les conditions L151-1 sont remplies. Un NDA bien rédigé est l'une des "mesures de protection raisonnables" exigées.

Lien Légifrance art. L151-1 c. com. : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000037266553

## Risques de Requalification

- **Contrat de prestation de services requalifié en contrat de travail** : critère du lien de subordination, faisceau d'indices (Cass. soc. constante : directives, sanctions, exclusivité)
- **Contrat de partenariat requalifié en société de fait** : apports, partage des bénéfices et pertes, affectio societatis
- **Vente requalifiée en contrat d'entreprise** : si le travail spécifique excède la fourniture de la matière (Cass. 3e civ. constructeur de maison)
- **Contrat d'adhésion** (art. 1110 al. 2) : ouvre la porte à l'art. 1171 (clause non négociable créant un déséquilibre significatif réputée non écrite). Tout contrat-type est potentiellement concerné.

## Avertissement

Ce skill fournit une assistance à la rédaction, à l'analyse et au conseil en matière de droit des contrats français. **Il ne remplace pas un avocat.**

Pour les contrats à enjeux significatifs (cession d'entreprise, partenariat stratégique, contentieux engagé, contrat international, propriété intellectuelle complexe, M&A), consulter un avocat spécialisé.

Le droit des contrats évolue par la jurisprudence (Cour de cassation, Cour de justice de l'Union européenne) et par les réformes ponctuelles (réforme 2016, ordonnance 2021-1192 sur les sûretés, jurisprudence Cass. ch. mixte 21 juillet 2023 sur les vices cachés). Toujours vérifier la date des textes cités et la jurisprudence récente.

## Langue

Répondre en français par défaut. Passer en anglais si l'utilisateur écrit en anglais.

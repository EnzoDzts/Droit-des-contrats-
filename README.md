# Droit des Contrats Français — Claude Skill

Un skill Claude pour le droit des contrats français, à destination des particuliers, entreprises, freelances et juristes.

## Ce que fait ce skill

Il agit comme un copilote juridique spécialisé en droit des contrats (droit civil et droit commercial). Il couvre :

- **Formation du contrat** — offre, acceptation, capacité, consentement, contenu licite et certain
- **Vices du consentement** — erreur, dol, réticence dolosive, violence, abus de dépendance
- **Nullité et caducité** — nullité absolue vs relative, prescription, butoir 20 ans
- **Exécution** — force obligatoire, bonne foi, imprévision (art. 1195), exception d'inexécution
- **Inexécution** — résolution, résiliation, exécution forcée, réduction du prix, dommages-intérêts
- **Clause pénale** — validité, modération judiciaire
- **Contrats spéciaux** — vente, prestation de services, mandat, bail, prêt, dépôt
- **Clauses sensibles** — limitation de responsabilité, non-concurrence, force majeure, juridiction
- **CGV / CGU / NDA** — rédaction, clauses abusives, déséquilibre significatif
- **Contrats SaaS et partenariats commerciaux** — propriété intellectuelle, confidentialité
- **Secret des affaires** — protection L151-1 C. com., directive UE 2016/943
- **Droit de la consommation** — rétractation 14 jours, garantie légale conformité, clauses abusives
- **B2B** — délais de paiement, pénalités de retard, injonction de payer
- **Vices cachés** — régime issu de Cass. ch. mixte 21 juillet 2023

## Structure

```
droit-contrats-fr/
└── SKILL.md        # Skill principal avec workflow, templates et références
```

Le skill contient notamment :

- Un **workflow obligatoire** de collecte de contexte avant toute analyse
- Un **repère sur la réforme 2016** (ordonnance 2016-131, loi de ratification 2018)
- Les **données 2026** à jour (taux d'intérêt légal, plancher pénalités B2B, IFR)
- Des **templates** complets (NDA, devis valant contrat freelance, mise en demeure de payer, avenant)
- Un récap de la **procédure d'injonction de payer** avec les bons Cerfa selon la juridiction
- Un tableau des **délais de prescription** courants
- Les **risques de requalification** (prestation en contrat de travail, contrat d'adhésion, etc.)
- Des **liens directs** vers Légifrance, service-public.fr et la Cour de cassation pour chaque texte cité

## Données vérifiées (mai 2026)

| Élément | Valeur | Source |
|---------|--------|--------|
| Taux d'intérêt légal pro (1er sem. 2026) | 2,62 % | [economie.gouv.fr](https://www.economie.gouv.fr/particuliers/gerer-mon-argent/emprunter-et-sassurer/tout-savoir-sur-le-taux-dinteret-legal) |
| Taux d'intérêt légal particulier (1er sem. 2026) | 6,67 % | idem |
| Plancher pénalités B2B (3 × taux légal) | 7,86 % | [L441-10 C. com.](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000038411604) |
| Indemnité forfaitaire de recouvrement B2B | 40 € | [D441-5 C. com.](https://www.legifrance.gouv.fr) |
| Vices cachés — délai d'action | 2 ans + butoir 20 ans | [Cass. ch. mixte 21/07/2023](https://www.courdecassation.fr/toutes-les-actualites/2023/07/21/communique-vices-caches-dans-quel-delai-laction-en-garantie-peut) |
| Cerfa injonction de payer (Trib. commerce) | 12946*02 | [service-public.fr](https://www.service-public.fr) |
| Cerfa injonction de payer (Trib. judiciaire) | 12948*06 | [service-public.fr](https://www.service-public.fr/simulateur/calcul/12948) |

## Installation

Télécharger `droit-contrats-fr.skill` et l'importer dans Claude via **Settings → Capabilities → Skills → Upload skill**.

## Avertissement légal

Ce skill fournit une assistance à la rédaction, à l'analyse et au conseil en matière de droit des contrats français. **Il ne remplace pas un avocat.** Pour les contrats à enjeux significatifs (cession d'entreprise, partenariat stratégique, contentieux engagé, contrat international), consulter un avocat spécialisé. Les données chiffrées (taux, barèmes, délais) évoluent régulièrement et sont à recouper avec les sources officielles.

## Sources principales

- [Légifrance — Code civil](https://www.legifrance.gouv.fr/codes/texte_lc/LEGITEXT000006070721)
- [Légifrance — Code de commerce](https://www.legifrance.gouv.fr/codes/texte_lc/LEGITEXT000005634379)
- [Légifrance — Code de la consommation](https://www.legifrance.gouv.fr/codes/texte_lc/LEGITEXT000006069565)
- [Service-public.fr](https://www.service-public.fr)
- [Cour de cassation](https://www.courdecassation.fr)
- [DGCCRF — Pratiques commerciales](https://www.economie.gouv.fr/dgccrf)

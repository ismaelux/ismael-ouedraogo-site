# Semaine du 14 décembre 2026 : rédaction

Rédigé le jeudi 17 décembre 2026 (heure de Paris) par l'agent rédacteur.

- **Contrôle du calendrier** : samedi de la semaine = 2026-12-19, présent dans redaction/calendrier.md.
- **Anti-doublon** : aucune branche veille-* non fusionnée créée depuis le lundi 14 décembre ; aucun commit sur main depuis le 22 novembre. Cycle non couvert, rédaction lancée.
- **Branche** : `veille-2026-12-17` (créée à partir de origin/main, poussée ; rien sur main).
- **id** : 13 ; date affichée 19 DÉC 2026 (DEC en EN et ZH).
- **Titre** : « Dette du Sénégal : Pékin et Paris à la même table, pour un cinquième de la dette »
- **Catégorie** : Géopolitique mondiale / Global Geopolitics (l'analyse 12 était en Intégration économique africaine).
- **Durée de lecture** (formule readingTime) : FR 20 min (4 578 mots), EN 18 min, ZH 17 min. La version française est à la limite haute : toute addition du relecteur doit être compensée par une coupe.

## Thèse et plan

La coprésidence Chine-France, devenue une routine du Cadre commun, accélère l'accès au FMI, mais l'exclusion de la dette en FCFA (34 %) et de la dette multilatérale (24 %) réduit l'assiette (Exim Bank of China, AFD, eurobonds et TRS : 22,2 % de la dette de l'administration centrale ; 36,8 % au maximum) et concentre l'effort sur les créanciers privés ; la comparabilité de traitement, puis la légitimité budgétaire de Dakar, fixent le calendrier. Contre-argument discuté : l'échange de dette intérieure du Ghana (février 2023) et la possibilité que la contrainte soit politique plutôt que créancière.

Sections : introduction ; Du comité au conseil du FMI ; Une crise ouverte par la révision des comptes publics ; Une assiette réduite à une fraction de la dette ; Le franc CFA, frontière du traitement ; Pékin et Paris, deux créanciers aux intérêts distincts ; La comparabilité de traitement ; Le verrou de Dakar ; Scénarios ; Sources.

## Faits ajoutés au dossier (vérifiés le 17 décembre)

- Décret n° 2026-2809 du 14 décembre 2026 mettant en vigueur la loi de finances 2027 (article 68 de la Constitution) : Le Soleil, Dakaractu, Al Jazeera.
- Conseil d'administration du FMI attendu le 22 décembre (trois sources de Reuters, reprises par Dakaractu, 14 déc.) ; non confirmé par le FMI : écrit comme tel.
- Séquence comité → conseil du FMI → accord de principe pour le Ghana (assurances 12 mai 2023, conseil 17 mai 2023), la Zambie (assurances 30 juillet 2022, conseil 31 août 2022), le Tchad (conseil 10 décembre 2021) et l'Éthiopie (conseil 29 juillet 2024) : communiqués du FMI.
- Échange de dette intérieure du Ghana : 82,99 Md GH¢ (84,9 %), clos le 10 février 2023 (ministère des Finances du Ghana).
- Résolution de l'Assemblée contestant le décret sur la LFR ; Sonko qualifie la restructuration de déshonorante (Le Soleil, Al Jazeera).

## Références retenues (aucun auteur déjà cité dans les notes des analyses publiées ou en attente)

1. Michael Tomz, *Reputation and International Cooperation*, Princeton UP, 2007 (défaut excusable ou de mauvaise foi ; dette cachée).
2. Patrick Bolton et Olivier Jeanne, « Structuring and Restructuring Sovereign Debt: The Role of Seniority », RES, 2009 (assiette étroite).
3. Nicola Gennaioli, Alberto Martin et Stefano Rossi, « Sovereign Default, Domestic Banks, and Financial Institutions », Journal of Finance, 2014 (exclusion de la dette en FCFA ; extension régionale présentée comme interprétation).
4. Anna Gelpern et al., « How China Lends », Economic Policy, 2023 (pratique contractuelle chinoise). Sebastian Horn travaille à la Banque mondiale (lien indirect possible avec le parcours d'Ismaël, entité distincte).
5. Rohan Pitchford et Mark L. J. Wright, « Holdouts in Sovereign Debt Restructuring », RES, 2012 (retards et comités parallèles).

Écartés : Eaton et Gersovitz (1981), Cruces et Trebesch (2013), pour tenir dans cinq références.

## Figures (combinaison pairs + line + stacked ; analyse 12 : table + line + bars)

1. `pairs` (section 1) : mois écoulés entre la formation du comité officiel et, d'une part, l'approbation du programme par le FMI, d'autre part l'accord de principe (Ghana 0,2/8 ; Zambie 2,5/12 ; Tchad 8/19 ; Éthiopie 34/42). Montre que le conseil du FMI vient vite et l'accord lentement. Durées calculées par l'auteur à partir des fiches du Club de Paris et des communiqués du FMI.
2. `line` (section 2, évolution dans le temps) : dette en % du PIB, Cour des comptes (administration centrale, 2019-2023) et FMI (administrations publiques, 2022-2025, via FRED). Deux périmètres distincts, signalés dans la note, jamais raccordés.
3. `stacked` en parts (section 3) : composition de la dette de l'administration centrale par trimestre, fin 2025 à septembre 2026 (DGFD, T3 2026). Les valeurs absolues produisaient des libellés coupés ; passage en parts (%) après contrôle visuel, montants en Md FCFA rappelés dans la note.

## Contrôles

- Imports node des trois fichiers : OK ; analyse en tête de BULLETINS_FR, BULLETINS_EN et BULLETINS_ZH ; id 13.
- Structure identique FR/EN/ZH (sections, paragraphes, figures, items, factbox, scénarios, 5 notes, URL) : OK ; Sources ZH = chaîne EN identique.
- Appels [^1]..[^5] avant la ponctuation, dans l'ordre, = 5 notes : OK.
- Aucun « — » (FR, EN, ZH) ; aucun mot interdit ; au plus un « c'est-à-dire » (0) ; « moins … que » : 1.
- Attributions FR : 2 (« selon elle » pour Fitch, « selon le principe ») soit 0,44 pour 1 000 mots ; EN 0,7 pour 1 000.
- Paragraphes dont la première phrase fait 12 mots ou moins : FR 0/28 ; EN 1/28. Paragraphes de 100 à 200 mots. Sections titrées : 3 ou 4 paragraphes.
- Titres de scénarios absents des analyses existantes : OK.
- `npm ci` et `npx vite build` : OK. Rendu Playwright (vite preview, #analyse-13-fr/en/zh) en 1200 et 390 px : aucune erreur de page, pas de défilement horizontal, figures contrôlées visuellement.

## Points incertains pour le relecteur

- Coprésidence Chine-France : non confirmée officiellement (deux sources sur trois de Reuters) ; écrite au conditionnel.
- Date du conseil du FMI (22 décembre) : non confirmée ; si le conseil se réunit avant samedi ou si la date change, mettre à jour l'introduction et le premier point « En bref ».
- Écart entre les TRS levés (721 Md FCFA, Bloomberg) et l'encours DGFD (998,9 Md) : seul l'encours DGFD est utilisé.
- Fonction actuelle de Mark Wright décrite prudemment (« devenu ensuite économiste dans le Système fédéral de réserve ») ; à préciser si le relecteur la vérifie.
- La lecture du traitement officiel zambien (allongement des maturités et baisse des taux plutôt que réduction du principal) repose sur la fiche du Club de Paris ; à revérifier.
- Durée de lecture FR à 20 min, limite haute.

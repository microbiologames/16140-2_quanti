# ISO 16140-2 — méthodes quantitatives

Application web d'interprétation des données brutes d'études de validation de méthode,
portée depuis une application MATLAB (`VDMA_quanti_v5_1.mlapp`) utilisée par l'équipe
d'ADRIA. Tout tourne dans le navigateur : aucune donnée ne quitte le poste.

En ligne : https://microbiologames.github.io/16140-2_quanti/
Hors ligne : un fichier HTML unique, lien en pied de page.

## La règle qui prime

**La parité numérique avec l'application MATLAB v5.1 n'est pas négociable.** C'est la
raison d'être du projet : l'équipe doit pouvoir remplacer l'ancien outil sans que les
résultats bougent d'un chiffre.

Avant de toucher au calcul, lire [`docs/MATLAB_PARITY.md`](docs/MATLAB_PARITY.md) : il
décrit l'algorithme, tranche les questions déjà tranchées, et liste les défauts de
l'application d'origine qui sont corrigés — et ceux qui sont reproduits volontairement.

## Commandes

```bash
npm install
npm run dev              # http://localhost:5173
npm test                 # 177 tests (Vitest)
npm run typecheck
npm run build            # dist/ — le site
npm run build:standalone # dist-standalone/ISO16140-2-quanti.html — la version hors ligne
npm run parity -- <chemin du dépôt privé de références>
```

`npm run parity` rejoue les fichiers d'entrée réels et compare les six tableaux, cellule
par cellule, aux classeurs produits par MATLAB. **C'est le contrôle qui compte.** Il ne
tourne pas en intégration continue — les données ne peuvent pas figurer dans un dépôt
public — donc il faut le lancer à la main après toute modification du calcul.

Dernier résultat connu : 42 classeurs comparables sur 43, aucun écart de calcul.

## Où regarder

| | |
|---|---|
| `src/core/` | Le domaine : classement des valeurs, lecture du jeu de données, statistiques, tableaux, figures, dictionnaire de traduction |
| `src/io/` | Lecture des classeurs, rendu SVG des figures, écriture du `.xlsx` |
| `src/ui/` | Composants React, palettes, thème |
| `src/stats/` | Lois de probabilité et régression, testées contre SciPy |
| `scripts/` | Contrôle de parité, construction de la version hors ligne |
| `docs/` | Spécification, format d'entrée, architecture, feuille de route |

## Ce qu'il ne faut pas faire

Chacun de ces points a une raison, documentée là où il s'applique.

- **Ne pas changer la formule des limites.** C'est `t·SD·√(1+1/n)`, un intervalle de
  prédiction. La variante `t·SD/√n` de l'amendement ISO a été essayée puis abandonnée :
  elle rétrécit quand l'étude grandit, donc classe d'autant plus d'échantillons en
  aberrants qu'on en teste.
- **Ne pas renommer les feuilles du classeur** (`Tableau 1`…`Tableau 6`, `Plot_*`,
  `Bland Altman`). Ce sont des repères pour l'équipe et ses modèles de rapport. Seule
  la feuille de données suit la langue.
- **Ne pas traduire ce qui vient du fichier d'entrée** — noms de catégories, de types,
  de produits. Ce sont les données de l'utilisateur.
- **Ne pas employer de fonction Excel postérieure à 2007** dans les formules exportées
  (`T.INV.2T`, `STDEV.S`…). Elles exigeraient un préfixe `_xlfn.` et ne s'ouvriraient
  pas partout. Utiliser `TINV`, `COUNTIFS`, `AVERAGEIFS`, `SUMPRODUCT`.
- **Ne jamais commiter de données client, de rapport nominatif ou la norme ISO** dans ce
  dépôt : il est public. Voir [`docs/REFERENCES.md`](docs/REFERENCES.md).
- **Ne pas ajouter de dépendance réseau.** L'application doit rester utilisable hors
  ligne, en fichier unique. Pas de CDN, pas de police distante, pas d'appel d'API.

## Conventions

- **Français** partout : commentaires, documentation, messages de commit, interface.
- Les commentaires expliquent **pourquoi**, pas quoi. Beaucoup portent sur un piège
  rencontré ; ne pas les supprimer sans comprendre ce qu'ils protègent.
- Les couleurs sont des variables CSS, jamais des valeurs en dur dans les composants.
  Deux définitions coexistent — CSS pour l'écran, littérales pour l'export — et un test
  les verrouille l'une sur l'autre.
- Toute valeur numérique attendue dans un test est **générée**, jamais écrite de
  mémoire. SciPy sert de référence. Une valeur de Student écrite de tête s'est déjà
  révélée fausse au 9ᵉ chiffre.

## Vérifier avant d'affirmer

- **Ne pas masquer la sortie de `npm run build`.** Une erreur de typage dans un test a
  déjà fait passer un `dist/` périmé pour un build réussi, et m'a fait conclure à tort
  qu'un correctif ne marchait pas.
- **Tester dans un vrai navigateur** quand on touche aux figures, à l'export ou à la
  version hors ligne : Chromium est préinstallé (`/opt/pw-browsers/chromium-1194/`),
  Playwright s'installe avec `npm install --no-save playwright` et se lance avec
  `executablePath` pointé dessus. Le rendu des figures passe par un canvas — ce qui se
  vérifie, ne se suppose pas.
- La version hors ligne se teste en `file://`, export Excel compris.

## Dépôt privé de références

Le code MATLAB d'origine, 63 fichiers d'entrée réels, 117 classeurs de sortie, les
rapports de validation et la norme sont dans un dépôt séparé et privé :

`microbiologames/temp_ISO16140-2-validation-private-references`

Pour y accéder depuis une session Claude Code, l'attacher avec l'outil `add_repo` puis
le cloner. Il est nécessaire pour `npm run parity`, et pour toute question sur le
comportement d'origine.

## Déploiement

Chaque push sur `main` déclenche le workflow Pages. **Attention :** la branche par
défaut du dépôt est restée `claude/amazing-dirac-jbbj3s`, et l'environnement
`github-pages` n'autorise les déploiements que depuis la branche par défaut. Tant que
ce n'est pas changé dans Settings → Branches, un push sur `main` construit mais ne
déploie pas : il faut déclencher le workflow à la main depuis la branche par défaut.

## État

Chaîne complète : lecture, calcul, tableaux, figures, export Excel avec formules,
résultats en français ou en anglais, version hors ligne. La suite envisagée est dans
[`docs/ROADMAP.md`](docs/ROADMAP.md) — l'édition des libellés et le choix des couleurs
par série restent à faire.

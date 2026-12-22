<a href="https://3druck.com/en/programs/freecad-1-1-4-over-30-bug-fixes-and-protection-against-zip-slip-vulnerabilities-29163435/"><img src="https://3druck.com/wp-content/uploads/2026/09/freedcad.jpg" alt="FreeCAD 1.1.4" width="240"></a>

# Ressort paramétrique sur glissière (FreeCAD 1.1)

Modèle FreeCAD dans lequel un **ressort hélicoïdal** s'adapte automatiquement à la distance entre deux pads reliés par une **liaison glissière**. Quand le pad du haut coulisse, la hauteur de l'hélice change et le ressort s'allonge ou se comprime.

Testé avec **FreeCAD 1.1.4** et l'atelier **Assembly** natif.

## Sommaire

1. [Fichiers du projet](#fichiers-du-projet)
2. [Principe](#principe)
3. [Contenu du document](#contenu-du-document)
4. [Mise en place pas à pas](#mise-en-place-pas-à-pas)
5. [La macro de suivi](#la-macro-de-suivi)
6. [Limites et valeurs à respecter](#limites-et-valeurs-à-respecter)
7. [Dépannage](#dépannage)

## Fichiers du projet

```text
.
├── models/
│   └── ressort.FCStd
├── macros/
│   └── suivi_ressort.FCMacro
├── images/
│   ├── code_macro.png
│   ├── gestionnaire_macros.png
│   ├── ressort_max.png
│   ├── ressort_milieu.png
│   ├── ressort_min.png
│   ├── tableur.png
│   └── structure.png
├── LICENSE
└── README.md
```

- [Modèle FreeCAD](models/ressort.FCStd)
- [Macro de suivi](macros/suivi_ressort.FCMacro)
- [Captures d'écran](images/)

## Principe

La chaîne de calcul va toujours dans le même sens :

```text
Glissière → position du Body du haut → tableur (cellule Ecart) → hauteur de l'hélice → ressort
```

- Le **pad du bas** est fixe.
- Le **pad du haut** coulisse sur un axe, entre 20 mm et 70 mm d'écart.
- Une cellule du **tableur** (`Ecart`) lit la distance réelle entre les deux pads.
- La **hauteur de l'hélice** est une expression qui dépend de `Ecart`.
- Le ressort est fixé au pad du bas et ne dépend jamais du pad du haut, ce qui évite les dépendances circulaires.

## Contenu du document

Chaque pad et le ressort sont dans **leur propre Body**.

![Structure des objets dans l'arbre FreeCAD](images/structure.png)

| Objet (nom interne) | Label | Rôle |
|---|---|---|
| `Body` | Corps | Ressort : contient `Sketch` (carré de 10 mm) et `AdditiveHelix` |
| `Body001` | Corps001 | Un des deux pads : `Sketch001` + `Pad` |
| `Body002` | Corps002 | L'autre pad : `Pad001` |
| `Spreadsheet` | Spreadsheet | Tableur contenant la cellule `Ecart` |
| `Assembly` | Assembly | Assemblage (`Assembly::AssemblyObject`) |
| `GroundedJoint` | GroundedJoint | Bloque une pièce dans l'espace (pad du bas) |
| `Joint001` | Fixed | Liaison fixe : ressort ↔ pad du bas |
| `Joint` | Slider001 | Liaison glissière : pad du bas ↔ pad du haut |

> Les noms internes peuvent différer dans ton document. Pour les lister, dans la console Python de FreeCAD :
>
> ```python
> [print(o.Name, "|", o.Label, "|", o.TypeId) for o in App.ActiveDocument.Objects]
> ```
>
> `getObject()` cherche le **nom interne** (première colonne), pas le label affiché dans l'arbre.

## Mise en place pas à pas

### 1. Le tableur

Dans l'atelier **Spreadsheet** :

- `A1` : `Ecart`
- `B1` : la formule qui lit la distance entre les pads (voir ci-dessous)
- Clic droit sur `B1` → **Propriétés** → **Alias** : `Ecart`

![Cellule Ecart configurée dans le tableur](images/tableur.png)

Formule recommandée pour `B1`, qui mesure l'écart entre la face du dessous du pad du haut et la face du dessus du pad du bas :

```text
=max(<<Corps001>>.Shape.BoundBox.ZMin - <<Corps002>>.Shape.BoundBox.ZMax; 20 mm)
```

Remplace `<<Corps001>>` et `<<Corps002>>` par les labels de ton pad du haut et de ton pad du bas, et remplace `Z` par `X` ou `Y` si la glissière est sur un autre axe. Le `max(...; 20 mm)` empêche que l'hélice reçoive une hauteur nulle ou négative (erreur `height too small!`). Tu peux aussi plafonner avec `min(...; 70 mm)`.

Autre formule possible, si le `Placement` du Body du haut change réellement quand il glisse :

```text
=max(Body001.Placement.Base.z - 20 mm; 20 mm)
```

Ici `20 mm` est l'épaisseur du pad du bas.

### 2. Le ressort

1. Dans le Body du ressort, crée une esquisse avec un **carré de 10 mm** (le profil du fil).
2. Attache-la à la **face du dessus du pad du bas** (*Map Mode* : `FlatFace`). Pour un Body séparé, accepte la référence externe.
3. Centre-la avec **Attachment Offset** (x, y) et mets `z = 5 mm` : le bas du carré repose sur la face du pad.
4. Crée une **Additive Helix** :
   - **Mode** : `Height-Turns-Angle`
   - **Height** : `Spreadsheet.Ecart - 10 mm`
   - **Turns** : un nombre fixe (voir les limites plus bas)

Le retrait de 10 mm compense le profil : le carré déborde de 5 mm de chaque côté du chemin de l'hélice, soit 10 mm au total. Sans ce retrait, le ressort dépasse de 5 mm au-dessus du pad du haut.

### 3. L'assemblage

1. `GroundedJoint` : bloque le pad du bas.
2. Liaison **Fixed** : le Body du ressort est fixé au pad du bas, en choisissant des références sur le **pad du bas** et sur le ressort, jamais sur le pad du haut.
3. Liaison **Slider** : pad du bas ↔ pad du haut. Active les limites de course (`EnableLengthMin` / `EnableLengthMax`, avec `LengthMin` et `LengthMax`) pour rester entre 20 et 70 mm.

### 4. Éviter les dépendances circulaires

- Le ressort ne doit être lié ni par une esquisse ni par une liaison au pad du haut.
- Tout part de la cellule `Ecart`.
- Si FreeCAD signale une boucle, vérifie qu'aucune référence du ressort ne pointe vers le pad du haut.

## La macro de suivi

FreeCAD 1.1 ne recalcule pas le document pendant qu'on déplace une pièce dans l'assemblage. Le ressort ne se met donc à jour qu'après un recalcul manuel (**Ctrl+R**). La macro `suivi_ressort.FCMacro` automatise cette étape.

### Fonctionnement

- Un `QTimer` interroge la position du pad du haut toutes les 300 ms.
- Si la position a changé, la macro marque le tableur comme modifié (`touch()`) puis lance `doc.recompute()`.
- Le tableur recalcule `Ecart`, l'hélice recalcule sa hauteur, et le ressort suit.

![Code de la macro de suivi](images/code_macro.png)

### Installation

1. Copie [`macros/suivi_ressort.FCMacro`](macros/suivi_ressort.FCMacro) dans le dossier de macros de FreeCAD. Sous Windows : `%APPDATA%\FreeCAD\v1-1\Macro\`. Pour connaître le dossier exact : **Macro** → **Macros…**, le chemin est affiché en haut.
   
   ![Emplacement et bouton Exécuter dans le gestionnaire de macros](images/gestionnaire_macros.png)

2. Ouvre le fichier et modifie les réglages au début :

   ```python
   NOM_OBJET_HAUT = "Body001"   # objet qui bouge quand le pad du haut glisse
   NOM_TABLEUR    = "Spreadsheet"
   INTERVALLE_MS  = 300         # 300 à 1000 selon la lenteur du recalcul
   DEBUG          = False       # True pour afficher la position lue dans le Rapport
   ```

3. Ouvre ton document, puis lance la macro : **Macro** → **Macros…** → `suivi_ressort` → **Exécuter**.
4. Le message `Suivi ressort actif` apparaît dans la vue Rapport.

### Points techniques importants

- Le minuteur est stocké dans `__main__` et rattaché à la fenêtre principale (`FreeCADGui.getMainWindow()`). Sans cela, Python supprime le minuteur à la fin de la macro et le suivi ne fonctionne qu'une seule fois.
- Relancer la macro arrête d'abord l'ancien suivi, il n'y a donc pas de doublon.
- Il faut relancer la macro à chaque ouverture du document.
- Pour arrêter le suivi, dans la console Python :

  ```python
  __main__.suivi_ressort_timer.stop()
  ```

## Limites et valeurs à respecter

- **Pas minimum** : avec un profil carré de 10 mm, le pas de l'hélice ne doit pas descendre sous 10 mm, sinon les spires se chevauchent. Le pas vaut `(Ecart - 10 mm) / Turns`.
- **Nombre de tours** : à 20 mm d'écart, la hauteur utile est de 10 mm, ce qui limite à **1 tour**. Pour 2 tours sur toute la course de 20 à 70 mm, il faut un fil plus fin (par exemple un carré de 6 mm) ou une course minimale plus grande.
- **Fluidité** : chaque recalcul d'une hélice prend du temps. Le ressort suit donc par à-coups pendant le glissement, et se stabilise une fois le pad arrêté. Augmente `INTERVALLE_MS` si FreeCAD ralentit.
- **Mise à jour** : le recalcul est déclenché par la macro, pas par FreeCAD lui-même.

### Positions extrêmes et intermédiaire

#### Course minimale

![Ressort à la position minimale](images/ressort_min.png)

#### Position intermédiaire

![Ressort à la position intermédiaire](images/ressort_milieu.png)

#### Course maximale

![Ressort à la position maximale](images/ressort_max.png)

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `Error: height too small!` sur `AdditiveHelix` | La hauteur vaut 0 ou une valeur négative | Protège la formule de `B1` avec `max(...; 20 mm)` ; vérifie que `Ecart` affiche une valeur positive en mm |
| `Ecart` reste à `-20 mm` | L'objet cité ne change pas de placement | Cite l'objet qui bouge réellement, ou utilise la formule avec `Shape.BoundBox` |
| `'NoneType' object has no attribute 'Placement'` | Le nom dans la macro n'existe pas | Utilise le **nom interne** (colonne `Name`), pas le label |
| Le ressort dépasse de 5 mm | La hauteur est mesurée au centre du profil | `Height = Spreadsheet.Ecart - 10 mm` et `z = 5 mm` sur l'esquisse |
| La macro ne met à jour qu'une fois | Le minuteur est supprimé en fin de macro | Utilise la version fournie (minuteur stocké dans `__main__`) |
| Rien ne bouge malgré la macro | La macro lit un objet immobile | Active `DEBUG = True` et regarde si la position lue change dans la vue Rapport |
| Dépendance circulaire | Le ressort dépend du pad du haut | Fixe le ressort uniquement au pad du bas |

## Licence

Ce projet est distribué sous la [Licence MIT](LICENSE).

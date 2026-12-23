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
 
- Le **pad du bas** (`Body001`) est fixe : il est ancré par un `GroundedJoint`.
- Le **pad du haut** (`Body002`) coulisse sur un axe grâce à une liaison glissière dont la course est limitée entre **42 mm et 150 mm** (`LengthMin` / `LengthMax`).
- Une cellule du **tableur** (`Ecart`) mesure la distance réelle entre la face du dessus du pad du bas et la face du dessous du pad du haut.
- La **hauteur de l'hélice** est une expression qui dépend de `Ecart` : `Spreadsheet.Ecart - 10`.
- Le ressort est dans un Body séparé et ne dépend jamais du pad du haut, ce qui évite les dépendances circulaires.
 
## Contenu du document
 
Chaque pad et le ressort sont dans **leur propre Body**.
 
![Structure des objets dans l'arbre FreeCAD](images/structure.png)
 
| Objet (nom interne) | Label | Rôle |
|---|---|---|
| `Body` | Corps | **Ressort** : `Sketch` (profil du fil), `AdditiveHelix`, puis deux balayages `AdditivePipe` et `AdditivePipe001` (raccords d'extrémité) avec leurs esquisses `Sketch003` à `Sketch006` et leurs plans de référence `DatumPlane`, `DatumPlane001`, `DatumPlane002` |
| `Body001` | Corps001 | **Pad du bas**, fixe : `Sketch001` (carré de 60 × 60 mm) + `Pad` (5 mm d'épaisseur) |
| `Body002` | Corps002 | **Pad du haut**, coulissant : `Sketch002` (carré de 60 × 60 mm) + `Pad001` (5 mm d'épaisseur) |
| `Spreadsheet` | Spreadsheet | Tableur : `A1` = `Ecart`, `B1` = formule de distance (alias `Ecart`) |
| `Assembly` | Assembly | Assemblage (`Assembly::AssemblyObject`) contenant les trois Bodies et les liaisons |
| `GroundedJoint` | GroundedJoint | Ancre `Body001` (pad du bas) dans l'espace |
| `Joint` | Slider001 | Liaison glissière : `Body001` (Face5) ↔ `Body002` (Face6), limites de course activées (42 mm à 150 mm) |
 
> Les noms internes peuvent différer dans ton document. Pour les lister, dans la console Python de FreeCAD :
>
> ```python
> [print(o.Name, "|", o.Label, "|", o.TypeId) for o in App.ActiveDocument.Objects]
> ```
>
> `getObject()` cherche le **nom interne** (première colonne), pas le label affiché dans l'arbre.
 
> Le Body du ressort fait partie de l'assemblage mais n'a **aucune liaison** : il reste à la position donnée par son propre `Placement`. Comme le pad du bas est ancré, le ressort ne bouge donc pas. Pour le verrouiller proprement, tu peux ajouter une liaison `Fixed` entre le ressort et le pad du bas.
 
## Mise en place pas à pas
 
### 1. Le tableur
 
Dans l'atelier **Spreadsheet** :
 
- `A1` : `Ecart`
- `B1` : la formule qui lit la distance entre les pads (voir ci-dessous)
- Clic droit sur `B1` → **Propriétés** → **Alias** : `Ecart`
 
![Cellule Ecart configurée dans le tableur](images/tableur.png)
 
Formule utilisée dans le modèle pour `B1` : distance entre la face du dessous du pad du haut (`Corps002`) et la face du dessus du pad du bas (`Corps001`) :
 
```text
=<<Corps002>>.Shape.BoundBox.ZMin - <<Corps001>>.Shape.BoundBox.ZMax
```
 
- Dans l'état enregistré, le pad du bas occupe z = −5 à 0 mm et le pad du haut z = 42 à 47 mm, donc `Ecart` = **42 mm**.
- Remplace `Z` par `X` ou `Y` si la glissière est sur un autre axe.
- Le haut doit être cité en premier : en inversant les deux termes, `Ecart` devient négatif.
 
Variante protégée, qui empêche l'hélice de recevoir une hauteur nulle ou négative (erreur `height too small!`) :
 
```text
=max(<<Corps002>>.Shape.BoundBox.ZMin - <<Corps001>>.Shape.BoundBox.ZMax; 42 mm)
```
 
### 2. Le ressort
 
Le Body `Corps` contient :
 
1. **`Sketch`** (profil du fil), attaché au plan XZ du Body : un **cercle de rayon 2,5 mm (fil de 5 mm de diamètre)** dont le centre est à **20 mm de l'axe** et à 5 mm de hauteur. Le rayon moyen du ressort est donc de 20 mm.
2. **`AdditiveHelix`** avec les réglages suivants :
   - **Mode** : `Height-Turns-Angle`
   - **Height** : `Spreadsheet.Ecart - 10`
   - **Turns** : `5`
   - **Angle** : `0`
3. **`AdditivePipe`** et **`AdditivePipe001`** : deux balayages du même cercle de 5 mm le long d'un arc de rayon 5 mm, à chaque extrémité de l'hélice. Ils sont attachés aux faces de fin de l'hélice par les plans de référence (`DatumPlane`, `DatumPlane001`, `DatumPlane002`), donc ils suivent la hauteur de l'hélice.
 
Le retrait de 10 mm dans `Height` correspond aux deux arcs de raccord de 5 mm : à l'état enregistré, 5 + 32 + 5 = 42 mm, soit exactement `Ecart`.
 
Le Body du ressort est positionné par son propre `Placement` : x = −5 mm, y = −20 mm, rotation de 90° autour de Z.
 
> Dans l'hélice, le champ **Pitch** contient encore l'expression `Height / 3`, qui ne correspond pas à la valeur enregistrée (6,4 mm, soit 32 / 5, calculée avec `Turns` = 5). En mode `Height-Turns-Angle` le pas est déduit de la hauteur et du nombre de tours : tu peux supprimer cette expression pour éviter la confusion.
 
### 3. L'assemblage
 
1. `GroundedJoint` : ancre le pad du bas (`Body001`).
2. Liaison **Slider** (`Joint`, label `Slider001`) : pad du bas ↔ pad du haut, avec `EnableLengthMin` et `EnableLengthMax` activés, `LengthMin` = 42 mm et `LengthMax` = 150 mm.
3. Le ressort n'a pas de liaison (voir la remarque plus haut).
 
### 4. Éviter les dépendances circulaires
 
- Le ressort ne doit être lié ni par une esquisse ni par une liaison au pad du haut.
- Tout part de la cellule `Ecart`.
- Si FreeCAD signale une boucle, vérifie qu'aucune référence du ressort ne pointe vers le pad du haut.
 
## La macro de suivi
 
FreeCAD 1.1 ne recalcule pas le document pendant qu'on déplace une pièce dans l'assemblage. Le ressort ne se met donc à jour qu'après un recalcul manuel (**Ctrl+R**). La macro `suivi_ressort.FCMacro` automatise cette étape.
 
### Fonctionnement
 
- Un `QTimer` interroge la position du pad du haut (`Body002`) toutes les 300 ms.
- Si la position a changé, la macro marque le tableur comme modifié (`touch()`) puis lance `doc.recompute()`.
- Le tableur recalcule `Ecart`, l'hélice recalcule sa hauteur, et le ressort suit.
 
![Code de la macro de suivi](images/code_macro.png)
 
### Installation
 
1. Copie [`macros/suivi_ressort.FCMacro`](macros/suivi_ressort.FCMacro) dans le dossier de macros de FreeCAD. Sous Windows : `%APPDATA%\FreeCAD\v1-1\Macro\`. Pour connaître le dossier exact : **Macro** → **Macros…**, le chemin est affiché en haut.
 
   ![Emplacement et bouton Exécuter dans le gestionnaire de macros](images/gestionnaire_macros.png)
 
2. Ouvre le fichier et vérifie les réglages au début :
 
   ```python
   NOM_OBJET_HAUT = "Body002"   # pad du haut (Corps002), celui qui coulisse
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
 
- **Course de la glissière** : de 42 mm à 150 mm (`LengthMin` / `LengthMax`). À 42 mm le ressort est à sa compression maximale, à 150 mm à son extension maximale.
- **Pas de l'hélice** : il vaut `(Ecart - 10 mm) / 5` avec les 5 tours du modèle, soit **6,4 mm à 42 mm** d'écart et **28 mm à 150 mm**.
- **Pas minimum** : le fil a un diamètre de 5 mm, donc le pas ne doit pas descendre sous 5 mm, sinon les spires se chevauchent. Avec 5 tours, cela donne un écart minimum de **35 mm** : la limite de 42 mm laisse un jeu de 1,4 mm entre les spires. Si tu abaisses `LengthMin`, réduis le nombre de tours ou le diamètre du fil.
- **Hauteur positive** : `Ecart - 10` doit rester strictement positif, sinon l'hélice affiche `height too small!`.
- **Fluidité** : chaque recalcul d'une hélice avec ses deux balayages prend du temps. Le ressort suit donc par à-coups pendant le glissement, et se stabilise une fois le pad arrêté. Augmente `INTERVALLE_MS` si FreeCAD ralentit.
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
| `Error: height too small!` sur `AdditiveHelix` | `Ecart - 10` vaut 0 ou une valeur négative | Utilise la variante protégée de `B1` avec `max(...; 42 mm)` ; vérifie que `Ecart` affiche une valeur positive en mm |
| `Ecart` est négatif | Les deux pads sont inversés dans la formule | Écris `<<Corps002>>...ZMin - <<Corps001>>...ZMax` (haut moins bas) |
| `Ecart` reste figé | La glissière n'est pas sur l'axe Z, ou le mauvais objet est cité | Remplace `Z` par l'axe de la glissière ; cite bien `Corps002` (pad du haut) |
| `'NoneType' object has no attribute 'Placement'` | Le nom dans la macro n'existe pas | Utilise le **nom interne** (colonne `Name`, par exemple `Body002`), pas le label |
| Les spires se touchent | Pas inférieur à 5 mm (diamètre du fil) | Garde `Ecart` ≥ 35 mm avec 5 tours, ou réduis `Turns` |
| Le ressort ne touche plus les pads | Le retrait de 10 mm ne correspond plus aux arcs de raccord | Garde `Height = Ecart - 10` tant que les arcs de raccord font 5 mm de rayon ; sinon adapte le retrait (2 × rayon) |
| La macro ne met à jour qu'une fois | Le minuteur est supprimé en fin de macro | Utilise la version fournie (minuteur stocké dans `__main__`) |
| Rien ne bouge malgré la macro | La macro lit un objet immobile | Vérifie `NOM_OBJET_HAUT = "Body002"` et active `DEBUG = True` pour voir si la position lue change dans la vue Rapport |
| Dépendance circulaire | Le ressort dépend du pad du haut | Ne relie le ressort qu'au pad du bas ou à son propre `Placement` |
 
## Licence
 
Ce projet est distribué sous la [Licence MIT](LICENSE).
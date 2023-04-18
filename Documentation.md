## Bases Adresses Locales
### buildCleInterop
La fonction `buildCleInterop` permet de construire une clé d'interopérabilité à partir des informations d'une adresse.

**Syntaxe :**
```
buildCleInterop({codeCommune, codeVoie, numero, suffixe})
```

**Paramètres :**
- `codeCommune` (String) : Le code INSEE de la commune.
- `codeVoie` (String) : Le code de la voie.
- `numero` (String) : Le numéro de l'adresse.
- `suffixe` (String, optionnel) : Le suffixe du numéro (par exemple, "bis", "ter", etc.).

**Retour :**
La fonction retourne une chaîne de caractères représentant la clé d'interopérabilité sous le format codeCommune_codeVoie_numero_suffixe. Le numéro est complété avec des zéros à gauche pour atteindre une longueur de 5 caractères. Si le suffixe est absent, il n'est pas inclus dans la clé.

**Exemple :**
```
const {buildCleInterop} = require('./lib/bal')

const cleInterop = buildCleInterop({
  codeCommune: '12345',
  codeVoie: 'AB01',
  numero: '12',
  suffixe: 'bis'
})

console.log(cleInterop) // Output: "12345_ab01_00012_bis"
```

## Voies

Le module voies fournit des fonctions pour traiter et comparer les noms de voies. Il se compose de plusieurs sous-modules : `normalize`, `beautify`, `geo-intersect`, `overlap`, `words`, et d'autres fonctions utilitaires. Voici une brève description de ces sous-modules et fonctions :

### normalize
Ce module contient des fonctions pour normaliser les chaînes de caractères en supprimant les accents, en convertissant les mots en minuscules et en phonétisant les mots.

### beautify
Ce module contient une fonction pour améliorer l'apparence des noms de voies en capitalisant les mots appropriés et en ajustant l'espacement.

### geo-intersect
Ce module contient des fonctions pour calculer la distance moyenne entre les intersections de deux ensembles de voies et pour normaliser les suffixes.

### overlap
Ce module contient des fonctions pour déterminer si deux ensembles de mots se chevauchent et pour calculer la distance entre deux mots. 

### words
Ce module contient des fonctions pour extraire les mots significatifs d'une chaîne de caractères, pour remplacer les nombres par leur représentation textuelle, pour supprimer certains mots non significatifs et pour étendre les abréviations.

En plus de ces sous-modules, le module voies contient également des fonctions pour comparer les noms de voies en utilisant différentes méthodes, telles que `compareNomVoieOverlap`, `compareNomVoieFuzzy` et `compareStringFuzzy`. Il fournit également une fonction pour générer des codes de voie pseudo-aléatoires, `createPseudoCodeVoieGenerator`.

## Numéros
Le fichier lib/numeros/index.js contient des fonctions qui facilitent la manipulation des numéros de voie et des suffixes associés, ainsi que la priorisation des types de positions. Voici les principales fonctions et leurs fonctionnalités :

**Fonctions**

### getPositionPriorityByType(type)
Cette fonction prend en paramètre un type de position et renvoie sa priorité selon l'objet POSITION_TYPES_PRIORITY. Si le type n'est pas trouvé, elle renvoie 0.

### extractNumeroSuffixe(numeroComplet)
Cette fonction extrait le numéro et le suffixe d'un numéro complet. Si le numéro complet n'est pas valide, elle génère une erreur. La fonction renvoie un objet contenant le numéro et le suffixe.

### rewriteSuffixes(adresses)
Cette fonction prend en paramètre une liste d'adresses et réécrit les suffixes en utilisant le mapping défini par l'objet MAPPING_SUFFIXE. Les adresses modifiées sont renvoyées.

**Constantes**

### POSITION_TYPES_PRIORITY
Cet objet définit la priorité des différents types de positions :
- `entrée`: 10
- `bâtiment`: 8
- `cage d’escalier`: 7
- `logement`: 6
- `service technique`: 5
- `délivrance postale`: 3
- `parcelle`: 2
- `segment`: 1

### MAPPING_SUFFIXE
Cet objet fournit un mapping pour les suffixes :
- `b`: 'bis'
- `t`: 'ter'
- `q`: 'quater'
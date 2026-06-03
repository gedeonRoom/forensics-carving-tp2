# Rapport Digital Forensics – TP2

## 1. Contexte
Analyse d'un fichier suspect récupéré dans le cadre d'une investigation numérique.
Objectif : extraire des preuves cachées et reconstruire des fichiers supprimés.

## 2. Méthodologie

### Étape 1 : Analyse initiale
```bash
file suspect_file
strings suspect_file | head -n 20
```
**Résultat** : Fichier de type "data", aucune signature connue.
Chaînes lisibles extraites : PASSWORD, IP, SERVER.

### Étape 2 : Analyse avec Binwalk
```bash
binwalk suspect_file3
binwalk -e suspect_file3
```
**Résultat** : Archive ZIP détectée et extraite avec succès.
Fichier caché découvert : `hidden.txt`

### Étape 3 : Data Carving avec Foremost
```bash
foremost -i suspect_file3 -o output_extracted/
```
**Résultat** : Fichiers reconstruits secteur par secteur.

## 3. Fichiers découverts

| Fichier | Type | SHA-256 |
|---------|------|---------|
| hidden.txt | Texte | 7a9418753372d353d3ca26bf48f5ccd097298001b415f4ff862aab821b9c89b5 |

## 4. Hash SHA-256 des preuves

```bash
sha256sum hidden.txt
```

## 5. Conclusion
Investigation complète. Fichiers cachés détectés via Binwalk.
Data carving effectué avec Foremost. Aucun fichier binaire
suspect poussé sur GitHub conformément au .gitignore.

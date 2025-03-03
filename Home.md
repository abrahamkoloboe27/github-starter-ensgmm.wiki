# 🚀 Guide de Contribution

Les étudiants peuvent contribuer au repo en ajoutant leur propre README grâce à ce workflow :

## 📋 Étapes Obligatoires

### 1. Fork du Repo
- Cliquez sur le bouton **Fork** en haut à droite de [cette page](https://github.com/abrahamkoloboe27/github-starter-ensgmm)
- Choisissez votre compte GitHub comme destination

### 2. Clonage Local
```
git clone [https://github.com/[VOTRE_USERNAME]/github-starter-ensgmm.git](https://github.com/%5BVOTRE_USERNAME%5D/github-starter-ensgmm.git)
cd github-starter-ensgmm
```

### 3. Création de Branche
```
git checkout -b ajout-readme-[VOTRE_NOM]
```

### 4. Ajout du README
- Créez un fichier dans `readmes/` avec ce format :
  ```
  readmes/[NOM]_README.md  # Ex: readmes/alice_README.md
  ```
- Utilisez le template minimal :
  ```
  # [Votre Nom] - Mon README GitHub
  
  ## Compétences
  - Liste vos compétences techniques
  
  ## Projets
  - Décrivez vos projets GitHub
  ```

### 5. Commit des Modifications
```
git add readmes/[NOM]_README.md
git commit -m "Ajout README de [VOTRE_NOM]"
```

### 6. Push vers Votre Fork
```
git push origin ajout-readme-[VOTRE_NOM]
```

### 7. Pull Request (PR)
1. Sur GitHub, allez dans l'onglet **Pull Requests** de VOTRE fork
2. Cliquez **New Pull Request**
3. Sélectionnez :
   - Base repo : `abrahamkoloboe27/github-starter-ensgmm` (branch `main`)
   - Head repo : `[VOTRE_USERNAME]/github-starter-ensgmm` (votre branche)
4. Remplissez le formulaire avec :
   - Titre : "Ajout README : [Votre Nom]"
   - Description : Expliquez votre contribution

## ✅ Bonnes Pratiques
- Vérifiez la syntaxe Markdown avec [ce validateur](https://www.webfx.com/tools/markdown-web-validator/)
- Gardez les noms de fichiers **en minuscules sans accents**
- Limitez les README à 500 mots maximum
- Synchronisez votre fork avant de travailler :
  ```
  git remote add upstream https://github.com/abrahamkoloboe27/github-starter-ensgmm.git
  git pull upstream main
  ```

## 🕵️ Processus de Revue
- Votre PR sera vérifiée sous 48h
- Critères d'acceptation :
  - Fichier dans le bon dossier
  - Pas de contenu dupliqué
  - Respect des conventions Markdown
- En cas de modifications demandées :
  ```
  git commit -am "Corrections demandées"
  git push origin [NOM_BRANCHE]
  ```

✨ Les meilleures contributions seront mises en avant dans le repo principal !
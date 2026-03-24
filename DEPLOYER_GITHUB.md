# Déployer sur GitHub Pages en 4 étapes

## Étape 1 : Créer un compte GitHub (si tu n'en as pas)
→ Va sur https://github.com et crée un compte gratuit

## Étape 2 : Créer un nouveau dépôt
1. Va sur https://github.com/new
2. **Repository name** : `qr-scanner`
3. Coche **Public**
4. Clique **Create repository**

## Étape 3 : Uploader les fichiers
1. Sur la page du dépôt, clique **"uploading an existing file"**
2. Glisse-dépose TOUS les fichiers du dossier QRScannerPWA :
   - index.html
   - manifest.json
   - sw.js
   - icon-192.png
   - icon-512.png
3. Clique **Commit changes**

## Étape 4 : Activer GitHub Pages
1. Va dans **Settings** (onglet en haut du dépôt)
2. Dans le menu à gauche, clique **Pages**
3. Sous **Source**, sélectionne **Deploy from a branch**
4. Sous **Branch**, sélectionne **main** puis **/ (root)**
5. Clique **Save**

## Résultat
Après 1-2 minutes, ton app sera accessible sur :

**https://[ton-username].github.io/qr-scanner/**

C'est ce lien que tu ouvres sur le PDA Honeywell !

# QR Scanner PWA - Guide d'utilisation

## Application web pour Honeywell EDA51

---

## Mise en service (2 minutes)

### Option A : Hébergement local simple
1. Copie le dossier **QRScannerPWA** sur un PC du réseau
2. Ouvre un terminal dans le dossier et lance :
   ```
   python -m http.server 8080
   ```
3. Sur le PDA, ouvre Chrome et va sur `http://[IP_DU_PC]:8080`
4. Dans le menu Chrome ⋮ → "Ajouter à l'écran d'accueil"

### Option B : Copier directement sur le PDA
1. Copie le dossier sur le PDA via USB
2. Ouvre le fichier `index.html` avec Chrome

### Option C : Héberger en ligne
1. Dépose les fichiers sur un hébergement web (même gratuit)
2. Accède à l'URL depuis le PDA

---

## Configuration DataWedge (IMPORTANT)

Le scanner laser du EDA51 doit être configuré en mode **Keystroke Output** :

1. **Ouvrir DataWedge** sur le PDA
2. Sélectionner le profil actif (ou en créer un nouveau)
3. Dans **Keystroke Output** :
   - **Enabled** : ✅ Oui
   - **Action key char** : `Enter` (ou `Line feed`)
4. **Désactiver** Intent Output (pas nécessaire pour la PWA)

Ceci fait que quand tu scannes, le code est "tapé" automatiquement dans le champ texte + Enter = validation automatique.

---

## Utilisation

### 1. Importer le fichier Excel
- Onglet **Import** → Cliquer sur **Sélectionner un fichier Excel**
- Choisir le fichier .xlsx sur le PDA
- Sélectionner la **colonne qui contient les QR codes**
- L'aperçu montre les premières valeurs pour vérifier
- Cliquer **Charger les données**

### 2. Scanner les QR codes
- Onglet **Scanner**
- Le champ de saisie est automatiquement actif
- **Appuyer sur le bouton physique** du PDA pour scanner
- Le code est automatiquement lu et validé

### 3. Comprendre les résultats
| Couleur | Signification |
|---------|--------------|
| 🟢 Vert | Code trouvé et enregistré comme scanné |
| 🟠 Orange | Code déjà scanné précédemment (doublon) |
| 🔴 Rouge | Code absent de la liste Excel |

- Les infos complémentaires (nom, catégorie, etc.) s'affichent automatiquement
- Le PDA vibre différemment selon le résultat

### 4. Consulter les résultats
- Onglet **Résultats**
- Filtrer : Tous / Scannés / Restants
- Rechercher un code spécifique

### 5. Exporter
- Onglet **Import** → **Exporter les résultats (.xlsx)**
- Génère un fichier Excel avec statut et horodatage de chaque scan

---

## Fonctionnement hors-ligne

L'application fonctionne **sans internet** une fois chargée la première fois :
- Les données sont sauvegardées localement dans le navigateur
- Si tu fermes et rouvres l'app, tout est conservé
- Le Service Worker met en cache les fichiers nécessaires

---

## FAQ

**Q: Le scan ne fonctionne pas ?**
→ Vérifie que DataWedge est en mode Keystroke avec Enter comme touche de fin.
→ Vérifie que le curseur est bien dans le champ de saisie (fond bleu).

**Q: Je veux recommencer les scans sans recharger le fichier ?**
→ Bouton "Réinitialiser les scans" dans l'onglet Import.

**Q: Le fichier Excel a plusieurs feuilles ?**
→ L'app lit la première feuille du fichier.

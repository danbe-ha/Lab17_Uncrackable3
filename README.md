# LAB 17 — Cracker OWASP Uncrackable Android Level 3

**Auteur :** Ali Benrioui  
**Outils :** apktool · JADX · Ghidra · Android Studio · ADB · Python

---

## Objectifs d'apprentissage
- Décompiler et patcher une APK (smali + Java)
- Analyser une librairie native (`.so`) avec un outil gratuit (Ghidra)
- Contourner l'anti-debug, anti-Frida, anti-root et la vérification d'intégrité
- Déboguer en live avec `gdb` et modifier des registres
- Comprendre un XOR byte par byte et calculer le mot de passe secret
- Tout ça avec uniquement des **outils gratuits** (Android Studio · Ghidra · apktool)

---

## Prérequis

| Outil | Rôle |
|---|---|
| `apktool` | Décompilation / recompilation APK |
| `JADX` | Lecture du bytecode Java |
| `Ghidra` | Analyse de la librairie native `libfoo.so` |
| `Android Studio / ADB` | Déploiement et débogage |
| `Python 3` | Calcul du secret par XOR |
| `apksigner` | Re-signature de l'APK patché |

---


## Méthodologie et étapes de réalisation

---

### Étape 1 — Décompilation de l'APK avec apktool

La première étape consiste à extraire le contenu de l'APK afin d'accéder au bytecode Smali et aux ressources natives.

```bash
apktool d UnCrackable-Level3.apk -o uncrackable3
```

![Décompilation APK avec apktool](LAB/apktool.png)

---

### Étape 2 — Exploration de la structure décompilée

Une fois l'APK extrait, la structure du projet est visualisée dans VS Code.

![Structure du projet dans VS Code](LAB/vscode.png)

Le dossier `uncrackable3` contient :

- `lib/` — librairies natives pour les architectures `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`
- `smali/` — bytecode Dalvik décompilé (packages `android`, `androidx`, `sg`)
- `AndroidManifest.xml` — manifeste de l'application
- `apktool.yml` — métadonnées de décompilation

---

### Étape 3 — Analyse statique de MainActivity (JADX)

L'analyse du code source décompilé via JADX révèle les mécanismes de protection de l'application.

#### 3.1 — Méthode `onCreate` : protections actives

![Analyse de onCreate dans JADX](LAB/oncreate.png)

La méthode `onCreate` implémente une chaîne de protection multi-niveaux :

- **Anti-debugger** : une `AsyncTask` tourne en boucle et appelle `System.exit(0)` si un débogueur est détecté (`Debug.isDebuggerConnected()`)
- **Anti-root / Anti-tampering** : vérification via `RootDetection.checkRoot1/2/3()`, `IntegrityCheck.isDebuggable()`, et la variable `tampered`
- **Clé XOR** : `init(xorkey.getBytes())` — la clé XOR est passée à la couche native dès le démarrage

La méthode `verify()` récupère la saisie utilisateur et la compare via `this.check.check_code(string)`.

#### 3.2 — Méthode `verifyLibs` : vérification d'intégrité CRC

![Méthode verifyLibs dans JADX](LAB/verifilibs.png)

La méthode `verifyLibs()` calcule et compare les checksums CRC32 de chaque librairie native (`libfoo.so`) pour les quatre architectures. Si un écart est détecté, `tampered` est positionné à `31337`, ce qui déclenche un blocage. La même vérification est appliquée au fichier `classes.dex`.

![Chargement de libfoo.so](LAB/libsfoo.png)

---

### Étape 4 — Analyse native avec Ghidra : extraction du secret XOR

La librairie `libfoo.so` est chargée dans Ghidra pour identifier la logique de vérification du secret.

L'analyse de la fonction `FUN_001012c0` révèle un encodage XOR byte par byte. Les données encodées sont stockées en Little-Endian dans le binaire natif.

**Données extraites :**
```
encoded_hex = "1d0811130f1749150d0003195a1d1315080e5a0017081314"
```

**Clé XOR identifiée dans `onCreate` (Java) :**
```
xor_key = "pizzapizzapizzapizzapizz"  # 24 octets
```

---

### Étape 5 — Calcul du secret par script Python

Un script Python reconstruit le mot de passe secret en appliquant le XOR inverse byte par byte.

![Script Python de décodage XOR](LAB/script_python.png)

```python
# Données extraites de FUN_001012c0 (Little-Endian)
encoded_hex = "1d0811130f1749150d0003195a1d1315080e5a0017081314"
encoded_bytes = bytes.fromhex(encoded_hex)

# La clé XOR trouvée dans onCreate (Java)
xor_key = b"pizzapizzapizzapizzapizz"  # 24 octets

# Calcul du secret
secret = bytes(a ^ b for a, b in zip(encoded_bytes, xor_key))

print("----------------------------------------")
print(f"🔑 Clé secrète : {secret.decode()}")
print("----------------------------------------")
```

**Résultat de l'exécution :**

![Résultat du script Python](LAB/python%20secret.png)

```
🔑 Clé secrète : making owasp great again
```

---

### Étape 6 — Patch de l'APK et contournement des protections

Pour bypasser les mécanismes de protection sans Frida, l'APK est patché directement au niveau Smali.

Les modifications apportées au bytecode Smali ciblent :

1. **Neutralisation de `verifyLibs()`** — retour immédiat pour éviter la vérification CRC
2. **Neutralisation de l'anti-debugger** — suppression de la boucle de détection
3. **Neutralisation du check root/tampering** — court-circuit des conditions de blocage

Après modification des fichiers Smali, l'APK est recompilé et re-signé :

```bash
# Recompilation
apktool b uncrackable3 -o patched.apk

# Re-signature avec le keystore debug Android
apksigner sign --ks "%USERPROFILE%\.android\debug.keystore" patched.apk

# Désinstallation de l'ancienne version et installation du patch
adb uninstall owasp.mstg.uncrackable3
adb install -r patched.apk
```

![Signature et installation de l'APK patché](LAB/apksign_install.png)

L'APK patché est installé avec succès sur l'appareil après désinstallation de l'original.

---

### Étape 7 — Validation du secret sur l'application patchée

L'application patchée est lancée sur l'émulateur. Le champ de saisie du secret est accessible sans déclenchement des protections.

![Interface de l'application patchée](LAB/patched_uncrackable.png)

Le secret calculé `making owasp great again` est saisi dans le champ "Enter the Secret String".

![Validation réussie — Success!](LAB/validation.png)

La boîte de dialogue affiche **"Success! — This is the correct secret."**, confirmant la résolution complète du challenge.

---

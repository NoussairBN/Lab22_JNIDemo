# Lab 22 : Développement Android avec JNI (Java Native Interface)

Application Android démontrant la communication bidirectionnelle entre du code managé (Java) et du code natif (C++) en utilisant le **NDK (Native Development Kit)** et **CMake**.

## Aperçu du Résultat
*(Ajoute ta capture d'écran ici en la glissant-déposant directement dans l'éditeur GitHub)*

## Objectifs atteints
- **Configuration manuelle du NDK :** Intégration de CMake via le fichier `build.gradle` depuis un projet `Empty Views Activity`.
- **Passage de types simples :** Envoi et retour d'entiers (calcul de factoriel avec gestion d'overflow).
- **Manipulation de chaînes (Strings) :** Utilisation de `GetStringUTFChars` pour inverser une chaîne de caractères côté natif.
- **Manipulation de tableaux (Arrays) :** Utilisation de `GetIntArrayElements` pour traiter un tableau d'entiers envoyé depuis Java et calculer sa somme.
- **Journalisation native :** Utilisation de la librairie `<android/log.h>` pour envoyer des logs directement depuis le C++ vers le Logcat d'Android Studio.

## Architecture technique
- **Frontend / Logique métier :** Java (Android SDK)
- **Logique intensive / bas niveau :** C++11
- **Moteur de production natif :** CMake (`CMakeLists.txt`)

## Remarques sur le JNI
Ce laboratoire illustre les bonnes pratiques JNI recommandées par Android :
1. Limiter les allers-retours entre Java et C++ pour des raisons de performance.
2. Libérer systématiquement la mémoire via les méthodes `Release...` (ex: `ReleaseStringUTFChars` et `ReleaseIntArrayElements`) pour éviter les fuites de mémoire.
3. Sécuriser les pointeurs nuls côté natif avant de commencer tout traitement lourd.

<img width="367" height="733" alt="image" src="https://github.com/user-attachments/assets/031b50b0-ebff-445d-9d63-4bd6c0945e11" />

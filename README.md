# LAB-18-FireStorm-R-solution-d-taill-e-tape-par-tape
#  Firestorm CTF Writeup – Reverse Engineering & Firebase Exploitation

##  Description

Ce projet documente l’analyse complète de l’application Android **Firestorm**, dans le cadre d’un challenge CTF.

Objectifs :
- Reverse engineering de l’application
- Extraction d’un mot de passe dynamique
- Exploitation d’une authentification Firebase
- Récupération du flag final

---

##  Outils utilisés

- 🛠️ Frida
- 🛠️ ADB
- 🛠️ Ghidra
- 🛠️ Python (Pyrebase)
- 🛠️ Android Studio Emulator

---

##  Étape 1 – Analyse statique

Analyse du fichier `AndroidManifest.xml` :

<img width="821" height="358" alt="image" src="https://github.com/user-attachments/assets/1c8d44a3-cc7f-43b7-8738-1bf57101ad83" />

# Analyse des attributs
android:name="com.pwnsec.firestorm.MainActivity" :
C'est le chemin complet (package + nom de classe) vers le fichier Java ou Kotlin qui contient le code de l'activité. Ici, l'application s'appelle visiblement Firestorm développée par pwnsec.

## Étape 2 – Reverse Engineering (JADX /FRIDA):

Analyse de la méthode Password() :

<img width="726" height="372" alt="image" src="https://github.com/user-attachments/assets/9fffa3ff-0fde-4fab-a017-947862af548c" />

Cette fonction construit le mot de passe en combinant plusieurs chaînes statiques stockées dans le fichier res/values/strings.xml et une partie générée dynamiquement par une fonction native (generateRandomStrings) présente dans la librairie partagée libfirestorm.so.
La fonction Password() existe dans le code, mais elle n’est appelée dans aucune autre partie de l’application (ni dans onCreate, ni dans les listeners de boutons, ni ailleurs). C’est le point clé du challenge : la logique de génération du mot de passe est présente mais inactive par défaut.
Dans le fichier strings.xml, tu trouveras également :
L’email Firebase : TK757567@pwnsec.xyz
La configuration Firebase (apiKey, databaseURL, etc.)

<img width="1106" height="268" alt="image" src="https://github.com/user-attachments/assets/b9f34aac-3eba-497c-b05b-2532e5e37d53" />

## Étape 3 – Setup Frida:

Frida deja installer dans ma machine 

<img width="502" height="120" alt="image" src="https://github.com/user-attachments/assets/d1600e9c-c07d-4792-9f42-9e573c36a359" />

Lancer Frida en mode background:

<img width="791" height="158" alt="image" src="https://github.com/user-attachments/assets/c261c4d5-7bd7-4427-a90a-42b44c1089ff" />

## Étape 4 – Script Frida:

fichier frida_firestorm.js:
Le script affichera le mot de passe généré.

<img width="896" height="485" alt="image" src="https://github.com/user-attachments/assets/8216fbe6-1c30-4588-b1d2-1594f241b4d2" />

<img width="1387" height="423" alt="image" src="https://github.com/user-attachments/assets/484bcbc0-ee00-4f25-bc0f-8c89f9b4dbe9" />

Résultat obtenu : C7_dotpsC7t7f_._In_i.IdttpaofoaIIdIdnndIfC

## Étape 5 – Exploitation Firebase:

Script Python :

<img width="846" height="597" alt="image" src="https://github.com/user-attachments/assets/26de0487-57cf-46f1-92bf-777ab625bde8" />

Flag final:

<img width="1442" height="240" alt="image" src="https://github.com/user-attachments/assets/d4728d39-c064-4ee9-b9f7-580de23ac9f8" />




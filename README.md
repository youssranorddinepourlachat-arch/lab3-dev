# 📱 Lab 3 — Navigation entre Activités (Intent explicite)

Analyste : Youssra Norddine
---

## 🎯 Objectif

Créer une application Android composée de **deux écrans** interconnectés :

| Écran | Rôle |
|---|---|
| `MainActivity` | Formulaire de saisie (Nom, Email, Téléphone, Adresse, Ville) |
| `Screen2Activity` | Récapitulatif des données saisies |

La navigation entre les deux écrans utilise un **Intent explicite** avec passage de données via `putExtra` / `getStringExtra`.

---




---

## 🧠 Compétences mobilisées

- Layouts XML (`LinearLayout`, `EditText`, `Spinner`, `Button`, `TextView`)
- **Intent explicite** pour naviguer entre activités
- `putExtra()` / `getStringExtra()` pour transmettre des données
- `finish()` pour revenir à l'écran précédent
- Validation de formulaire avec `setError()` et `Patterns.EMAIL_ADDRESS`
- `onResume()` pour réinitialiser l'état d'une activité

---

## 📁 Structure du projet



```
Lab3/
├── app/
│   ├── manifests/
│   │   └── AndroidManifest.xml
│   ├── java/com/example/lab3/
│   │   ├── MainActivity.java
│   │   └── Screen2Activity.java
│   └── res/
│       └── layout/
│           ├── activity_main.xml
│           └── activity_screen2.xml
```

---

---

## 🔄 Flux de navigation

```
[MainActivity]
     │
     │  Saisie des informations
     │  Vérification des champs vides → setError()
     │  Vérification de l'email → Patterns.EMAIL_ADDRESS
     │  Si tout est valide → startActivity(intent)
     │
     ▼
[Screen2Activity]
     │  Affiche le récapitulatif des données
     │  bouton Retour → finish()
     │
     ▼
[MainActivity]  ←  onResume() : remise à zéro du formulaire
```

---

## ✅ Fonctionnalités

### 1. Formulaire (`MainActivity`)

- **5 champs** : Nom & Prénom, Email, Téléphone, Adresse, Ville (Spinner)
- **Validation des champs obligatoires** : affichage d'un message d'erreur intégré avec `setError()`
- **Contrôle de l'email** : vérification du format grâce à `Patterns.EMAIL_ADDRESS`
- **Envoi des données** : transfert de toutes les informations vers `Screen2Activity` via l'`Intent`

### 2. Récapitulatif (`Screen2Activity`)

- Affichage des 5 données reçues avec `getStringExtra()`
- **Bouton Retour** : utilisation de `finish()` pour revenir à l'écran précédent

### 3. Réinitialisation automatique

- Dans `MainActivity`, `onResume()` réinitialise les champs et remet le Spinner à son état initial à chaque retour sur l'écran

---
## 📌 Concepts Android — Tableau récapitulatif

| Concept | Classe / Méthode | Rôle |
|---|---|---|
| Navigation | `Intent` explicite | Passer d'une activité à l'autre |
| Passage de données | `putExtra()` | Envoyer des données avec l'intent |
| Récupération | `getStringExtra()` | Lire les données reçues |
| Retour | `finish()` | Fermer l'activité courante |
| Validation | `setError()` | Afficher une erreur inline sur un champ |
| Validation email | `Patterns.EMAIL_ADDRESS` | Vérifier le format d'un email |
| Cycle de vie | `onResume()` | Exécuter du code au retour sur l'activité |

---

## ▶️ Lancer le projet

1. Ouvrir le projet dans **Android Studio**
2. Démarrer un émulateur ou brancher un appareil Android
3. Cliquer sur **Run ▶** (`Shift + F10`)
4. Remplir le formulaire sur le premier écran
5. Appuyer sur **Envoyer** pour accéder à l'écran récapitulatif
6. Revenir en arrière avec **Retour** : le formulaire se réinitialise automatiquement

---

## 👨‍💻 Auteur

> Projet réalisé dans le cadre du cours de **Développement Mobile Android**
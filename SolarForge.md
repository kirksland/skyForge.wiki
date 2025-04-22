## 🌞 SolarForge

**SolarForge** est un pipeline Solaris interne conçu pour simplifier la production multi-shots, structurer les layers USD par département, gérer les versions, et organiser efficacement le travail en équipe.

Il repose sur cinq nœuds principaux :

---

### 🔧 `forge_base`
Configure les paramètres globaux du projet :
- sélection du département actif (layout, lighting, surfacing, etc.),
- définition des options générales de rendu,
- point d'entrée pour initialiser le contexte de travail.

---

### 🎯 `forge_context`
Définit le contexte de travail :
- sélectionne l’asset, l’assemblage ou le shot en cours,
- indique si l’on travaille sur un modèle individuel ou une composition plus large,
- permet d’importer les assets existants déjà liés à ce contexte.

---

### 📤 `forge_output`
Spécifie la nature de la sortie USD :
- export de fichiers USD (assets, layers, shots…),
- configuration d’un rendu (karma, redshift, etc.),
- définition des layers à publier.

---

### 📦 `forge_collect`
Centralise tous les outputs générés :
- visualise les exports créés depuis les nœuds `forge_output`,
- sert de point de regroupement avant traitement final.

---

### 🚀 `forge_submit`
Gère la publication et les exports par batch :
- sélectionne les contextes à exporter (assets, shots, etc.),
- configure les batchs de rendu, avec possibilité de cloner certaines tâches pour les paralléliser.


![Capture d'écran 2025-04-22 142115](https://github.com/user-attachments/assets/e2b1377e-d0a5-4d55-8e78-56ca077bb00d)
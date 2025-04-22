## 🔧 forge_base

**Description :**
Configure les paramètres globaux du projet. Cet outil permet de sélectionner le département actif, de définir les options générales de rendu, et de servir de point d'entrée pour initialiser le contexte de travail.

---

### Paramètres :

#### 1. **Reload Project**
- **Description :** Recharge le projet actuel. Ce paramètre est essentiel pour s'assurer que toutes les modifications récentes sont prises en compte.
- **Valeur par défaut :** `$JOB`

#### 2. **Département**
- **Description :** Sélectionne le département actif, tel que le modélisation, le lookdev, le layout, l'animation, etc. Ce paramètre permet de configurer l'environnement de travail en fonction des besoins spécifiques de chaque département.
- **Valeurs possibles :** Modélisation, Lookdev, Layout, Animation, etc.

#### 3. **Render Settings**
- **Description :** Définit les paramètres de rendu à partir d'un fichier de configuration `karmarenderSetup`. Ce paramètre permet de configurer rapidement les options de rendu pour le projet.

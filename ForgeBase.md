## 🔧 forge_base

**Description :**
Configure les paramètres globaux du projet. Cet outil permet de sélectionner le département actif, de définir les options générales de rendu, et de servir de point d'entrée pour initialiser le contexte de travail.

---

### Paramètres :

#### 1. **Reload Project**
- **Description :** Recharge le projet actuel. Ce paramètre est essentiel pour s'assurer que toutes les modifications récentes sont prises en compte.
- **Valeur par défaut :** `$JOB`
- **Exemple d'utilisation :** Utilisez ce paramètre après avoir modifié des fichiers de configuration ou des assets pour vous assurer que le projet est à jour.

#### 2. **Département**
- **Description :** Sélectionne le département actif, tel que le modélisation, le lookdev, le layout, l'animation, etc. Ce paramètre permet de configurer l'environnement de travail en fonction des besoins spécifiques de chaque département.
- **Valeurs possibles :** Modélisation, Lookdev, Layout, Animation, etc.
- **Exemple d'utilisation :** Changez ce paramètre pour passer d'un département à un autre, par exemple, pour configurer l'interface utilisateur et les outils spécifiques au département de modélisation.

#### 3. **Render Settings**
- **Description :** Définit les paramètres de rendu à partir d'un fichier de configuration `karmarenderSetup`. Ce paramètre permet de configurer rapidement les options de rendu pour le projet.
- **Valeur par défaut :** Aucune (doit être définie par l'utilisateur)
- **Exemple d'utilisation :** Utilisez ce paramètre pour charger un ensemble de paramètres de rendu prédéfinis, par exemple, pour des rendus de haute qualité ou des prévisualisations rapides.

---

### Exemple d'utilisation :
Pour initialiser le contexte de travail pour le département de modélisation et charger les paramètres de rendu appropriés, configurez les paramètres comme suit :
- **Département :** Modélisation
- **Render Settings :** Chemin vers le fichier `karmarenderSetup` pour la modélisation

Ensuite, utilisez le paramètre **Reload Project** pour recharger le projet et appliquer les modifications.

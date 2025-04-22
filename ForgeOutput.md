## 📤 forge_output

**Description :**
Spécifie la nature de la sortie USD. Cet outil permet d'exporter des fichiers USD (assets, layers, shots, etc.), de configurer un rendu (Karma, Redshift, etc.), et de définir les layers à publier.

---

### Paramètres :

#### 1. **Export Type**
- **Description :** Détermine le type de sortie, soit un rendu, soit un fichier USD. Ce paramètre est essentiel pour spécifier si vous souhaitez générer des fichiers USD ou configurer des rendus.
- **Valeurs possibles :** Rendu, USD
- **Exemple d'utilisation :** Sélectionnez "USD" pour exporter des fichiers USD, ou "Rendu" pour configurer les paramètres de rendu.

#### 2. **Overwrite Output**
- **Description :** Spécifie le nom de la sortie. Ce paramètre permet de définir un nom personnalisé pour la sortie, ce qui est utile pour organiser et identifier facilement les fichiers générés.
- **Valeur par défaut :** `$OS`
- **Exemple d'utilisation :** Définissez ce paramètre sur "FinalRender" pour nommer la sortie "FinalRender", facilitant ainsi son identification parmi d'autres fichiers.

#### 3. **Render Overwrite**
- **Description :** Modifie les paramètres de rendu. Ce paramètre permet d'ajuster les configurations spécifiques au rendu, telles que la qualité, la résolution, et d'autres options de rendu.
- **Valeurs possibles :** Paramètres spécifiques au rendu (par exemple, qualité, résolution, etc.)
- **Exemple d'utilisation :** Utilisez ce paramètre pour augmenter la résolution du rendu ou ajuster les paramètres de qualité en fonction des besoins du projet.

---

### Exemple d'utilisation :
Pour configurer la sortie d'un rendu avec des paramètres spécifiques, configurez les paramètres comme suit :
- **Export Type :** Rendu
- **Overwrite Output :** FinalRender
- **Render Overwrite :** Ajustez les paramètres de qualité et de résolution selon vos besoins

Cela permettra de configurer un rendu nommé "FinalRender" avec les paramètres de rendu spécifiés.

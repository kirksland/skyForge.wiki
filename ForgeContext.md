## 🔧 forge_context

**Description :**
Définit le contexte de travail. Cet outil permet de sélectionner l’asset, l’assemblage ou le shot en cours, d'indiquer si l’on travaille sur un modèle individuel ou une composition plus large, et d'importer les assets existants déjà liés à ce contexte.

---

### Paramètres :

#### 1. **Select Context**
- **Description :** Sélectionne ou crée un contexte (asset ou rendu). Ce paramètre est crucial pour définir l'environnement de travail spécifique à un asset ou à un rendu particulier.
- **Valeurs possibles :** Asset, Rendu
- **Exemple d'utilisation :** Utilisez ce paramètre pour basculer entre différents contextes de travail, par exemple, pour passer d'un asset à un rendu spécifique.

#### 2. **Toggle Thumbnail**
- **Description :** Affiche ou crée une vignette à côté du nœud. Ce paramètre permet de visualiser rapidement une représentation de l'asset ou du rendu sélectionné.
- **Valeurs possibles :** Activé, Désactivé
- **Exemple d'utilisation :** Activez ce paramètre pour afficher une vignette à côté du nœud, ce qui peut être utile pour identifier rapidement l'asset ou le rendu en cours.

#### 3. **Version**
- **Description :** Indique la version de l'asset. Ce paramètre permet de gérer différentes versions d'un même asset, facilitant ainsi le suivi des modifications et des mises à jour.
- **Valeurs possibles :** Numéro de version (par exemple, 1.0, 1.1, 2.0, etc.)
- **Exemple d'utilisation :** Utilisez ce paramètre pour sélectionner une version spécifique de l'asset, par exemple, pour revenir à une version antérieure ou pour tester une nouvelle version.

#### 4. **Layer Break**
- **Description :** Détermine si vous souhaitez récupérer les assets USD des parents. Ce paramètre permet de contrôler l'importation des assets liés, ce qui peut être utile pour gérer les dépendances entre les assets.
- **Valeurs possibles :** Oui, Non
- **Exemple d'utilisation :** Activez ce paramètre pour importer automatiquement les assets USD des parents, ce qui peut être nécessaire pour des compositions complexes.

---

### Exemple d'utilisation :
Pour configurer le contexte de travail pour un asset spécifique et afficher sa vignette, configurez les paramètres comme suit :
- **Select Context :** Asset
- **Toggle Thumbnail :** Activé
- **Version :** 1.2
- **Layer Break :** Oui

Cela permettra de sélectionner l'asset, d'afficher sa vignette, de choisir la version 1.2, et d'importer les assets USD des parents.

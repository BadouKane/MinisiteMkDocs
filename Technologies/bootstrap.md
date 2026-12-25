# Bootstrap
Après avoir compris l'intérêt des Media Queries pour créer des designs adaptatifs, il devient évident que coder chaque variation d'écran à la main peut s'avérer long et fastidieux. C'est ici qu'interviennent les frameworks CSS comme **Bootstrap**.

---

##  Présentation  
### Qu'est-ce que Bootstrap ?  
Initialement développé par des ingénieurs de Twitter (Mark Otto et Jacob Thornton) et publié en open source en 2011, **Bootstrap** est aujourd'hui le framework HTML, CSS et JavaScript le plus populaire au monde pour le développement de sites web *responsive* et orientés "mobile-first". 
Il s'agit d'une immense boîte à outils contenant des feuilles de style pré-codées et des scripts prêts à l'emploi. Au lieu de réinventer la roue pour chaque projet, le concepteur assemble des briques logicielles existantes en appliquant simplement des classes CSS prédéfinies sur ses balises HTML.  

---

## Fonctionnement  
Le cœur de la mise en page avec Bootstrap repose sur son système de **grille responsive** et l'imbrication de trois éléments fondamentaux.  

### La grille responsive (Grid System)  
La grille de Bootstrap divise horizontalement l'espace de la page en **12 colonnes virtuelles**. Elle s'appuie sur le modèle Flexbox du CSS et utilise des points de rupture (*breakpoints*) prédéfinis (fondés sur les Media Queries) pour réorganiser les éléments selon la taille du terminal (`sm`, `md`, `lg`, `xl`, `xxl`).
Pour structurer une page, il faut impérativement respecter l'arborescence suivante : 
`Container` ➔ `Row` ➔ `Column`.
* **Containers (Conteneurs) :** C'est la brique de base. Le conteneur encadre le contenu et définit les marges globales. On utilise `.container` pour une largeur fixe qui s'adapte par paliers, ou `.container-fluid` pour un affichage qui occupe 100% de la largeur de l'écran.
* **Rows (Lignes) :** Les lignes (classe `.row`) agissent comme des réceptacles pour les colonnes. Elles permettent de regrouper les éléments horizontalement et s'assurent que le comportement d'alignement est correct.
* **Columns (Colonnes) :** Les colonnes (classes de type `.col-*`) sont les seuls éléments qui peuvent contenir directement du texte, des images ou des cartes pédagogiques. On spécifie le nombre de colonnes virtuelles (sur 12) que l'élément doit occuper.  
```html
<div class="container">
    <div class="row">
        <div class="col-md-8">
            <h3>Contenu Principal du Cours</h3>
        </div>
        <div class="col-md-4">
            <h3>Ressources complémentaires</h3>
        </div>
    </div>
</div> 
```
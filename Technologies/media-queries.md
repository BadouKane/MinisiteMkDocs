# Media Queries
Les **Media Queries** constituent une brique technologique fondamentale du CSS3. Elles permettent d'adapter le style d'un site web aux caractéristiques de l'appareil sur lequel il est affiché, jetant ainsi les bases du *responsive web design*.

---

## Définition
Introduites avec les spécifications de CSS3, les Media Queries permettent d'appliquer des règles CSS conditionnelles. Au lieu de concevoir un site figé pour une seule taille d'écran, le développeur ou l'ingénieur pédagogique peut définir des variations de mise en page selon des critères précis comme la largeur de l'écran, son orientation (portrait/paysage) ou encore sa résolution.


---
##  Fonctionnement
Le fonctionnement repose sur un mécanisme de **détection dynamique**. 
Lorsque le navigateur charge la page web, il interroge l'appareil pour obtenir ses caractéristiques matérielles (*médium*). Si les conditions définies par la Media Query sont remplies, le navigateur applique les règles CSS associées. Si les conditions ne sont pas remplies, ces règles spécifiques sont ignorées.
Ce processus est entièrement géré côté client, ce qui garantit une excellente fluidité sans nécessiter de rechargement de la page lorsque l'utilisateur bascule, par exemple, son smartphone du mode portrait au mode paysage.

---

## Syntaxe

La syntaxe d'une Media Query se compose généralement d'un **type de média**, d'une **condition** et d'un **bloc de règles CSS**.  
```css
@media type_de_media and (condition) {
    /* Règles CSS à appliquer si la condition est vraie */
    selector {
        property: value;
    }
}
```
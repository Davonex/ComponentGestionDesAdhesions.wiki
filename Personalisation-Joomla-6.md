---
title : Joomla Conf
page_type : article
---

# extension Auth cookies

[System - n3t Cookie Consent](https://n3t-cookie-consent.readthedocs.io/en/latest/settings/setup/)

# Menu et Sous menu 

Faire apparaitre les sous menu : [offcanvas-metismenu.php](https://gist.github.com/drmenzelit/152a1954d73bcbe126194965e43c97f4)  
* Ajouter dans le template:  
  <img width="362" height="129" alt="image" src="https://github.com/user-attachments/assets/4eb4b0f0-c66d-4cac-a61b-3bc5ee27c9f9" />  
* Aller dans _Contenue_->_Modules (Site)_ et choisir le menu (```Main Menu``` dans notre cas)
* Dans Advanced, choisisez le template canvas-submenu:  
  <img width="674" height="396" alt="image" src="https://github.com/user-attachments/assets/216e8f09-4699-4a85-b72e-8ce4790feee9" />

* Le menu apparait ainsi maintenant  
  <img width="363" height="109" alt="image" src="https://github.com/user-attachments/assets/cdb6312d-9ec0-4f51-a058-6b6d2e5c5bb8" />



# Carousel

## module 

* telecharger  sur Template Plazza : [Carousel Banner](https://templateplazza.com/joomla-extensions/carousel-banner).

## Creation 

1. Dans Bannières
    * Creer une nouvelle Catégorie ex:```Carousel```
    * Creer chaque image du Bannières

2. Dans Contenu->Modules (Site) et  Modifier **Carousel Banner**
    * Module->**Categorie** -> Carousel 
    * Module->**Positions** -> Banner (NCB template)
    * Module->**Statut** -> Publier

    * Assignation de menus->**Assignation de modules** -> Uniquement les liens sélectionnées
    * Assignation de menus->**Sélection du menu**-> Home  (Ou plus).

 
# Loggin Modal

Suivre la doc de Web-eau : [Modal login ](https://web-eau.net/en/development/joomla-overrides/modal-login)
et ajouter 2 fichiers dans le template  
1. **/html/mod_login/modal-content_logout.php**
```PHP
<?php

defined('_JEXEC') or die;
```
2. **/html/mod_login/modal-opener_logout.php**
```PHP
<?php

defined('_JEXEC') or die;
```

Car: il faut ajouter les layouts *_logout manquants dans l'override : Joomla 5 les cherche quand l’utilisateur est connecté, sinon il retombe sur [default.php](d’où le formulaire en bas de page).


# Article

## Customizing the Blog View layout

Beyond the classical Options available in Joomla for the Blog View, Cassiopeia has some handy Classes that can be set in the Menu Item (of type Blog View) > Blog Layout tab > Article Class option:

boxed
image-right
image-left
image-alternate (in combination with image-right or image-left)
image-bottom

For more information, see https://issues.joomla.org/tracker/joomla-cms/18319

Other Classes are also available in Cassiopeia which allow for example to have a “Masonry” Layout:

columns-2
columns-3
columns-4
masonry-2
masonry-3
masonry-4
See an example of masonry-3 on https://cassiopeia.joomla.com/sample-layouts/mansory-layout

I am not too sure about the use of columns-X because there is now an Option #Columns (which was not there initially in the first drafts of J4)

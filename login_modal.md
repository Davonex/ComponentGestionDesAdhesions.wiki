# Joomla 6.1.2 - Modal Login Override (Adaptation Web-Eau)

> **⚠️ Work in Progress** - Adaptation de la surcharge Web-Eau pour Joomla 6.1.2

---

## 📁 Structure des fichiers

```
/templates/YOUR_TEMPLATE/html/
├── com_users/
│   └── login/
│       ├── default.php          # Template principal
│       ├── default_login.php    # Formulaire de connexion
│       └── default_logout.php   # Bouton de déconnexion
├── layouts/
│   └── modal_login.php          # Layout pour le modal
└── css/
    └── modal-login.css          # Styles CSS
```

---

## 🔧 Fichiers adaptés pour Joomla 6.1.2

### 1. `/templates/YOUR_TEMPLATE/html/com_users/login/default.php`

```php
<?php
/**
 * @package     Joomla.Site
 * @subpackage  com_users
 *
 * @copyright   Copyright (C) 2005 - 2024 Open Source Matters, Inc. All rights reserved.
 * @license     GNU General Public License version 2 or later; see LICENSE.txt
 */

defined('_JEXEC') or die;

use Joomla\CMS\Factory;
use Joomla\CMS\Language\Text;
use Joomla\CMS\Router\Route;
use Joomla\CMS\Uri\Uri;

$app = Factory::getApplication();
$user = Factory::getUser();
$input = $app->getInput();

// Check if modal is requested
$modal = $input->getBool('modal', false);

// Redirect if already logged in
if ($user->get('id'))
{
    $app->redirect(Route::_('index.php?option=com_users&view=profile', false));
}

// Load modal layout if requested
if ($modal)
{
    echo $this->loadTemplate('modal');
    return;
}

// Default layout
echo $this->loadTemplate('login');
```

---

### 2. `/templates/YOUR_TEMPLATE/html/com_users/login/default_login.php`

```php
<?php
/**
 * @package     Joomla.Site
 * @subpackage  com_users
 *
 * @copyright   Copyright (C) 2005 - 2024 Open Source Matters, Inc. All rights reserved.
 * @license     GNU General Public License version 2 or later; see LICENSE.txt
 */

defined('_JEXEC') or die;

use Joomla\CMS\Factory;
use Joomla\CMS\Language\Text;
use Joomla\CMS\Router\Route;
use Joomla\CMS\Uri\Uri;

$app = Factory::getApplication();
$user = Factory::getUser();
$input = $app->getInput();

// Get return URL
$return = $input->getBase64('return', '');
$return = base64_decode($return);

// Check if modal
$modal = $input->getBool('modal', false);

// Add modal class if needed
$modalClass = $modal ? ' modal' : '';

// Form action URL
$action = Route::_('index.php?option=com_users&view=login&task=user.login' . ($return ? '&return=' . urlencode(base64_encode($return)) : ''));

// Load WebAssetManager for Joomla 6
$wa = $app->getDocument()->getWebAssetManager();
$wa->useScript('com_users.login-modal');
$wa->useStyle('com_users.login-modal');
```

---

### 3. `/templates/YOUR_TEMPLATE/html/com_users/login/default_logout.php`

```php
<?php
/**
 * @package     Joomla.Site
 * @subpackage  com_users
 *
 * @copyright   Copyright (C) 2005 - 2024 Open Source Matters, Inc. All rights reserved.
 * @license     GNU General Public License version 2 or later; see LICENSE.txt
 */

defined('_JEXEC') or die;

use Joomla\CMS\Factory;
use Joomla\CMS\Language\Text;
use Joomla\CMS\Router\Route;

$user = Factory::getUser();
$app = Factory::getApplication();

// Logout URL
$logoutUrl = Route::_('index.php?option=com_users&task=user.logout&' . $app->getFormToken() . '=1');

// Check if modal
$input = $app->getInput();
$modal = $input->getBool('modal', false);

// Add modal class if needed
$modalClass = $modal ? ' modal' : '';
```

---

### 4. `/templates/YOUR_TEMPLATE/html/layouts/modal_login.php`

```php
<?php
/**
 * @package     Joomla.Site
 * @subpackage  com_users
 *
 * @copyright   Copyright (C) 2005 - 2024 Open Source Matters, Inc. All rights reserved.
 * @license     GNU General Public License version 2 or later; see LICENSE.txt
 */

defined('_JEXEC') or die;

use Joomla\CMS\Factory;
use Joomla\CMS\Language\Text;
use Joomla\CMS\Router\Route;

$app = Factory::getApplication();
$user = Factory::getUser();
$input = $app->getInput();

// Get return URL
$return = $input->getBase64('return', '');
$return = base64_decode($return);

// Modal ID
$modalId = 'loginModal-' . uniqid();

// Form action URL
$action = Route::_('index.php?option=com_users&view=login&task=user.login&modal=1' . ($return ? '&return=' . urlencode(base64_encode($return)) : ''));

// Load WebAssetManager for Joomla 6
$wa = $app->getDocument()->getWebAssetManager();
$wa->useScript('com_users.login-modal');
$wa->useStyle('com_users.login-modal');

// Modal HTML
echo '<div class="modal fade" id="' . $modalId . '" tabindex="-1" aria-labelledby="' . $modalId . '-label" aria-hidden="true">';
echo '  <div class="modal-dialog modal-dialog-centered">';
echo '    <div class="modal-content">';
echo '      <div class="modal-header">';
echo '        <h5 class="modal-title" id="' . $modalId . '-label">' . Text::_('COM_USERS_LOGIN') . '</h5>';
echo '        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="' . Text::_('JLIB_HTML_BEHAVIOR_CLOSE') . '"></button>';
echo '      </div>';
echo '      <div class="modal-body">';

// Include login form
include __DIR__ . '/../com_users/login/default_login.php';

echo '      </div>';
echo '    </div>';
echo '  </div>';
echo '</div>';

// Trigger modal
echo '<script>';
echo 'document.addEventListener("DOMContentLoaded", function() {';
echo '  const modal = new bootstrap.Modal(document.getElementById("' . $modalId . '"));';
echo '  modal.show();';
echo '});';
echo '</script>';
```

---

### 5. `/templates/YOUR_TEMPLATE/html/css/modal-login.css`

```css
/* Modal Login Styles for Joomla 6 */

/* Modal Container */
.modal-dialog.modal-dialog-centered {
    max-width: 400px;
    margin: 1.75rem auto;
}

/* Modal Content */
.modal-content {
    border-radius: 0.5rem;
    box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15);
}

/* Modal Header */
.modal-header {
    border-bottom: 1px solid #dee2e6;
    padding: 1rem 1.5rem;
}

.modal-title {
    font-weight: 600;
    color: #333;
}

/* Modal Body */
.modal-body {
    padding: 1.5rem;
}

/* Form Styles */
.modal-body .form-control {
    margin-bottom: 1rem;
    padding: 0.5rem 0.75rem;
    border: 1px solid #ced4da;
    border-radius: 0.25rem;
}

.modal-body .form-control:focus {
    border-color: #80bdff;
    box-shadow: 0 0 0 0.2rem rgba(0, 123, 255, 0.25);
}

.modal-body .btn {
    padding: 0.5rem 1rem;
    border-radius: 0.25rem;
}

.modal-body .btn-primary {
    background-color: #007bff;
    border-color: #007bff;
}

.modal-body .btn-primary:hover {
    background-color: #0069d9;
    border-color: #0062cc;
}

/* Remember Me */
.modal-body .form-check {
    margin-bottom: 1rem;
}

/* Forgot Password */
.modal-body .text-end {
    margin-top: 1rem;
}

/* Close Button */
.btn-close {
    box-shadow: none;
    opacity: 0.7;
}

.btn-close:hover {
    opacity: 1;
}

/* Responsive */
@media (max-width: 576px) {
    .modal-dialog.modal-dialog-centered {
        margin: 0.5rem;
    }
    
    .modal-content {
        border-radius: 0.25rem;
    }
}
```

---

## 📦 Installation

### Prérequis

- Joomla 6.1.2
- Template personnalisé (ex: `YOUR_TEMPLATE`)
- Accès FTP ou gestionnaire de fichiers

---

### Étapes d'installation

#### 1. **Créer la structure de dossiers**

```bash
mkdir -p /templates/YOUR_TEMPLATE/html/com_users/login
mkdir -p /templates/YOUR_TEMPLATE/html/layouts
mkdir -p /templates/YOUR_TEMPLATE/html/css
```

#### 2. **Copier les fichiers adaptés**

- Copiez les fichiers ci-dessus dans les dossiers correspondants
- Remplacez `YOUR_TEMPLATE` par le nom de votre template

#### 3. **Créer les assets Web (Joomla 6)**

Créez un fichier JavaScript pour gérer le modal :

**Fichier :** `/media/system/js/com_users.login-modal.js`

```javascript
// JavaScript pour le modal de connexion
(function() {
    'use strict';

    document.addEventListener('DOMContentLoaded', function() {
        // Initialisation des modals
        const modalElements = document.querySelectorAll('.modal');
        modalElements.forEach(function(modal) {
            new bootstrap.Modal(modal);
        });

        // Gestion des erreurs de formulaire
        const loginForms = document.querySelectorAll('form[action*="task=user.login"]');
        loginForms.forEach(function(form) {
            form.addEventListener('submit', function(e) {
                e.preventDefault();
                
                const submitBtn = form.querySelector('button[type="submit"]');
                const originalText = submitBtn.innerHTML;
                
                // Désactiver le bouton et afficher un loader
                submitBtn.disabled = true;
                submitBtn.innerHTML = '<span class="spinner-border spinner-border-sm" role="status" aria-hidden="true"></span> ' + Joomla.Text._('JLOADING');

                // Soumettre le formulaire
                form.submit();
            });
        });

        // Fermer le modal après connexion réussie
        if (window.location.search.includes('login=success')) {
            const modal = bootstrap.Modal.getInstance(document.querySelector('.modal'));
            if (modal) {
                modal.hide();
            }
            
            // Recharger la page
            window.location.reload();
        }
    });
})();
```

**Fichier :** `/media/system/css/com_users.login-modal.css`

```css
/* Styles globaux pour le modal de connexion */

/* Animation de chargement */
.spinner-border {
    display: inline-block;
    width: 1rem;
    height: 1rem;
    vertical-align: text-bottom;
    border: 0.2em solid currentColor;
    border-right-color: transparent;
    border-radius: 50%;
    animation: 0.75s linear infinite spinner-border;
}

@keyframes spinner-border {
    to {
        transform: rotate(360deg);
    }
}

/* Style des messages d'erreur */
.alert.alert-danger {
    margin-bottom: 1rem;
    padding: 0.75rem 1.25rem;
    border-radius: 0.25rem;
    border: 1px solid #f5c6cb;
    background-color: #f8d7da;
    color: #721c24;
}

/* Style des messages de succès */
.alert.alert-success {
    margin-bottom: 1rem;
    padding: 0.75rem 1.25rem;
    border-radius: 0.25rem;
    border: 1px solid #c3e6cb;
    background-color: #d4edda;
    color: #155724;
}
```

#### 4. **Enregistrer les assets dans votre template**

Ajoutez ce code dans le fichier `template.php` de votre template ou dans un fichier de script personnalisé :

```php
<?php
// Dans votre fichier template.php ou un fichier de script
use Joomla\CMS\Factory;
use Joomla\CMS\Document\HTMLDocument;

$app = Factory::getApplication();
$doc = $app->getDocument();

if ($doc instanceof HTMLDocument) {
    $wa = $doc->getWebAssetManager();
    
    // Enregistrer les assets
    $wa->registerScript('com_users.login-modal', 'media/system/js/com_users.login-modal.js', [], ['defer' => true]);
    $wa->registerStyle('com_users.login-modal', 'media/system/css/com_users.login-modal.css');
    
    // Charger Bootstrap 5 (si ce n'est pas déjà fait)
    $wa->useScript('bootstrap.bundle');
    $wa->useStyle('bootstrap.css');
}
```

---

## ⚙️ Configuration

### 1. **Activer la surcharge**

- Allez dans **Système &gt; Gestion des templates**
- Sélectionnez votre template
- Vérifiez que la surcharge est bien prise en compte

### 2. **Utiliser le modal**

Pour afficher le modal de connexion, utilisez ce lien :

```html
<a href="index.php?option=com_users&view=login&modal=1&return=<?php echo base64_encode($currentUrl); ?>" 
   class="btn btn-primary" 
   data-bs-toggle="modal" 
   data-bs-target="#loginModal">
    <?php echo Text::_('COM_USERS_LOGIN'); ?>
</a>
```

Ou en PHP :

```php
$loginUrl = Route::_('index.php?option=com_users&view=login&modal=1&return=' . base64_encode($currentUrl));
echo '<a href="' . $loginUrl . '" class="btn btn-primary">' . Text::_('COM_USERS_LOGIN') . '</a>';
```

---

## 🔍 Dépannage

### Problèmes courants

1. **Le modal ne s'affiche pas**
  - Vérifiez que Bootstrap 5 est bien chargé
  - Vérifiez que le JavaScript est bien chargé (pas d'erreurs 404)
  - Vérifiez que le paramètre `modal=1` est bien présent dans l'URL
2. **Erreurs de formulaire**
  - Vérifiez que le token CSRF est bien inclus dans le formulaire
  - Vérifiez que les champs requis sont bien présents
3. **Problèmes de style**
  - Vérifiez que le CSS est bien chargé
  - Vérifiez qu'il n'y a pas de conflits avec d'autres styles
4. **Redirection après connexion**
  - Vérifiez que le paramètre `return` est bien encodé en base64
  - Vérifiez que l'URL de retour est valide

---

## 📝 Changelog


| Version | Date       | Modifications                                                           |
| ------- | ---------- | ----------------------------------------------------------------------- |
| 1.0     | 2026-07-08 | Adaptation initiale pour Joomla 6.1.2 (basée sur Web-Eau pour Joomla 5) |


---

## 🤝 Contribution

Si vous trouvez des bugs ou souhaitez améliorer cette surcharge, n'hésitez pas à :

- Ouvrir une issue sur [GitHub](https://github.com/)
- Proposer une pull request

---

## 📄 Licence

Ce code est sous licence **GNU General Public License version 2 or later**. Voir [LICENSE.txt](LICENSE.txt) pour plus de détails.
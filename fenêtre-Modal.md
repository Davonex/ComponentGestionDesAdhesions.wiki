# Modale

## 1. Créer le bouton qui ouvre la modal : voir doc bootstrap [modal](https://getbootstrap.com/docs/5.2/components/modal/#varying-modal-content)
``` HTML
 <a href="#" class="btn btn-success btn-sm" type="button"
          data-bs-id_souscription="souscription_<?= $item->id_campagne ?>" 
          data-bs-toggle="modal"
          data-bs-target="#modalSign" 
          data-toggle="tooltip" 
          data-placement="top"
          title="<?= Text::_('COM_GDA_CAMPAGNE_SOUSCRIT_TOOLTIP') ?>">
          <?= Text::_('COM_GDA_CAMPAGNE_SOUSCRIT') ?>
        </a> 
```

## 2.Créer le code de la fenêtre
code type   
```HTML
<div class="modal fade" id="modalSign" tabindex="-1" aria-labelledby="modalLabel" aria-hidden="true">
  <div class="modal-dialog modal-lg">
    <div class="modal-content">
      <!-- header -->
      <div class="modal-header">
          <h5 class="modal-title" modal-title name="jform_campagne[modal-title]" id="jform_campagne_modal-title"></h5>
          <span class="invisible" id="default_modal-title"><?= Text::_('COM_GDA_CAMPAGNE_RAPPORT'); ?></span>
          <button type="button" id="closeModalForm" class="btn-close" data-bs-dismiss="modal"
            aria-label="Close"></button>
        </div><!-- .modal-header -->
        <!-- Body -->
      <div class="modal-body"></div>
      <!-- Footer -->
      <div class="modal-footer"></div>
    </div>
  </div>
</div>
```

## 3. setter le listner afin de d'executer automatiquemet la fonction JS OpenModal
```
 /**
     * LstModal 
     * 
     *  * @param  {string} elementModal l'id de la fenêtre qui s'ouvre
     *  * @param  {string} StrModule  chaine de caractère qui permet de trouver les data pour remplir le formulaire modale 
     *      data-bs-id_[StrModule  ] = "id_5"
     */
LstModal("modalSign", "souscription")
```
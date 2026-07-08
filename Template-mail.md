# Template_mail.md

## 1) Principe general

L'implementation actuelle centralise l'envoi des emails dans un service dedie, puis appelle ce service depuis le workflow metier.

Objectif:
- Eviter le HTML en dur dans les models.
- Rendre le contenu editable via des templates Joomla layout.
- Standardiser l'envoi pour reutilisation dans d'autres vues.

Strategie retenue:
1. Un service central: `NotificationMailService`.
2. Des templates de mail separés HTML / texte.
3. Un appel metier apres `transactionCommit()` dans `SecretariatModel::finalizeInscription()`.
4. Une gestion non bloquante: si le mail echoue, la finalisation reste validee.

## 2) Fichiers impactes

### Service / DI
- `components/com_gdadhesions/src/Service/NotificationMailService.php`
- `administrator/components/com_gdadhesions/services/provider.php`

### Workflow metier
- `components/com_gdadhesions/src/Model/SecretariatModel.php`

### Templates mail
- `components/com_gdadhesions/layouts/mail/finalization_html.php`
- `components/com_gdadhesions/layouts/mail/finalization_text.php`

### Traductions
- `language/fr-FR/com_gdadhesions.ini`

### Historique existant (non migre)
- `components/com_gdadhesions/src/Model/AdhesionModel.php` (mails encore construits en dur)

## 3) Flow / pile d'appel

```mermaid
flowchart TD
  A[SecretariatController.finalizeInscription] --> B[SecretariatModel.finalizeInscription]
  B --> C[transactionStart]
  C --> D[Update users + gda_souscriptions + gda_profils]
  D --> E[transactionCommit]
  E --> F[Container.get NotificationMailService]
  F --> G["sendFinalizationEmail(idProfil,idCampagne)"]
  G --> H[getFinalizationMailData]
  G --> I[renderTemplateOrFallback HTML]
  G --> J[renderTemplateOrFallback TEXT]
  G --> K[MailerFactory.createMailer]
  K --> L[send]
  L --> M[OK => return true]
  L --> N[KO => log warning + return false]
```

## 4) Comment le template est resolu

Le service instancie `FileLayout` avec la base:
- `JPATH_SITE . '/components/com_gdadhesions/layouts'`

Puis il demande un nom de layout en notation point.

Exemple actuel:
- `mail.finalization_html` -> `components/com_gdadhesions/layouts/mail/finalization_html.php`
- `mail.finalization_text` -> `components/com_gdadhesions/layouts/mail/finalization_text.php`

Regle:
- `a.b_c` correspond a `a/b_c.php` sous le dossier base des layouts.

## 5) Points de vigilance

1. Envoi apres commit
- Toujours envoyer l'email apres `transactionCommit()`.
- Ne jamais coupler l'envoi SMTP a la transaction SQL.

2. Erreurs non bloquantes
- Le choix actuel est non bloquant.
- Si SMTP tombe, l'adhesion reste finalisee.
- Un warning est ajoute dans les logs (`category: com_gdadhesions`).

3. Clefs de langue obligatoires
- Toute nouvelle chaine `Text::_('COM_GDA_...')` doit etre ajoutee dans `language/fr-FR/com_gdadhesions.ini`.

4. Templates vides/introuvables
- Le service bascule sur un fallback interne (HTML ou texte).
- Ce fallback evite de casser la finalisation.

5. Donnees minimales attendues
- L'utilisateur doit avoir un email valide.
- Les donnees de profil/campagne doivent etre trouvables via `id_profil` et `id_campagne`.

## 6) Limites actuelles

1. Pas de file d'attente mail
- Pas de retry automatique.
- Pas de dead-letter queue.

2. Pas de suivi d'envoi en base
- Aucun statut de livraison n'est stocke.

3. Migration partielle
- Seule la finalisation secreteriat utilise le nouveau service.
- Les mails historiques de `AdhesionModel` ne sont pas encore migres.

4. Pas de template d'admin equivalent
- Le flux actuel cible le mail adherent finalisation.

## 7) How to

### 7.1 Trouver le bon template (finalization, adhesion, etc.)

Procedure:
1. Identifier la methode du service appelee dans le model/controller (ex: `sendFinalizationEmail`).
2. Ouvrir la methode et lire le nom de layout passe a `renderTemplateOrFallback(...)`.
3. Convertir la notation point en chemin de fichier.
4. Verifier les cles de langue utilisees dans le template.

Exemple finalization:
1. Methode: `NotificationMailService::sendFinalizationEmail`.
2. Layouts appeles: `mail.finalization_html`, `mail.finalization_text`.
3. Fichiers: `layouts/mail/finalization_html.php`, `layouts/mail/finalization_text.php`.

### 7.2 Modifier le template mail

Pour modifier le rendu finalization:
1. Editer `components/com_gdadhesions/layouts/mail/finalization_html.php` (mail HTML).
2. Editer `components/com_gdadhesions/layouts/mail/finalization_text.php` (fallback texte/plain).
3. Si vous ajoutez des libelles, ajouter les cles dans `language/fr-FR/com_gdadhesions.ini`.
4. Conserver l'echappement des valeurs dynamiques (`$this->escape(...)`) dans le HTML.

Bonnes pratiques:
- Garder un texte clair et court.
- Eviter le CSS complexe non compatible clients mail.
- Garder la version texte coherente avec la version HTML.

### 7.3 Ajouter un nouveau template + code pour une nouvelle vue

Exemple: notification apres adhesion.

Etapes:
1. Ajouter une methode dans le service, par exemple:
   - `sendAdhesionCreatedEmail(int $idProfil, int $idCampagne): bool`
2. Ajouter une methode de chargement des donnees dediee:
   - `getAdhesionCreatedMailData(...)`
3. Creer deux templates:
   - `components/com_gdadhesions/layouts/mail/adhesion_created_html.php`
   - `components/com_gdadhesions/layouts/mail/adhesion_created_text.php`
4. Ajouter les cles de langue:
   - sujet, intro, corps, footer, labels.
5. Appeler la nouvelle methode depuis le model/vue cible (apres commit si action transactionnelle).
6. Envelopper l'appel dans un `try/catch` non bloquant si la regle metier est identique a finalization.

Pattern de code recommande dans un model:

```php
try {
    /** @var \NCB\Component\Gda\Site\Service\NotificationMailService $mailService */
    $mailService = \Joomla\CMS\Factory::getContainer()->get(\NCB\Component\Gda\Site\Service\NotificationMailService::class);
    $mailService->sendAdhesionCreatedEmail($idProfil, $idCampagne);
} catch (\Throwable $mailException) {
    \Joomla\CMS\Log\Log::add(
        'Action OK mais mail KO: ' . $mailException->getMessage(),
        \Joomla\CMS\Log\Log::WARNING,
        'com_gdadhesions'
    );
}
```

## 8) Checklist rapide avant livraison

1. Le template HTML existe.
2. Le template texte existe.
3. Les cles de langue sont presentes.
4. L'appel est place apres commit si besoin.
5. Le flux reste non bloquant.
6. Un test manuel d'envoi a ete fait sur environnement de recette.

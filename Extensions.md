# Simple-datables

[Site github](https://github.com/fiduswriter/simple-datatables/tree/main)

[demos](https://fiduswriter.github.io/simple-datatables/demos/)

[docs](https://fiduswriter.github.io/simple-datatables/documentation/)

# QR Code

[site Github] (https://github.com/mebjas/html5-qrcode/releases/tag/v2.3.8)

# Logging Redirection - NCB

Plugin système Joomla 6 qui redirige automatiquement les utilisateurs du site (front-end) vers une page précise après **connexion** et/ou après **déconnexion**, quel que soit le point d'entrée utilisé (module de connexion, page de menu, retour HelloAsso, etc.).

- **Auteur** : Didier MATHIEU
- **Type** : Plugin système (`system`)
- **Nom technique** : `plg_system_gdaloginredirect`
- **Compatibilité** : Joomla 6.x (structure de plugin namespacée Joomla 4+)

## Pourquoi ce plugin

Depuis Joomla 4, les URL de redirection après connexion/déconnexion ne sont plus centralisées dans les options globales du composant Utilisateurs. Elles doivent être configurées séparément sur chaque module de connexion ou chaque élément de menu de type "Connexion", ce qui ne garantit pas un comportement homogène si plusieurs points d'entrée existent.

Ce plugin s'appuie sur les événements globaux `onUserAfterLogin` et `onUserAfterLogout`, déclenchés par le cœur de Joomla après **toute** connexion ou déconnexion réussie sur le site, indépendamment de l'endroit où l'action a eu lieu.

## Installation

1. Télécharger l'archive `gdaloginredirect.zip`.
2. Dans l'administration Joomla : **Extensions → Gérer → Installer**.
3. Glisser-déposer l'archive, ou la sélectionner via "Choisir un fichier".
4. Une fois installé, aller dans **Système → Gérer → Plugins**.
5. Rechercher **Logging Redirection - NCB**, l'ouvrir, l'**activer**, configurer les paramètres, puis **Enregistrer**.

## Paramètres

| Paramètre | Description | Valeur par défaut |
|---|---|---|
| Activer la redirection après connexion | Active/désactive la redirection post-login | Oui |
| URL de redirection après connexion | URL relative (sans `/` initial), ex : `mon-espace-adhesion` | `mon-espace-adhesion` |
| Activer la redirection après déconnexion | Active/désactive la redirection post-logout | Oui |
| URL de redirection après déconnexion | URL relative (sans `/` initial), ex : `accueil` | *(vide)* |

Si une URL est laissée vide ou si l'interrupteur correspondant est désactivé, la redirection associée n'a pas lieu et Joomla applique son comportement par défaut.

> ⚠️ Les URL doivent être relatives à la racine du site, **sans slash au début** (`mon-espace-adhesion`, pas `/mon-espace-adhesion`).

## Structure du plugin

```
gdaloginredirect/
├── gdaloginredirect.xml          # Manifeste du plugin (nom, auteur, config)
├── services/
│   └── provider.php              # Enregistrement du plugin dans le conteneur DI
└── src/
    └── Extension/
        └── GdaLoginRedirect.php  # Logique métier (événements de login/logout)
```

## Fonctionnement technique

Le plugin implémente `SubscriberInterface` et s'abonne à deux événements Joomla :

- `onUserAfterLogin` — déclenché juste après une authentification réussie.
- `onUserAfterLogout` — déclenché juste après une déconnexion réussie.

Dans chaque cas :

1. Le plugin vérifie qu'il s'exécute côté **site** (jamais dans l'administration).
2. Il vérifie que la redirection correspondante est activée dans les paramètres.
3. Il construit l'URL absolue à partir de `Uri::root()` + l'URL relative configurée.
4. Il appelle `$app->redirect()`, ce qui interrompt l'exécution du script en cours.

## Points d'attention

- **Ordre des plugins système** : si un autre plugin système redirige également après login/logout, l'ordre d'exécution (visible dans la liste des plugins, colonne "Ordre") peut influencer quel plugin "gagne". Ajuster l'ordre si nécessaire.
- **`$app->redirect()` est bloquant** : toute logique placée après cet appel dans le code ne s'exécute jamais.
- **Redirection conditionnelle** (par exemple selon le statut d'adhésion HelloAsso) : non gérée par cette version. À prévoir dans une évolution future si besoin (ex : rediriger vers une page de renouvellement si l'adhésion est expirée).

## Historique des versions

| Version | Date | Changements |
|---|---|---|
| 1.0.0 | 2026-08-13 | Version initiale — redirection configurable après connexion et déconnexion |



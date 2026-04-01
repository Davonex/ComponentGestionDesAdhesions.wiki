```mermaid
classDiagram
    class HelloAssoService {
        -string clientId
        -string clientSecret
        -string oauthBaseUrl
        -string apiBaseUrl
        -string accessToken
        -int tokenExpiresAt
        -string organizationSlug
        -bool clientIdEncrypted
        -bool clientSecretEncrypted
        +__construct()
        +string getAccessToken()
        +array getForms()
        +array getFormsTypes()
        +array getFormsPublic(string formType, string formSlug)
        +array getFormsOrders(string formType, string formSlug)
        +array getFormsItems(string formType, string formSlug)
        -array getAPIWithPagination(endpoint)
        -array getAPIWithoutPagination(endpoint)
    }

    class HttpFactory {
        <<Joomla>>
        +getHttp()
    }

    class ConfHelper {
        <<Helper>>
        +getValue(string key)
    }

    class CryptoHelper {
        <<Helper>>
        +decrypt(string value)
    }

    class RuntimeException {
        <<PHP>>
    }

    HelloAssoService ..> HttpFactory : utilise
    HelloAssoService ..> ConfHelper : lit la configuration
    HelloAssoService ..> CryptoHelper : dechiffre les secrets
    HelloAssoService ..> RuntimeException : lance

```
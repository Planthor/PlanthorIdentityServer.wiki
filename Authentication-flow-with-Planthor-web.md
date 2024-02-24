# Authorization Code Flow with Proof Key for Code Exchange (PKCE)

```mermaid
sequenceDiagram
    User->>Frontend (Client): Initiate login
    Frontend (Client)->>Frontend (Client): Generate Code Verifier and Code Challenge
    Frontend (Client)->>Planthor Identity Server: Authorization Code Request + Code Challenge
    Planthor Identity Server-->>User: Redirect to the login page (login/authorization prompt)
    User-->>Planthor Identity Server: Authenticate and Consent
    Planthor Identity Server-->>Frontend (Client): Authorization code
    Frontend (Client)->>Planthor Identity Server: Token request + Code Verifier to /oauth/token
    Planthor Identity Server->>Planthor Identity Server: Validate Code Verifier and Challenge
    Planthor Identity Server->>Frontend (Client): Access token and ID token
    Frontend (Client)->>Planthor Resource Server: Access protected resource with Access token
    Planthor Resource Server-->>Frontend (Client): Protected resource
```

## Description

### Initiate login

- We have button Login so user can perform log in.

### Planthor Identity Server

- Must have IDP Client:

```csharp
new Client
{
    ClientId = "planthor-web",
    ClientName = "Planthor Web Client",
    ClientSecrets = <Sha256 encrypted value>,
    AllowedGrantTypes = GrantTypes.Code,
    RequirePkce = true
    RedirectUris = { "https://localhost:5001/signin-oidc" },
    PostLogoutRedirectUris = { "https://localhost:5001/signout-callback-oidc" 
    AllowOfflineAccess = true,
    AllowedScopes = { "openid", "profile" }
}
```

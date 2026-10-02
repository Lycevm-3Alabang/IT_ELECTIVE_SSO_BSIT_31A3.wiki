**SSO Gateway**
**The SSO Gateway is responsible for:**

* > Validating user credentials and active account status (IsActive).
* > Managing user identity and system-wide account provisioning.
* > Validating requested client URLs (returnUrl) against registered tenant applications.
* > Retrieving user groups and application-specific access/power levels.
* > Generating and signing the JWT (with a defined 9-hour lifetime).
* > Logging authentication events in system audit logs.
* > Redirecting the authenticated user back to the requesting client application.

***

**Client Application**
**The client application is responsible for:**

* > Redirecting unauthenticated users to the SSO Gateway with their callback URL.
* > Receiving the JWT via query parameters after authentication.
* > Validating the JWT's cryptographic signature using the shared secret/public key.
* > Checking token expiration (exp claim) to reject expired tokens.
* > Extracting claims (email, groups, power levels) to authorize local features.
* > Creating and maintaining an authenticated local session for the user.

```mermaid
graph TD
    %% Subgraphs for visual clarity
    subgraph Client_App [Client Application]
        A([User accesses Client App]) --> B{Is User Authenticated?}
        B -- Yes --> C[Render Client Dashboard]
        B -- No --> D[Redirect to SSO Gateway<br/>/Auth/Login?returnUrl=CLIENT_URL]
    end

    subgraph SSO_Gateway [SSO Gateway Server]
        D --> E{Validate returnUrl<br/>against TenantApps}
        E -- Invalid / Unapproved --> F[Display 'Unapproved External App' Error]
        E -- Valid --> G[Render Central SSO Login Page]

        G --> H[User Submits Email & Password]
        H --> I{Validate Credentials &<br/>Check IsActive Flag}

        I -- Invalid / Suspended --> J[Display Login Error Page]
        I -- Valid & Active --> K[Fetch User Groups & Power Levels]

        K --> L[Generate Signed JWT<br/>9-Hour Expiry]
        L --> M[Log Event in AuditLogs]
        M --> N[Redirect User to Client App<br/>returnUrl?token=JWT]
    end

    subgraph Client_App_Callback [Client App Processing]
        N --> O[Client App Validates JWT Signature & Expiry]
        O --> P[Extract Claims: Email, Groups, Levels]
        P --> Q[Establish Local Session Cookie]
        Q --> C
    end

    %% Styling
    style SSO_Gateway fill:#f9f9f9,stroke:#333,stroke-width:1px
    style Client_App fill:#f0f4f8,stroke:#333,stroke-width:1px
    style Client_App_Callback fill:#f0f4f8,stroke:#333,stroke-width:1px
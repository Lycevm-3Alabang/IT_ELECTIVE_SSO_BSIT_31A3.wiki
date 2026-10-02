## System Overview
**Introduction**

The IT ELECTIVE - SSO is a centralized Single Sign-On (SSO) Gateway designed to provide a unified authentication mechanism for external client applications. The system allows users to authenticate through a central SSO Gateway rather than maintaining separate authentication processes for each client application.

After successful authentication, the SSO Gateway generates a JSON Web Token (JWT) containing relevant user information, including the user's email address, assigned groups, and access levels. The client application receives and validates this token before establishing an authenticated session for the user.

The overall architecture consists of two primary components: the SSO Gateway and the Client Application. The SSO Gateway is responsible for authentication and JWT creation, while the client application is responsible for receiving the token, validating it, and establishing the user's session.

**The system is developed using the following technologies:**

1. ASP.NET Core MVC - Application framework for the SSO Gateway
2. ntity Framework Core - Database access and entity management
3. SQLite - Database storage
4. ASP.NET Core Identity - User authentication and identity management
5. JSON Web Token (JWT) - Transfers authenticated user information to client applications


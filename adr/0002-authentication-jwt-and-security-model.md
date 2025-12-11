# ADR 0002 – Authentication & Authorization Model Using JWT

**Status:** Accepted  
**Date:** 2025-11-11  
**Supersedes:** None  
**Context:**  
The system must ensure that each user can only access their own tasks.  
External identity providers may be added later, but MVP requires built-in authentication.

Options considered:
- Session-based auth with cookies
- JWT-based stateless authentication
- OAuth2/OIDC via external IdP (Keycloak, Auth0)
- Basic Authentication

**Decision:**  
We use **JWT-based authentication** with the following principles:

- POST /auth/login returns a signed JWT
- Each protected endpoint requires `Authorization: Bearer <token>`
- The token contains at minimum:
    - `sub` → username
    - `email`
    - `roles`
    - `iat`
    - `exp`

Authorization uses:
- The extracted `userId` to restrict all queries to user-owned tasks

**Consequences:**

*Positive:*
- Stateless → horizontally scalable
- Easy integration with frontend/mobile clients
- Tokens can be stored in local storage
- Claims contain user information
- CORS-friendly

*Negative:*
- No built-in logout (requires token expiry or blacklist)
- Must carefully secure token signing keys
- Token Size: JWT > 500 bytes vs. Session ID ~32 bytes
- Immutable: Tokens cannot be invalidated before expiration
- Security Risks: XSS attacks when stored in LocalStorage

**Security Measures**   
1. HTTPS Required: All endpoints are TLS-encrypted
2. Short Expiry: Access Token: 15 minutes, Refresh Token: 7 days
3. HttpOnly Cookies: Refresh Tokens in HttpOnly Cookies
4. CSP Headers: Content Security Policy against XSS
5. Rate Limiting: Protection against brute-force attacks

**Performance Impact**  
- Token Validation: ~5ms overhead per request
- Network Overhead: ~0.5KB additional per request
- Scalability: Linear scaling possible

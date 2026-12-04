Authorization
=============

> Document status: **Draft** (Pending reference implementation)

To establish a WebSocket connection the client must provide a valid access token. This document outlines the authorization process for interacting with a Tachyon server to gain access as an authenticated user.

The authorization process utilizes the OAuth 2.0 framework as described in [RFC 6749]. Since OAuth 2.0 is an authorization *framework* rather than a fully defined protocol, the rest of the document will focus on specifying the parameters and features that must be implemented by compliant Tachyon servers and clients. Some sections are very short and serve to strengthen the language e.g. replace "should" with "must".

Overview
--------

For the OAuth roles as defined in [Section 1.1 of RFC 6749]:

- **A Tachyon server** fulfills both "authorization server" and "resource server" roles. The "authorization server" is responsible for generating access tokens, and "resource server" is the protocol WebSocket endpoint that will verify those tokens.
- **Player** is the "resource owner".
- **Client Application** (e.g., BAR Lobby) is the "client". Because the lobby is executing fully on Players' computers, the lobby is a "public" client, as defined in [Section 2.1 of RFC 6749].

As the Client Application is a Native Application, it's installed and runs entirely on the player's machine, the client and server must implement the flow as defined in [RFC 8252] "OAuth 2.0 for Native Apps". At a high level, it corresponds to the "Authorization Code Grant" as defined in [Section 4.1 of RFC 6749], but with additional requirements like for example:

- Usage of "Proof Key for Code Exchange" defined in [RFC 7636]
- Additional rules around redirect URI validation
- Rules around binding to loopback interface for clients
- Many security considerations

In addition to the Client Application that acts as an individual player, there are also Bot accounts that have to authenticate in a fully non-interactive way, so not following the authorization code grant flow. This specification opts for the "Client Credentials Grant" as defined in [Section 4.4 of RFC 6749] for this use case.

The client and server should follow the [OAuth 2.0 Security Best Current Practice] and the [OAuth 2.1 draft].

Endpoints Discovery
-------------------

OAuth2 specification doesn't prescribe specific paths for various protocol endpoints. To assist clients, the server must implement the [RFC 8414] "OAuth 2.0 Authorization Server Metadata" and make the JSON metadata document available at the well-known path `/.well-known/oauth-authorization-server`.

Clients must not hardcode any OAuth2 endpoints except for the well-known metadata path, but have to resolve them using the metadata endpoint. Clients can cache the metadata response but must comply with the parameters returned via the standard HTTP `Cache-Control` header.

If the server supports account linking, it must also publish `userinfo_endpoint`, see [User Info](#user-info).

In addition to the standard metadata, the server publishes the following extension keys, as allowed by [Section 2 of RFC 8414]:

- `tachyon_account_link_endpoint`: URL of the account link endpoint, see [Account Linking](#account-linking). Required if the server supports account linking.
- `tachyon_steam_ticket_identity`: the identity string the client must pass when requesting a Steam auth ticket, see [Non-Interactive for Native Clients](#non-interactive-for-native-clients). Required if the server supports Steam sign-in.

> ***TODO**: Should Tachyon WebSocket endpoint be also defined in the metadata under a custom key? Or should we use a different well-known address that contains the OAuth2 config as subconfiguration?*

Access Scopes
-------------

OAuth2 allows clients to specify the scope of requested access, see [Section 3.3 of RFC 6749]. To access the Tachyon WebSocket endpoint, the client has to acquire the access token for the custom scope `tachyon.lobby`. Clients must explicitly request the `tachyon.lobby` scope in the authorization request to allow servers more easily fulfill roles other than those required by the Tachyon protocol.

Clients that need the account's display name, for example for [Account Linking](#account-linking), must also request the `profile` scope, as defined in [Section 5.4 of OpenID Connect Core 1.0]. It grants access to the `preferred_username` claim of the [User Info](#user-info) endpoint.

Clients that want a refresh token must request the `offline_access` scope, as defined in [Section 11 of OpenID Connect Core 1.0]. The server issues a refresh token only in the [Interactive for Native Clients](#interactive-for-native-clients) flow, and only when the authorization request included `offline_access`. Other flows never issue a refresh token, even if `offline_access` is requested.

Client Authentication
---------------------

Extending [Section 2.3 of RFC 6749], for all "public clients", the server *must not* require any client authentication. 

Client Registration
-------------------

Client registration is out of scope of this document.

### Generic Public Client

Servers should provide the generic public client registration. Different lobby implementations can make use of this registration as a starting point. The parameters (names as defined in [Section 2 and 3 of RFC 7591]) for it are:

- `client_id`: `generic_lobby`
- `client_name`: "Generic Lobby Client"
- `redirect_uris`: `http://localhost/oauth2callback`
  - Reminder that servers must validate the redirect URI following [Section 7.3 of RFC 8252]
- `token_endpoint_auth_method`: `none`
- `grant_types`: `authorization_code`, `refresh_token`, `urn:ietf:params:oauth:grant-type:token-exchange`
- `response_types`: `code`
- `scope`: `tachyon.lobby profile offline_access`
  - Server should reject access to any other scopes for the generic client

It's recommended that any official lobbies use dedicated registration. Dedicated registration should be required to be able to access any other resources outside of the Tachyon lobby protocol endpoint.

Sign Out
--------

To support signing out, clients and servers must implement the [RFC 7009] "OAuth 2.0 Token Revocation" and use it to revoke the refresh tokens.

User Info
---------

The user info endpoint returns claims about the account an access token belongs to. Its URL is published in the server metadata under `userinfo_endpoint`. The endpoint is the UserInfo endpoint defined in [OpenID Connect Core 1.0, Section 5.3], and requests, responses and errors follow that section. The server doesn't have to implement the rest of OpenID Connect.

The minimal set of claims a Tachyon server must return is:

- `sub`: the account's unique ID, as a string. Always returned.
- `preferred_username`: the account's display name, as other players see it, as defined in [Section 5.1 of OpenID Connect Core 1.0]. Returned when the token grants the `profile` scope.

The server may return other claims depending on the scopes the token grants.

```json
{ "sub": "1234", "preferred_username": "ExamplePlayer" }
```

API Authorization
-----------------

Access tokens must be passed to the Tachyon server in accordance with the [RFC 6750] "The OAuth 2.0 Authorization Framework: Bearer Token Usage". This includes the WebSocket endpoint.

Authorization Flows
-------------------

### Interactive for Native Clients

As outlined in the overview, native applications must use the flow as described in the [RFC 8252] for the interactive player sign in process. Because access tokens have short expiration time, the lobby should request the `offline_access` scope for the player's sign in and, after the interactive flow is finished, use the received refresh token to obtain new access tokens.

#### Sequence

```mermaid
sequenceDiagram
   autonumber

   actor User
   participant Client as Tachyon Client
   participant Server as Tachyon Server
   participant Google as Google Auth Server

   User ->> Client: Launches Tachyon Client
   Client ->> Server: Requests Auth, Open /authorize in Browser
   Note over Client: Starts Loopback Server
   opt If not already logged in
      Server ->> User: Asks for Auth, e.g. Redirect to /login
      alt Sign-in with Email + Password
         User ->> Server: Grants Basic Authorization 
      else Sign-in with Google
         User ->> Server: User Requests Google Sign-in
         Server ->> User: Redirect to Google Auth
         User ->> Google: User Grants Google Auth
         Google ->> Server: Sends Auth Code
         Server ->> Google: Requests Token
         Google ->> Server: Sends Token
      end
   end
   %%Note over User,Server: If user already has valid auth sesssion then sign-in not required
   
   Server ->> Client: Provides Auth Code to Loopback Server
   Note over Client: Stops Loopback Server
   Client ->> Server: Requests Access Token (POST /token)
   Server ->> Client: Provides Access Token
```

#### Example

1. Client calls the well known metadata endpoint to receive the OAuth2 endpoint URLs.
2. Client generates the PKCE code verifier and challenge.
3. Client starts HTTP server listening on the random port on the loopback interface.
4. Client opens server authorization page in the web browser, like:

   `https://tachyon-server.example.com/oauth2/authorize?response_type=code&redirect_uri=http%3A%2F%2F127.0.0.1%3A37589%2Foauth2callback&client_id={client_id}&scope=tachyon.lobby%20profile%20offline_access&code_challenge_method=S256&code_challenge={code_challenge}`

5. Server initiates the authentication flow for the user. Server can use any method it wants, for example:

   - Email and password
   - Passkey
   - Start a second OAuth2 flow to log in using other identity providers e.g. Google or Steam.

6. User logs in.

7. Server presents the consent screen to the user that contains the client name and the requested scopes.

8. User approves the consent screen.

9. Server redirects the user to the client redirect URI with the authorization code, like:

   `http://127.0.0.1:37589/oauth2callback?code={authorization_code}`

10. Client receives the authorization code and calls the token endpoint to exchange it for the access token. As required by [Section 4.1.3 of RFC 6749], this is a POST with the parameters in an `application/x-www-form-urlencoded` body, not in the query string:

    ```ini
    client_id={client_id}
    grant_type=authorization_code
    code={authorization_code}
    code_verifier={code_verifier}
    redirect_uri=http://127.0.0.1:37589/oauth2callback
    ```

11. Server validates the authorization code and PKCE code verifier, then returns the access token and, because `offline_access` was requested, a refresh token.

### Non-Interactive for Native Clients

If the Client Application runs under software such as the [Steam](https://store.steampowered.com/) client, and the Player is already authenticated there, the client may prefer to authenticate directly as the Steam user without triggering the interactive workflow through a web browser.

For these non-interactive flows the client and server should also use OAuth2 and implement the [RFC 8693] "OAuth 2.0 Token Exchange" flow with the custom token type. The server must not generate any refresh tokens as the Client Authentication is tied to the session open in, for example, Steam and not to the Client Application.

To renew access, the client requests a fresh session ticket and exchanges it again before the access token expires. This costs the server one Steam Web API call per renewal, which is accepted.

When requesting the ticket, the client must pass the identity published in the server metadata under `tachyon_steam_ticket_identity`. Tickets issued for any other identity are rejected.

Before issuing an access token, the server must verify that:

- the ticket is valid, using [ISteamUserAuth/AuthenticateUserTicket](https://partner.steamgames.com/doc/webapi/ISteamUserAuth#AuthenticateUserTicket): the result is `OK` and the Steam account is not publisher-banned;
- the Steam account owns the game, using [ISteamUser/CheckAppOwnership](https://partner.steamgames.com/doc/webapi/ISteamUser#CheckAppOwnership): `ownsapp` is `true`.

If no account is associated with the Steam ID yet, the server may create one on the first exchange. A future version of this document may require terms acceptance first, see [Terms and Consent](#terms-and-consent-not-yet-specified).

A server that doesn't offer Steam sign-in, or has turned it off, must answer the exchange with `unsupported_grant_type`.

#### Sequence

```mermaid
sequenceDiagram
   autonumber

   participant Client as Tachyon Client
   participant Steam
   participant Server as Tachyon Server

   Client ->> Steam: Request a Steam Auth Session Ticket
   Note left of Steam: No user prompt is required<br>when user is logged into Steam
   Steam ->> Client: Provides Session Ticket
   Client ->> Server: Requests Access Token Using Session Ticket (POST /token)
   Server ->> Steam: Session Ticket Verification Request
   Steam ->> Server: Session Ticket Verification Response
   Server ->> Client: Provides Access Token
```

#### Example

This example is only for demonstration purposes. We use the concepts as described on the Steam documentation <https://partner.steamgames.com/doc/features/auth>.

1. The Client Application receives the Steam auth session ticket by calling [ISteamUser::GetAuthTicketForWebApi](https://partner.steamgames.com/doc/api/ISteamUser#GetAuthTicketForWebApi) from the Steam SDK, with the `tachyon_steam_ticket_identity` value from the server metadata as the identity.
2. Client sends the POST token exchange request to the token endpoint with following `application/x-www-form-urlencoded` encoded parameters:

   ```ini
   client_id={client_id}
   grant_type=urn:ietf:params:oauth:grant-type:token-exchange
   scope=tachyon.lobby profile
   requested_token_type=urn:ietf:params:oauth:token-type:access_token
   subject_token_type=urn:tachyon:oauth:token-type:steam_session_ticket
   subject_token={steam_session_ticket}
   ```

3. Server calls the Steam API's [ISteamUserAuth/AuthenticateUserTicket](https://partner.steamgames.com/doc/webapi/ISteamUserAuth#AuthenticateUserTicket) to verify the session ticket, then [ISteamUser/CheckAppOwnership](https://partner.steamgames.com/doc/webapi/ISteamUser#CheckAppOwnership) to verify the Steam account owns the game.
4. After validating the session ticket, the server generates and returns a valid access token to the client, without a refresh token.

#### Errors

Errors are returned as defined in [Section 2.2.2 of RFC 8693], which builds on [Section 5.2 of RFC 6749], and standard error codes keep the meaning given there. For example, a server that doesn't offer Steam sign-in answers `unsupported_grant_type`, as described above, and a session ticket that is malformed, expired, or issued for another identity gets `invalid_request`. On `invalid_request` the client may retry once with a new ticket. Clients must choose what to show the player from the `error` value only. The `error_description` is meant for logs: clients must not show it to the player or parse it.

The server also uses these Tachyon extension codes, as allowed by [Section 8.5 of RFC 6749]:

| `error`                        | Status | Meaning                                                        | Expected client reaction       |
| ------------------------------ | ------ | -------------------------------------------------------------- | ------------------------------ |
| `tachyon_steam_account_banned` | 400    | The Steam account is publisher-banned                          | Tell the player; don't retry   |
| `tachyon_game_not_owned`       | 400    | The Steam account doesn't own the game                         | Tell the player; don't retry   |
| `tachyon_steam_unavailable`    | 503    | The server can't reach the Steam Web API                       | Back off and retry             |

[Section 2.2.2 of RFC 8693] would have the ban and ownership rejections answered with `invalid_request`, but they have their own codes so the client can tell the player why sign-in failed.

### Account Linking

A player signed in through Steam may also have an existing account, created through the interactive flow. Account linking lets the player prove they control both accounts and ask the server to make them one.

The request is sent to the endpoint published in the server metadata under `tachyon_account_link_endpoint`. It carries two access tokens:

- the **Bearer token**, from the Steam session (see [Non-Interactive for Native Clients](#non-interactive-for-native-clients)), passed in the `Authorization` header as defined in [RFC 6750];
- the **link token**, an access token for the other account, obtained through the [Interactive for Native Clients](#interactive-for-native-clients) flow.

Both tokens must carry the `tachyon.lobby` scope. The account of the Bearer token must be associated with a Steam ID.

Before sending the link request, the client should ask the player to confirm it, naming both accounts. It gets their names by calling the [User Info](#user-info) endpoint once with each token, so both tokens should also carry the `profile` scope. If both calls return the same `sub`, the accounts are already linked and the client shouldn't offer the link.

The client must not request the `offline_access` scope for the link token, since it only needs the link token for the link itself.

On success the server answers `200`. As in [Section 2.2 of RFC 7009], the client ignores the response body, since the status code carries all the information. Which of the two accounts survives the merge, and what carries over from the other, is defined by the server. The client can't tell which account survived, so the server must revoke all access and refresh tokens of both accounts once the link succeeds. The client discards every token it holds for either account and signs in again with a fresh token exchange.

#### Sequence

```mermaid
sequenceDiagram
   autonumber

   actor Player
   participant Client as Tachyon Client
   participant Steam
   participant Browser
   participant Server as Tachyon Server

   Client ->> Steam: Request a Steam Auth Session Ticket
   Steam ->> Client: Provides Session Ticket
   Client ->> Server: Exchanges Session Ticket (POST /token)
   Server ->> Client: Provides Access Token A
   Player ->> Client: Chooses to link an existing account
   Client ->> Browser: Starts the interactive flow
   Player ->> Browser: Signs in to the existing account
   Browser ->> Client: Provides Auth Code to Loopback Server
   Client ->> Server: Requests Access Token (POST /token)
   Server ->> Client: Provides Access Token B
   Client ->> Server: Gets the account names with A and with B (GET userinfo endpoint)
   Server ->> Client: Provides both names
   Client ->> Player: Asks to confirm, e.g. "Link [name A] with [name B]?"
   Player ->> Client: Confirms
   Client ->> Server: Requests the link with A and B (POST account link endpoint)
   Note over Server: Revokes all tokens of both accounts
   Server ->> Client: Link done
   Note over Client: Discards A and B
   Client ->> Steam: Request a new Session Ticket
   Steam ->> Client: Provides Session Ticket
   Client ->> Server: Exchanges Session Ticket (POST /token)
   Server ->> Client: Provides Access Token for the surviving account
```

#### Example

1. Client signs in through Steam as described in [Non-Interactive for Native Clients](#non-interactive-for-native-clients) and holds access token `A`.
2. Player chooses to link an existing account. Client runs the [Interactive for Native Clients](#interactive-for-native-clients) flow without the `offline_access` scope and receives access token `B`.
3. Client calls the user info endpoint with `A` and with `B`, and asks the player to confirm the link, naming both accounts.
4. Client sends the link request to the account link endpoint:

   ```http
   POST /oauth2/link HTTP/1.1
   Host: tachyon-server.example.com
   Authorization: Bearer {A}
   Content-Type: application/x-www-form-urlencoded

   link_token={B}
   ```

5. Server validates both tokens, merges the accounts, revokes all tokens of both accounts, and answers `200`.
6. Client discards `A` and `B`, requests a new Steam session ticket and exchanges it for an access token of the surviving account.

#### Errors

Errors use the same JSON shape as the token endpoint, defined in [Section 5.2 of RFC 6749], and the same rule applies: clients must not show or parse `error_description`.

Errors about the Bearer token are returned as defined in [Section 3.1 of RFC 6750]. On `invalid_token` the client renews the Bearer token by token exchange and retries.

The server also uses these Tachyon error codes:

| `error`                          | Status | Meaning                                                                                                                       |
| -------------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `tachyon_invalid_link_token`     | 400    | The link token is invalid or expired. Client asks the player to sign in again.                                               |
| `tachyon_same_account`           | 400    | Both tokens belong to the same account: the accounts are already linked.                                                     |
| `tachyon_account_already_linked` | 400    | The link token's account is already associated with a different Steam ID.                                                    |
| `tachyon_link_refused`           | 403    | The server's policy refused the link, for example a cooldown or the moderation state of an account. The reason isn't detailed. |
### Terms and Consent (not yet specified)

A server may later require the player to accept terms before it creates an account or links accounts. The `consent_required` error is reserved for the token exchange for this purpose. How the client sends the acceptance will be defined in a later version of this document.

### Bots

Bot accounts operate exclusively on the server side and require a non-interactive authentication flow. In OAuth2 terms, Bots need to be authorized using a 2-legged flow, involving only the client and the server

Servers must implement the "Client Credentials Grant" flow as defined in [Section 4.4 of RFC 6749] for Bots. The client must use the `client_credentials` grant type and the `tachyon.lobby` scope. The client registration process for Bots is out of scope of this document.

Servers may also implement alternative authorization flows for Bots. One example alternative is the JWT Bearer Token flow as defined in [RFC 7523] and used, for instance, in [Microsoft Entra](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow) and [Google APIs](https://developers.google.com/identity/protocols/oauth2/service-account).

<!-- Links -->

<!-- RFC 6749 - The OAuth 2.0 Authorization Framework -->
[RFC 6749]: https://tools.ietf.org/html/rfc6749
[Section 1.1 of RFC 6749]: https://tools.ietf.org/html/rfc6749#section-1.1
[Section 2.1 of RFC 6749]: https://tools.ietf.org/html/rfc6749#section-2.1
[Section 2.3 of RFC 6749]: https://tools.ietf.org/html/rfc6749#section-2.3
[Section 3.3 of RFC 6749]: https://tools.ietf.org/html/rfc6749#section-3.3
[Section 4.1 of RFC 6749]: https://tools.ietf.org/html/rfc6749#section-4.1
[Section 4.1.3 of RFC 6749]: https://tools.ietf.org/html/rfc6749#section-4.1.3
[Section 4.4 of RFC 6749]: https://tools.ietf.org/html/rfc6749#section-4.4
[Section 5.2 of RFC 6749]: https://tools.ietf.org/html/rfc6749#section-5.2
[Section 8.5 of RFC 6749]: https://tools.ietf.org/html/rfc6749#section-8.5
<!-- RFC 6750 - The OAuth 2.0 Authorization Framework: Bearer Token Usage -->
[RFC 6750]: https://tools.ietf.org/html/rfc6750
[Section 3.1 of RFC 6750]: https://tools.ietf.org/html/rfc6750#section-3.1
<!-- RFC 7009 - OAuth 2.0 Token Revocation -->
[RFC 7009]: https://tools.ietf.org/html/rfc7009
[Section 2.2 of RFC 7009]: https://tools.ietf.org/html/rfc7009#section-2.2
<!-- RFC 7523 - JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants -->
[RFC 7523]: https://tools.ietf.org/html/rfc7523
<!-- RFC 7591 - OAuth 2.0 Dynamic Client Registration Protocol -->
[Section 2 and 3 of RFC 7591]: https://tools.ietf.org/html/rfc7591#section-2
<!-- RFC 7636 - Proof Key for Code Exchange by OAuth Public Clients -->
[RFC 7636]: https://tools.ietf.org/html/rfc7636
<!-- RFC 8252 - OAuth 2.0 for Native Apps -->
[RFC 8252]: https://tools.ietf.org/html/rfc8252
[Section 7.3 of RFC 8252]: https://tools.ietf.org/html/rfc8252#section-7.3
<!-- RFC 8414 - OAuth 2.0 Authorization Server Metadata -->
[RFC 8414]: https://tools.ietf.org/html/rfc8414
[Section 2 of RFC 8414]: https://tools.ietf.org/html/rfc8414#section-2
<!-- RFC 8693 - OAuth 2.0 Token Exchange -->
[RFC 8693]: https://tools.ietf.org/html/rfc8693
[Section 2.2.2 of RFC 8693]: https://tools.ietf.org/html/rfc8693#section-2.2.2
<!-- OpenID Connect Core 1.0 -->
[OpenID Connect Core 1.0, Section 5.3]: https://openid.net/specs/openid-connect-core-1_0.html#UserInfo
[Section 5.1 of OpenID Connect Core 1.0]: https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims
[Section 5.4 of OpenID Connect Core 1.0]: https://openid.net/specs/openid-connect-core-1_0.html#ScopeClaims
[Section 11 of OpenID Connect Core 1.0]: https://openid.net/specs/openid-connect-core-1_0.html#OfflineAccess
[OAuth 2.0 Security Best Current Practice]: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics
[OAuth 2.1 draft]: https://oauth.net/2.1/
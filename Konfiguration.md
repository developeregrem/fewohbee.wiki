<a name="configuration"></a>
## Basic Configuration

* copy the `.env.dist` file and rename it to `.env`

  `cp .env.dist .env`

* open `.env` with a text editor and adjust it
  * set the application language via `LOCALE`

    > Available `de` (German) and `en` (English)

  * set `APP_ENV` (prod|dev)

    > Use dev during development, otherwise use prod.
    > **Docker setup (fewohbee-dockerized):** `APP_ENV` is baked into the image and chosen via the image tag (`FEWOHBEE_VERSION=4.6.0` for prod, `FEWOHBEE_VERSION=4.6.0-debug` for dev). Setting `APP_ENV` in `.env` has no effect there.

  * generate and set a random value for `APP_SECRET`

    > e.g. via `openssl rand 23 | sha1sum`

  * under `DATABASE_URL` set the database parameters.
  * adjust `DB_SERVER_VERSION` according to the comments in the file

### Public address for guest links

Online check-in links need a publicly reachable HTTPS address. Set it under
**Settings → General → Public address**, or preset it for the installation with:

```
PUBLIC_BASE_URI=https://fewohbee.example.com
```

Set this in `.env` or in the container environment. When `PUBLIC_BASE_URI` is
set, it takes precedence over the address in Settings.

### Importing calendars from the local network

FewohBee only needs outbound Internet access for public iCal feeds; the installation itself does
not need to be publicly accessible. Internal feed destinations are blocked by default. Installation
operators can allow individual servers using `ICS_FEED_ALLOWLIST`, for example in `.env`
for a manual installation:

```dotenv
ICS_FEED_ALLOWLIST=192.168.1.20,fd12:3456:789a::20
```

Use comma-separated IPv4/IPv6 addresses or CIDR subnets such as `192.168.1.0/24`, not URLs or
hostnames. Feed URLs can still contain hostnames; their resolved IP addresses are checked.
Prefer individual servers: an exception permits iCal requests to all ports and paths on the
approved addresses across the entire installation. An unset or empty variable keeps private
destinations blocked.

Exceptions apply to previews and scheduled imports and cannot be changed through the UI. Set the
variable for both the web application and scheduled tasks; Docker deployments must pass it to
both containers. Restart affected processes or containers afterwards. Redirects remain disabled,
so use the direct feed URL. HTTP proxies are bypassed for iCal requests to prevent proxy-side DNS
resolution from bypassing destination checks.

### Emails

  To be able to send emails from the application (conversations), an external mail provider must exist. 
  The file `.env` holds a central kill switch for all outgoing emails. Configure sender and SMTP settings in the UI under Settings -> General.

`MAIL_ENABLED=true`

 ### Webauthn / Passkey Login

 Since version 4.0.0, passwordless login is possible in FewohBee. Three parameters are available for this:

 ```
RELYING_PARTY_ID=example.com
RELYING_PARTY_NAME="FewohBee"
PASSKEY_ENABLED=false
```

Passkeys are disabled by default (`PASSKEY_ENABLED`). To use the feature, `RELYING_PARTY_ID` must be set to the domain name under which the application is accessed.
> A valid SSL certificate must exist for this domain, otherwise the login may not work correctly.

`PASSKEY_ENABLED` must also be set to `true`.

When passkey login is enabled, an additional button appears on the login screen to allow login. Users must log in once in advance with username and password. Under "Profile" each user can register for passwordless login. It is possible to store multiple devices that can be used for passwordless login (e.g. Chrome, iCloud Keychain, etc.). The user is guided through the process by the respective operating system / browser.

### Single Sign-On (OIDC)

Since version 4.12.0 FewohBee can delegate the login to an existing OpenID Connect identity
provider (Keycloak, Authentik, Entra ID, Google Workspace, Zitadel, …). When configured, an
additional button appears on the login screen.

```
OIDC_ENABLED=false
OIDC_ISSUER=
OIDC_CLIENT_ID=
OIDC_CLIENT_SECRET=
OIDC_SCOPES="openid profile email"
OIDC_BUTTON_LABEL=
OIDC_USER_MATCHING=email
OIDC_REQUIRE_VERIFIED_EMAIL=true
OIDC_ENFORCE=false
OIDC_END_SESSION=false
```

At the identity provider, register FewohBee as a **confidential client** using the authorization
code flow with PKCE, and set the redirect URI to:

```
https://<your-host>/login/oidc/callback
```

`OIDC_ISSUER` is the base URL of the provider — FewohBee reads
`<issuer>/.well-known/openid-configuration` from it, so the endpoints do not have to be configured
individually. The `openid` scope is always requested; `email` is needed for the initial user
matching.

> Users are **not** created automatically. A user must already exist in FewohBee (Settings →
> Users). On the first SSO login it is matched by the `email` claim, and from then on bound to the
> provider's `sub`, so a later change of e-mail address does not break the login. Roles are managed
> in FewohBee — the identity provider only decides *whether* someone may sign in.

`OIDC_END_SESSION=true` additionally ends the session at the identity provider on logout
(RP-initiated logout), if the provider publishes an `end_session_endpoint`.

#### User matching

On the first SSO login the account is found by a claim and then permanently bound to the provider's
`sub`; every later login resolves through that binding.

* `OIDC_USER_MATCHING=email` (default) matches the `email` claim and requires `email_verified`.
* `OIDC_USER_MATCHING=username` matches `preferred_username` against the FewohBee username.
* `OIDC_REQUIRE_VERIFIED_EMAIL=false` drops that requirement — the provider must then be
  authoritative for e-mail addresses.
* An e-mail matching several users is refused as ambiguous, never guessed.

To keep in mind at your identity provider: OIDC guarantees uniqueness for neither `email` nor
`preferred_username`.

> ⚠️ Only use `username` matching when your identity provider guarantees `preferred_username` is
> unique **and** users cannot change it themselves (an LDAP or directory-backed account name, for
> instance). If users can edit it, someone can claim a colleague's FewohBee account by renaming
> themselves before that colleague's first SSO login.

#### Transport security

The issuer must use HTTPS. Plain `http://` is rejected in production, because it would expose the
client secret and every token in transit; it is permitted when the application runs with
`APP_ENV=dev` or `test`, so a local provider without a certificate can be used for trying things
out.

#### Behind a reverse proxy

If FewohBee runs behind a proxy or load balancer, `TRUSTED_PROXIES` must be set correctly — see
[Trusted proxies](#trusted-proxies) below.

#### Identity provider on the local network only

FewohBee calls the provider from the server side, so the application container needs DNS and
network access to it — the browser reaching it is not enough. If you encounter problems try to 
give the container the resolver that holds the record (`dns:` in `docker-compose.override.yml`). 
Do not put the IP into `OIDC_ISSUER`: the hostname would no longer match the certificate.

> ⚠️ macOS only: container runtimes need the "Local Network" permission (System Settings → Privacy
> & Security → Local Network) before containers can reach LAN addresses. Without it the host
> connects fine while the container gets "connection refused". 

#### Claims and the UserInfo endpoint

Claims are read from the ID token, and from the UserInfo endpoint when the ID token does not carry
the one needed for matching.

#### Enforcing single sign-on

`OIDC_ENFORCE=true` disables password login completely: the form disappears from the login page,
credentials posted directly to `/login` are rejected, existing "remember me" cookies stop working,
and `/reset-password` returns 404. Passkey login stays available.

#### Example: Keycloak

* Create a client with **Client authentication** enabled (confidential).
* Valid redirect URI: `https://<your-host>/login/oidc/callback`
* Copy the client secret from the *Credentials* tab into `OIDC_CLIENT_SECRET`.
* `OIDC_ISSUER=https://<keycloak-host>/realms/<realm-name>`

### Trusted proxies

If fewohbee is operated behind a reverse proxy or load balancer, the trusted proxy IPs or networks must be configured via:

`TRUSTED_PROXIES=172.18.0.0/16`

Symfony only needs this setting when another proxy sits in front of the application and provides `X-Forwarded-*` headers.

Typical examples where `TRUSTED_PROXIES` is needed are setups with Traefik, Caddy, HAProxy, or an external Nginx reverse proxy in front of FewohBee.

### Password blacklist

By default, the application checks when creating a new user and when changing a password whether it is secure. A password is considered insecure if it has appeared in the Have I Been Pwned database. This check can be configured via the following parameter.

`USE_PASSWORD_BLACKLIST=true`

### HEALTH endpoint

The application provides a health-check endpoint (default: /health/ready) for load balancers and monitoring.

Security: You can protect it with a token by setting in .env:

```
HEALTH_TOKEN=
```

Recommendation: generate a long random value, e.g. `openssl rand -base64 32`.

Behavior:
- If HEALTH_TOKEN is empty, the endpoint is public (not recommended for production).
- If HEALTH_TOKEN is set, requests must include the X-Health-Token header with the token.

Example curl call with token:

```
curl -H "X-Health-Token: <token>" https://fewohbee/health/ready
```

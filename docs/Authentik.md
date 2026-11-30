# Authentik SSO Deployment

This guide covers the deployment of **Authentik** as a centralized Identity Provider (IdP) on a Debian LXC with Docker, configuring passwordless **Passkey (WebAuthn)** authentication, and integrating Single Sign-On (OIDC) across core homelab services.

---

## Phase 1: Installation (Debian LXC)

Ensure you have a Debian LXC container with Docker and Docker Compose installed.

### 1. Download Docker Compose

Create a dedicated directory for Authentik and download the official compose file:

```bash
mkdir authentik && cd authentik
wget https://docs.goauthentik.io/compose.yml

```

### 2. Generate Environment Secrets (`.env`)

Generate cryptographically secure keys for the PostgreSQL database and Authentik's internal encryption:

```bash
echo "PG_PASS=$(openssl rand -base64 36 | tr -d '\n')" >> .env
echo "AUTHENTIK_SECRET_KEY=$(openssl rand -base64 60 | tr -d '\n')" >> .env

```

### 3. Start the Stack

Deploy the containers in detached mode:

```bash
docker compose up -d

```

!!! info "Initial Setup"
    Once running, access the initial setup flow at `http://<YOUR_LXC_IP>:9000/if/flow/initial-setup/` to create your `akadmin` account. For production use, place Authentik behind your reverse proxy with a valid SSL certificate.

---

## Phase 2: Enabling Passkeys (Passwordless Login)

!!! warning "HTTPS Required"
    WebAuthn / Passkeys **strictly require HTTPS**. Ensure Authentik is accessible via your reverse proxy with a valid TLS certificate before configuring this.

1. **Configure WebAuthn Setup Stage:**
    * Open the Authentik Admin interface and navigate to **Flows and Stages > Stages**.
    * Edit `default-authenticator-webauthn-setup`.
    * Set **Resident key requirement** to `Preferred` or `Required`.
    * Set **WebAuthn User verification** to `Preferred` or `Required`.
    * Click **Update**.

2. **Configure MFA Validation Stage:**
    * In **Flows and Stages > Stages**, edit `default-authentication-mfa-validation`.
    * Under **Device Classes**, ensure `WebAuthn` is selected.
    * Set **Not configured action** to `Deny` and click **Update**.

3. **Create the Passwordless Flow:**
    * Go to **Flows and Stages > Flows** and click **Create**.
    * **Name & Slug:** `passwordless-authentication`
    * **Title:** `Sign in with Passkey`
    * **Designation:** `Authentication`
    * **Authentication:** `No requirement`
    * Click **Create**.

4. **Bind Stages to the New Flow:**
    * Click into `passwordless-authentication`, open the **Stage Bindings** tab, and click **Bind existing stage** twice:
    * Bind `default-authentication-mfa-validation` with **Order:** `10`.
    * Bind `default-authentication-login` with **Order:** `20`.

5. **Link the Flow to the Login Screen:**
    * Go to **Flows and Stages > Stages** and edit `default-authentication-identification`.
    * Under **Passkey Settings**, set **WebAuthn Authenticator Validation Stage** to `default-authentication-mfa-validation`.
    * Under **Linked flows**, set **Passwordless flow** to `passwordless-authentication` *(this adds the clickable passkey button below the login form)*.
    * Click **Update**.



---

## Phase 3: Integrating Services (OIDC)

### Proxmox VE

#### Configuration in Authentik

1. Navigate to **Applications > Applications** and click **Create with Provider** (or **New Application**).
2. **Application:** Enter a descriptive name (e.g., `Proxmox`) and note the **Slug** for later.
3. **Provider Type:** Select **OAuth2/OpenID Connect**.
4. **Configure Provider:**
    * Select your preferred authorization flow.
    * Copy and save the **Client ID** and **Client Secret**.
    * Add a **Redirect URI** (Type: `Strict`): `https://proxmox.<YOUR_DOMAIN>.com`


5. Review and click **Create Application**.

#### Configuration in Proxmox

1. Log into the Proxmox VE web interface as `root`.
2. Navigate to **Datacenter > Permissions > Realms**, click **Add**, and select **OpenID Connect Server**.
3. Configure the following parameters:
    * **Issuer URL:** `https://authentik.<YOUR_DOMAIN>.com/application/o/<application_slug>/`
    * **Realm:** `authentik`
    * **Client ID:** `<Client Authentik ID from>`
    * **Client Key:** `<Client Authentik Secret from>`
    * **Username Claim:** `username`
    * **Autocreate Users:** Checked *(creates the Proxmox user automatically on first login)*
    * **Default:** Checked *(optional: makes Authentik the default login realm)*



#### Granting Administrator Permissions

1. Navigate to **Datacenter > Permissions > Groups** and create a group named `admins`.
2. Navigate to **Datacenter > Permissions**, click **Add > Group Permission**:
    * **Path:** `/`
    * **Group:** `admins`
    * **Role:** `Administrator`


3. Log out and sign in once using your new **Authentik** realm so Proxmox auto-creates your user.
4. Log back in as `root@pam`, go to **Datacenter > Permissions > Users**, edit your newly created Authentik user, and assign it to the `admins` group.

---

### Paperless-ngx

#### Configuration in Authentik

1. Navigate to **Applications > Applications** and create a new Application + **OAuth2/OpenID Connect** Provider.
2. Note the **Slug**, **Client ID**, and **Client Secret**.
3. Add a **Redirect URI** (Type: `Strict`):
`https://paperless.<YOUR_DOMAIN>.com/accounts/oidc/authentik/login/callback/`

#### Configuration in Paperless-ngx

Add the following variables to your Paperless-ngx `.env` file (replacing the placeholders) and redeploy the stack:

```env title=".env"
PAPERLESS_APPS=allauth.socialaccount.providers.openid_connect
PAPERLESS_SOCIALACCOUNT_PROVIDERS={"openid_connect":{"OAUTH_PKCE_ENABLED":true,"APPS":[{"provider_id":"authentik","name":"authentik","client_id":"<CLIENT_ID>","secret":"<CLIENT_SECRET>","settings":{"server_url":"https://authentik.<YOUR_DOMAIN>.com/application/o/<application_slug>/.well-known/openid-configuration","fetch_userinfo":true}}],"SCOPE":["openid","profile","email"]}}
PAPERLESS_LOGOUT_REDIRECT_URL=https://authentik.<YOUR_DOMAIN>.com/application/o/<application_slug>/end-session/
PAPERLESS_SOCIAL_AUTO_SIGNUP=true
PAPERLESS_SOCIALACCOUNT_ALLOW_SIGNUPS=true

```

!!! tip "Linking Existing Users"
    To link Authentik to an existing local Paperless-ngx account, log in with your local credentials, click your profile icon in the top-right, select **My Profile**, and click **Connect new social account**.

---

### Home Assistant

#### Configuration in Authentik

1. Navigate to **Applications > Applications** and create a new Application + **OAuth2/OpenID Connect** Provider.
2. Note the **Slug**, **Client ID**, and **Client Secret**.
3. Add a **Redirect URI** (Type: `Strict`):
`https://hass.<YOUR_DOMAIN>.com/auth/oidc/callback`

#### Configuration in Home Assistant

1. Install the **OpenID Connect / SSO Authentication** integration via HACS:
 [HACS Repository: hass-oidc-auth](https://my.home-assistant.io/redirect/hacs_repository/?owner=christiaangoossens&repository=hass-oidc-auth&category=Integration)
2. Restart Home Assistant if prompted.
3. Navigate to **Settings > Devices & Services**, click **Add Integration**, and select **OpenID Connect/SSO Authentication**.
4. Select **authentik** from the pre-configured provider list.
5. Set the **Discovery URL** to:
`https://authentik.<YOUR_DOMAIN>.com/application/o/<application_slug>/.well-known/openid-configuration`
6. Once Home Assistant validates the discovery URL, enter your **Client ID** and **Client Secret** from Authentik to complete the setup.
# Sovereign Authentication Guide

**⚠️ CRITICAL A.I.M. DIRECTIVE:** 
This fork (`aim-google`) is hardcoded to remain in Google's "Testing" publishing status. We do NOT provide a global, verified OAuth Client ID for the public. You **must** provision your own private credentials. 

Why? Because true data sovereignty means owning your own gateway. Relying on a third-party OAuth client means the creator has the power to revoke your access at any time, or access your data if scopes are mishandled. 

To use this Swarm tool, you will need to spend 5 minutes clicking through the Google Cloud Console to generate your own `credentials.json` file.

## Step 1: Provision Sovereign Credentials

1. Go to the [Google Cloud Console](https://console.cloud.google.com/projectcreate) and create a new project (e.g., `aim-swarm-gateway`).
2. Go to **APIs & Services -> Enabled APIs and services**. Enable the APIs for the services you want the agent to use (e.g., Gmail API, Google Drive API, Google Calendar API, Google Sheets API).
3. Go to **APIs & Services -> OAuth consent screen**.
   - Select **External** (or Internal if you are a Workspace admin).
   - Fill in the required app information.
   - For **Test users**, add the specific Gmail addresses you intend to authorize. (Since the app is in testing mode, only these users can log in).
4. Go to **APIs & Services -> Credentials**.
   - Click **Create Credentials -> OAuth client ID**.
   - Choose **Desktop app**. Name it `aim-google-cli`.
   - Download the JSON file.

## Step 2: Configure Headless Swarm Agent Mode

To allow autonomous agents (like those operating in headless `tmux` sessions) to securely access the API without interactive password prompts, configure the CLI to use a file-backed keyring and an environment variable.

1. **Tell aim-google to use the headless file keyring:**
   ```bash
   aim-google auth keyring file
   ```
2. **Set your encryption password:** Add this to your `~/.bashrc` (or agent environment profile) so the Swarm can autonomously decrypt the OAuth token. (Replace with your actual chosen password):
   ```bash
   export AIM_GOOGLE_KEYRING_PASSWORD="your_secure_password"
   ```

## Step 3: Import Your Credentials

Import your sovereign credentials into the CLI. The tool will securely encrypt and store them in the file backend:

```bash
aim-google auth credentials /path/to/your/client_secret.json
```

## Step 4: Authorize Your Account

Once your sovereign credentials are imported, authorize your account:

```bash
aim-google auth add you@gmail.com
```

If you are operating on a headless server without a web browser, use the remote flag:
```bash
aim-google auth add you@gmail.com --remote --step 1
```

This will open a browser window for OAuth authorization. Google will warn you that the app is unverified (because you just created it and it is in Testing mode). Proceed through the warning. The secure refresh token will be intercepted by the CLI and stored securely.

You can verify your connection at any time by running:
```bash
aim-google auth status
```
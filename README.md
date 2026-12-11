# Beginner Pole: Feet First

`index.html` is the entire editable website: HTML, styling, the studio illustration, and the Practice log. No build step or server is needed. The worksheet works without Google. Google sign-in and a one-time setup are needed to save sessions.

## 1. Host it on GitHub Pages

1. Upload `index.html` at the top level of the branch you want to publish, such as `main`. In the repo, go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then that branch and **/(root)**. Save. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
2. Copy the HTTPS address shown in Pages. Use the full address to open the worksheet. For the Google setup below, use only the scheme and host: if the page is `https://your-name.github.io/pole-practice/`, your origin is `https://your-name.github.io` (no repo path or trailing slash). If you use a custom domain, use that exact HTTPS origin instead. Use a GitHub account/domain you control and publish only code you trust there. The page itself can be public; don't commit practice entries or spreadsheet links.

## 2. Set up Google access

**If you are the only person who will log sessions:** Open [Google’s Personal mode setup](https://console.cloud.google.com/auth/overview/personal) while signed into the Google account you want the Sheet to live in. Select or create a Personal mode project and choose **Web application**. Name it `Beginner Pole Log` if asked. This app is not an AI agent. Under **Authorized JavaScript origins**, enter the HTTPS origin from Step 1 and leave **Authorized redirect URIs** blank. If the onboarding screen does not show those fields, edit the new client under **Google Auth Platform > Clients** after creating it. Copy the **Client ID** ending in `.apps.googleusercontent.com`; do not copy or upload the secret. Personal mode limits authorization to the creating Google account, with no test-user list. It cannot later be changed to External or Internal. [About Personal mode](https://support.google.com/cloud/answer/15544987?hl=en)

**If you already set your project to External:** Keep that project rather than starting over. In **Google Auth Platform > Branding**, set the app name and support/contact email if prompted. In **Audience**, keep the app in **Testing** and add your own account as a test user. Google may ask for consent again after seven days in Testing. In **Clients > Create client**, select **Web application** and enter the same Authorized JavaScript origin (no path or trailing slash). Leave Authorized redirect URIs blank. [Official web OAuth client instructions](https://developers.google.com/identity/oauth2/web/guides/get-google-api-clientid)

**Finish in the same Cloud project:**

1. Use [Google’s Enable the Sheets API link](https://console.cloud.google.com/flows/enableapi?apiid=sheets.googleapis.com) and select that same project. The [Sheets API browser quickstart](https://developers.google.com/workspace/sheets/api/quickstart/js) links to this screen. You do not need its sample code, an API key or the Drive API.
2. If the consent settings ask for scopes under **Data Access**, add only `https://www.googleapis.com/auth/drive.file`. The page requests this file-specific permission, not access to all your spreadsheets. It creates a dedicated Sheet rather than asking for broad access to an existing one.
3. In `index.html`, find `<meta name="google-oauth-client-id" content="">` near the top. Paste your **Client ID** between the empty quotes after `content=` and commit the edit. The Client ID is public configuration. Do not paste or share a client secret, password, access token, private key or the Sheet’s ID in the repository. The page does not need any of them.

## 3. Save a practice session

1. After GitHub Pages redeploys, open your site directly in Safari, Chrome or another browser, not an in-app message preview. Scroll to **Practice log** and select **Connect Google Sheets**. Pick the account that created the Personal mode app (or the account you added as a test user if you used External). Allow the file-specific permission. If a popup is blocked, allow it for your site and try again.
2. Select **Create a new practice Sheet** once. This creates **Beginner Pole: Practice Log** in your account with a **Practice log** tab. The page makes no sharing changes. Keep Share > General access set to **Restricted** if you want the log private. Select **Remember only this Sheet’s ID in this browser** if convenient. Otherwise save the link privately for later. On another device, sign into the same Google account and paste that Sheet's URL under **Choose a destination**. Use the same Google Cloud setup; a pre-existing arbitrary spreadsheet isn't supported.
3. Enter a practice date and any optional fields. Select **Save session**. Confirm the success message, then choose **Open practice Sheet** to verify that a test row arrived. You can edit or delete rows directly in the Sheet. Keep the **Practice log** tab name and its first row unchanged. If a save result is unclear, **Check last attempt** before trying again.

## Editing and privacy

- Edit the visible worksheet text or styles with any text editor or GitHub's editor. Try changes on your phone. The worksheet and the log's field labels live in the HTML. When you rename a move or drill, also update its matching dropdown option. If you change the JavaScript itself, regenerate the SHA-256 hash in the page's Content Security Policy for the exact inline script text (including any whitespace inside the `<script>` tags), or move it to a separate same-origin script and adjust the policy; changing only content, CSS, or the Client ID does not require changing the hash.
- A session is saved as one row only when you press **Save session**. The page holds drafts and Google's short-lived access token in this tab's memory. Reloading the tab clears both. **Disconnect this tab** clears local access without signing out of your Google account. If you chose to remember the destination, only its ID is kept in that browser; use **Forget saved destination** to remove it.
- Entries go straight from your browser to the signed-in account’s Google Sheets API. Nothing saves to GitHub. Anyone who can read the public HTML still needs their own Google authorization. Don't share the practice Sheet if you want the log private. Google continues to manage Sheet access.
- If Google shows `origin_mismatch`, compare your actual address and Authorized JavaScript origins, without the repo path. If you see `client_user_mismatch` or `access_denied`, check the selected account and retry consent. For External/Testing, check the Testing list as well. If no file can be found, verify the destination was created using this Google Cloud setup in the account you signed into. A downloaded `file://` copy is for reading only, not Google sign-in.

## References for setup

- [Google consent screen and scopes](https://developers.google.com/workspace/guides/configure-oauth-consent)
- [Google browser OAuth token model](https://developers.google.com/identity/oauth2/web/guides/use-token-model)
- [Google Sheets OAuth scopes](https://developers.google.com/workspace/sheets/api/scopes)

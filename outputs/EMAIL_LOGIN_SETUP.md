# Turn on email sign-in

The sign-in dialog is ready, but email verification needs an authentication project and a hosted HTTPS address. The site cannot send real verification emails while it is opened as a local `file://` page.

1. Create a Supabase project and enable Email under **Authentication → Sign In / Providers**.
2. In **Authentication → URL Configuration**, set the deployed website as the Site URL and add it to the allowed redirect URLs. Use HTTPS.
3. For a public launch, configure a production SMTP sender in Supabase so verification mail can reach all users reliably.
4. In `index.html`, find `window.SHABD_CONFIG` near the start of the script and enter the project URL and **publishable/anon** key:

   ```js
   window.SHABD_CONFIG = {
     url: "https://YOUR-PROJECT.supabase.co",
     anonKey: "YOUR-PUBLISHABLE-OR-ANON-KEY"
   };
   ```

5. Deploy `index.html` and `warm-study-light.svg` together to an HTTPS static host. The email link returns to the same page and signs the verified user in.

Only the public client key belongs in this browser app. Never put a service-role key or SMTP password in the website files.

The current wordbook and sticky notes are saved in the visitor's browser. Account sign-in does not yet sync those items between devices.

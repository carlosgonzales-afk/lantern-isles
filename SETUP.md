# Lantern Isles: putting it online

This folder is the complete website. It is plain static files (no build step), so it can go on Vercel or any static host as it is.

Solo and pass and play work straight away. Playing with someone over the internet uses the Firebase project **lantern-isles-75992**, which needs the two one-off steps below.

## 1. Paste the database rules (about 2 minutes)

The database was created in locked mode, so nobody can play online until these rules are in.

1. Go to https://console.firebase.google.com and open the project **lantern-isles-75992**.
2. In the left menu, open **Build**, then **Realtime Database**.
3. Click the **Rules** tab at the top.
4. Select everything in the editor and delete it.
5. Open the file `database.rules.json` from this folder in a text editor (TextEdit is fine), copy all of it, and paste it into the editor.
6. Click **Publish**.

What the rules do: only signed-in players (the game signs everyone in anonymously in the background) can read games. Only players seated at a game can change it, and only its host can delete it. Strangers cannot change or delete someone else's game.

## 2. Add the website address to Firebase (about 1 minute)

Do this once you know the Vercel address, for example `lantern-isles.vercel.app`.

1. In the same Firebase project, open **Build**, then **Authentication**.
2. Click the **Settings** tab, then **Authorised domains** (shown as "Authorized domains").
3. Click **Add domain**, type the address without `https://` (for example `lantern-isles.vercel.app`), and click **Add**.
4. If you later add a custom domain (for example `game.player1labs.com`), add that too.

## 3. Deploy on Vercel

The site needs no build settings. If Vercel asks:

* Framework preset: **Other**
* Build command: leave empty
* Output directory: leave as the folder root (`.`)

From a terminal in this folder, `npx vercel --prod` deploys it. Importing the folder from a Git repository also works.

## 4. Check it works

1. Open the site, choose **Play with someone**, type a name and click **Create game**. You get a code such as `reef-4821`.
2. On another phone or browser, open the site, choose **Play with someone**, and type the code under **Join a friend**. You can also use the **Invite** button, which copies a link that joins directly.
3. The host clicks **Start**.

If "Online play could not connect" appears, step 1 or 2 has not been done yet, or the network is blocking Firebase.

## Good to know

* The Firebase settings inside `index.html` (apiKey and so on) are meant to be public. Firebase protects the data with the rules from step 1, not by hiding these values.
* Finished games remove themselves from the open games list. The host can close a table to delete it. Old unfinished games stay in the database. They are small, and you can delete them under Realtime Database > Data at any time.
* three.js and the Firebase library are included in `vendor/`, so the game does not depend on outside script hosts. Fonts still load from Google Fonts.

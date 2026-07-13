# reel-legal

Static legal pages for the Reel app (privacy policy, terms of use, account
deletion instructions), hosted on GitHub Pages. Both app stores require a public
https privacy-policy URL; Google Play additionally requires a web page describing
account deletion.

## Publish (one-time)

1. Create a **public** repo `reel-legal` on GitHub.
2. Push the contents of this folder to its `main` branch.
3. Repo → Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Pages URL: `https://yourinternationalmate.github.io/reel-legal/`

## Store console URLs

- Privacy policy: `https://yourinternationalmate.github.io/reel-legal/privacy.html`
- Terms: `https://yourinternationalmate.github.io/reel-legal/terms.html`
- Account deletion (Play Console → Data safety): `https://yourinternationalmate.github.io/reel-legal/delete-account.html`

Keep this folder in sync with `PRIVACY.md` / `TERMS.md` and the in-app text in
`src/screens/Legal.js` when the policies change.

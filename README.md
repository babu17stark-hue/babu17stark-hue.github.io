# Auto Raja developer site (GitHub Pages)

**Live at https://babu17stark-hue.github.io/** (repo
`babu17stark-hue/babu17stark-hue.github.io`, branch `main`, Pages from `/` root,
HTTPS enforced). Hosts the privacy policy and `app-ads.txt` for Auto Raja.

- Privacy policy: https://babu17stark-hue.github.io/privacy-policy.html
- app-ads.txt: https://babu17stark-hue.github.io/app-ads.txt

## Why the repo is named `babu17stark-hue.github.io`

AdMob only reads `app-ads.txt` from the **root** of the developer website domain.
A project repo would serve it from `.../<repo>/app-ads.txt`, which AdMob does not
check. The user-site repo puts every file at the root.

## Play Console fields

- **Store listing → Developer website:** `https://babu17stark-hue.github.io/`
- **App content → Privacy policy:** `https://babu17stark-hue.github.io/privacy-policy.html`
- **Store listing → Contact email:** `babu17stark@gmail.com`

## Updating

`privacy-policy.html` and `app-ads.txt` are copies of the files in the game's
`public/` folder. After editing them there, copy them here, commit and push:

```powershell
Copy-Item ..\public\privacy-policy.html .
Copy-Item ..\public\app-ads.txt .
git add .
git commit -m "Update privacy policy"
git push
```

Note: this folder is its own git repo, nested inside the game folder. Do not
`git add` it from the game root if the game folder ever becomes a repo.


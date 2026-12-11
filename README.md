# Auto Raja developer site (GitHub Pages)

Hosts the privacy policy and `app-ads.txt` for Auto Raja at
**https://babu17stark-hue.github.io/**.

## Why the repo must be named `babu17stark-hue.github.io`

AdMob only reads `app-ads.txt` from the **root** of the developer website domain:
`https://babu17stark-hue.github.io/app-ads.txt`.

A project repo (`.../auto-raja-site/`) would serve it from
`https://babu17stark-hue.github.io/auto-raja-site/app-ads.txt`, which AdMob does
not check. The user-site repo name `babu17stark-hue.github.io` puts every file at
the root.

## Publish (one time)

From this `github-pages` folder, with your GitHub account already authenticated
(Git Credential Manager or a personal access token):

```powershell
git init
git add .
git commit -m "Auto Raja site: privacy policy + app-ads.txt"
git branch -M main
git remote add origin https://github.com/babu17stark-hue/babu17stark-hue.github.io.git
git push -u origin main
```

Create the empty public repo `babu17stark-hue.github.io` on GitHub first if it
does not exist. Then in the repo: **Settings → Pages → Source: Deploy from a
branch → main → / (root) → Save**.

## Verify

```powershell
Invoke-WebRequest https://babu17stark-hue.github.io/privacy-policy.html -UseBasicParsing | Select-Object StatusCode
Invoke-WebRequest https://babu17stark-hue.github.io/app-ads.txt -UseBasicParsing | Select-Object StatusCode, Content
```

Then in Play Console:

- **Store listing → Developer website:** `https://babu17stark-hue.github.io/`
- **App content → Privacy policy:** `https://babu17stark-hue.github.io/privacy-policy.html`
- **Store listing → Contact email:** `babu17stark@gmail.com`

## Keeping it in sync

`privacy-policy.html` and `app-ads.txt` are copies of the files in the game's
`public/` folder. After editing the policy in the game, copy it here again and
commit:

```powershell
Copy-Item ..\public\privacy-policy.html .
Copy-Item ..\public\app-ads.txt .
```

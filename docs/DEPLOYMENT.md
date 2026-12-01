# Deployment: publishing the site with GitHub Pages

The site is one static file, so GitHub Pages can host it with no build step.

Repository: https://github.com/YashCCCStrat/Banksia (public, default branch `main`)
Expected site address: https://yashcccstrat.github.io/Banksia/

## Turn it on (one time)

1. Open the repository on GitHub and choose **Settings**.
2. In the left menu choose **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to `main` and the folder to `/ (root)`, then choose **Save**.
5. Wait one to three minutes. The Pages screen then shows "Your site is live at ..." with the address above.

Command-line alternative (needs a token with repository admin rights):

```
gh api -X POST repos/YashCCCStrat/Banksia/pages -f "source[branch]=main" -f "source[path]=/"
```

## Check that it works

1. Open the address in a desktop browser. The intro screen should appear over a slowly moving view of the city.
2. Press **Start driving**, hold the up arrow, and confirm the car moves.
3. Drive into the pink beacon and confirm a card slides in from the right.
4. Open it on a phone and confirm the on-screen buttons appear.

## Updating the site

1. Edit `index.html` (and the documents if the numbers change).
2. Add an entry to `CHANGELOG.md` and, for a release, change the version heading and date.
3. Commit and push to `main`. Pages redeploys automatically within a minute or two. Browsers may cache the old version, so use a hard refresh (Ctrl or Cmd with Shift and R) if you do not see the change.

## Releases and tags (optional)

```
git tag -a v1.0.0 -m "Banksia Drive 1.0.0"
git push origin v1.0.0
```

Then create a release for the tag on GitHub. The compare links at the bottom of `CHANGELOG.md` assume tags named `v1.0.0`, `v1.1.0` and so on.

## Custom domain (optional)

In **Settings > Pages**, enter the domain under **Custom domain** and follow the DNS instructions GitHub shows. GitHub then creates a `CNAME` file in the repository. Turn on **Enforce HTTPS** when it becomes available.

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| The address shows a 404 page | Pages is not switched on yet, or the first build is still running. Check **Settings > Pages**, and the **Actions** tab for the "pages build and deployment" run. |
| 404 even after the build succeeds | The branch or folder is wrong. Use branch `main`, folder `/ (root)`, and confirm `index.html` is at the top level of the repository. |
| The address works but the page is blank with a message that the 3D engine could not load | The browser could not reach cdnjs. Check the connection, ad or script blockers, and any network filter. For a lasting fix, copy `three.min.js` (r128) into the repository and change the script tag to point to it. |
| The page loads but is very slow | The device has weak graphics. See the performance notes in [DOCUMENTATION.md](DOCUMENTATION.md#9-performance-notes). |
| Keys do nothing | Click once on the scene to give it keyboard focus. Make sure the intro screen has been dismissed with **Start driving**. |
| A change does not appear after pushing | Wait a minute for the deployment, then hard refresh. |

## Privacy and content notes for a public site

- The page contains no personal data. All survey content is fictional.
- It makes no network calls other than loading Three.js from cdnjs. It stores nothing in the browser.
- The repository is public, so anyone can read the source and these documents.

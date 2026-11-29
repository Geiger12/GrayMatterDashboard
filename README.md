# GrayMatter D365 Dashboard: Quick Setup

A one-page guide that helps GrayMatter coworkers open and set up the GrayMatter D365 Dashboard. It is a plain static page: no build step, no frameworks.

**Status:** draft for review. Made with AI. Have a qualified person check it before it is shared.

## What is in this folder

| File | What it is |
| --- | --- |
| `index.html` | The page. GitHub Pages serves this file. |
| `assets/` | The GrayMatter logos and screenshots. |
| `GrayMatter-D365-Dashboard.url` | A Windows shortcut file that opens the dashboard link. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Put it on GitHub Pages

1. Create a new repository. Make it **private**.
2. Upload everything in this folder to the repository root, including the `assets` folder and the hidden `.nojekyll` file.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save.
4. Wait a minute or two. The page address appears at the top of the Pages settings, in the form `https://<owner>.github.io/<repository>/`.
5. Send that address to your coworkers.

### Who can see it

GitHub Pages sites are public on the internet by default, even when the repository is private. The page names an internal tool and a contact person, so confirm with IT before you publish. If GitHub Enterprise Cloud is available, restrict Pages access to your organization. If it is not, host the page somewhere that already requires GrayMatter sign-in, such as SharePoint.

The page has no passwords or customer data. Keep it that way: every screenshot uses made-up sample data. Do not add screenshots from a real mailbox, calendar, Teams or OneNote.

## Change the dashboard link

The link appears in `index.html` and in `GrayMatter-D365-Dashboard.url`. Search both files for `5e9FsxQd5s5xe4HqYApDVU` and replace it with the new artifact ID.

## Notes

- The page asks coworkers to sign in to Claude and approve the Microsoft 365 connection. It does not store or collect anything.
- The Projects view uses sample data until D365 is connected. Update the page when that changes.
- Fonts (Montserrat and Open Sans) load from Google Fonts. Without a connection the page falls back to Segoe UI.

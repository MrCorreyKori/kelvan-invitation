# Mission केळवण

A six-screen Maharashtrian Kelvan invitation for Poornima and Jaysurya. Open `index.html` directly in a browser. The website has no build or install step. Google Fonts is optional and all visuals and interactions work offline.

## Configure the invitation

Edit the `event` object at the top of the script in `index.html`. It holds the names, event details, host list, dialogue, terms, and invitation copy.

- Leave `time` blank until the hosts provide it.
- Set `mapsUrl` only after verifying the restaurant's Google Maps link.
- Sharing uses the current HTTP(S) URL. Optionally set `shareUrl` to the final published URL so the share button also works when previewing the file locally. Offline file paths are never shared.
- If changing the couple or date, update the title and description metadata in the HTML head as well.

The confirmation is local to the current visit. The site stores and sends no RSVP.

The host section uses `assets/hosts-group.webp`. The chat uses square crops from that photo in `assets/nikita.webp`, `assets/rasika.webp`, and `assets/kori.webp`, in left-to-right order. The teasing popup uses `assets/hosts-illustration.png`.

## Vercel

1. Import the repository as a Vercel project and use the folder containing `index.html` as the root directory.
2. Select **Other** as the framework preset. Disable the Build Command and Install Command overrides, or leave the commands empty if Vercel prompts.
3. Use the project root (`.`) as the output directory and deploy.
4. Open the HTTPS deployment link on a phone to test native sharing. Desktop browsers may copy the link instead. If clipboard access is unavailable, a selectable link is shown.


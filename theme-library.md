# Theme Library

Open [Settings & Theme](https://thakol.io/dashboard/settings) as the workspace owner and choose **Appearance**. The **workspace default** stays in effect for every client without an assignment. A client is an application registration such as your web app or mobile app.

## Edit a theme safely

- **Theme** opens a saved theme. **+ New theme** starts from a blank design, Navy & lime, Daylight or a copy of an existing design. Name it and choose **Create theme**. New themes start private with no clients.
- **Design** edits auto-save as a private draft. Wait for **Draft saved** before leaving. If saving fails, use **Retry save**. Before discarding or reloading, copy any changes you need. **Preview live** and **Preview draft** compare versions without changing them.
- **••• → Duplicate** copies the current saved design and images. **Rename** changes only the name. **Delete** requires moving assigned clients first. You cannot rename or delete the workspace default.
- **JSON** lets you paste settings. **Apply JSON to preview** immediately starts a private auto-save. Upload images manually in Design.
- **Publish changes → Confirm publish** makes the saved draft live for the clients shown. **Client assignments** switches clients to the published version separately. Checked rows marked **Already assigned** need no action.

## Create a copy and use it for one app

1. Under **Theme**, select the design you want to copy. A saved draft opens first.
2. Choose **••• → Duplicate**, enter a unique name and confirm. The private copy includes the current images. Each workspace can have up to 50 named themes.
3. Edit the copy, or [paste JSON from your AI assistant](#paste-json-from-your-ai-assistant). Check the **Mobile** and **Desktop** previews. Automatic draft saving keeps changes private.
4. Choose **Publish changes → Confirm publish**. A new theme has no clients yet. Republishing an assigned theme updates all clients using it.
5. Open **Client assignments**. The name beside each registered client shows its current assignment. Select the clients you want to move and choose **Apply to selected clients**. This takes effect immediately and leaves unchecked clients alone.
6. Under **Hosted Login Branding → Preview for**, choose the client. Then start a fresh sign-in from that app and compare with an unassigned app.

For example, give a tournament website its own design while the mobile app continues using the default. To undo the change, choose **Workspace default** in **Theme**, select the website under **Client assignments**, then choose **Apply to selected clients**. To switch to another named theme, follow the same steps with that theme. Reassign every client before deleting a theme. Deletion removes that theme’s draft and history.

## Paste JSON from your AI assistant

[Install the Thakol skill](./ai-agents.md) and restart the assistant. Open your app project or share a screenshot with private details removed. Ask the assistant the following.

> Use the Thakol skill. Inspect my app’s UI or screenshot and return only a version 1 Thakol theme JSON object. Match the colors, heading font and corner radius. Check text and link contrast. Omit images, URLs, client IDs and assignments. I will upload files and publish manually.

Open **JSON**, paste the object and choose **Apply JSON to preview**. Check the preview before publishing. You can use **Copy current JSON** to transfer a palette to another theme or workspace. **Show current JSON** fills the box for manual copying. Both replace any text in the box.

**Upload images manually** in Brand images. Import keeps the current logo, favicon and background image. To replace one, choose a PNG, JPEG or WebP up to 5 MB. A background image can cover the page color. Remove it to see the solid color.

[Download the example](./theme-example.json) or paste this design.

```json
{
  "version": 1,
  "enabled": true,
  "canvas": "#081B30",
  "card": "#12355B",
  "text": "#E8EEF7",
  "button": "#B9F23C",
  "ink": "#081B30",
  "link": "#B9F23C",
  "mode": "dark",
  "font": "Outfit",
  "height": 60,
  "radius": 8,
  "heading": "Welcome to Matchday",
  "subtitle": "Sign in to manage your team"
}
```

The editor accepts a single JSON object up to 8,192 characters. Omitted fields keep their current values. Import enables Advanced appearance unless you supply `"enabled": false`. A partial update such as `{"version":1,"radius":16}` works too.

| Field | Value |
| --- | --- |
| version, enabled | Use the number 1 and a boolean |
| canvas, card | Page background and form background in #RRGGBB |
| text, link | Text and link colors in #RRGGBB, each at least 4.5 to 1 against card |
| button, ink | Button fill and button text in #RRGGBB, at least 4.5 to 1 against each other |
| mode | dark, light or auto. Auto uses a light card on light devices |
| font | Outfit, Inter or system-ui |
| height, radius | Integer logo height from 32 to 112 and corner radius from 0 to 32, in pixels |
| heading, subtitle | Plain text up to 64 and 120 characters respectively. No angle brackets or control characters |

Leave out files, URLs, client IDs, theme names, assignments, HTML, CSS and credentials. JSON cannot publish a design or change a client assignment.

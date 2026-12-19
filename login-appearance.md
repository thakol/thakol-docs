# Customize your hosted login

[Theme Library, client assignments and copyable AI JSON](https://github.com/thakol/thakol-docs/blob/main/theme-library.md)


Sign in as the **workspace owner**. Open [Settings & Theme](https://thakol.io/dashboard/settings) and check the workspace name. Clients inherit the workspace default unless assigned a published theme.

## Edit a theme safely

- **Theme** opens a saved theme. **+ New theme** starts from a blank design, Navy & lime, Daylight or a copy of an existing design. Name it and choose **Create theme**. New themes start private with no clients.
- **Design** edits auto-save as a private draft. Wait for **Draft saved** before leaving. If saving fails, use **Retry save**. Before discarding or reloading, copy any changes you need. **Preview live** and **Preview draft** compare versions without changing them.
- **••• → Duplicate** copies the current saved design and images. **Rename** changes only the name. **Delete** requires moving assigned clients first. You cannot rename or delete the workspace default.
- **JSON** lets you paste settings. **Apply JSON to preview** immediately starts a private auto-save. Upload images manually in Design.
- **Publish changes → Confirm publish** makes the saved draft live for the clients shown. **Client assignments** switches clients to the published version separately. Checked rows marked **Already assigned** need no action.

## Customize with your AI assistant

[Install Thakol instructions for your assistant](https://thakol.io/docs/ai-agents#install) or [view the skills on GitHub](https://github.com/thakol/thakol-ai-agents#install). Restart the assistant in your project. Open your project or provide a redacted screenshot.

> Use the Thakol skill. Inspect my app’s UI or screenshot and return only a version 1 Thakol theme JSON object. Match the colors, heading font and corner radius. Check text and link contrast. Omit images, URLs, client IDs and assignments. I will upload files and publish manually.

Installation provides instructions. It does not grant dashboard access. Sign in yourself if your assistant supports browser control. Never paste passwords, tokens or client secrets into the prompt. Use **Appearance → JSON → Apply JSON to preview**. Upload images manually.

**Hosted Login Branding** shows the published preview. **Appearance** reopens a saved draft when one exists. Choose **Preview live** to compare the published version. Review changes before choosing **Publish changes → Confirm publish**. Fallback settings are under **Hosted Login Branding → Fallback template, accent and image URLs**.

## Upload a logo

1. Choose **Appearance**. Drop a file on **Logo**, or use its file picker. Add a square **Favicon** for browser tabs.
2. Choose **Mobile** and **Desktop** to check the preview. A transparent, wide logo works well. Each file can be a PNG, JPEG or WebP up to 5 MB. Export SVG artwork as PNG first.
3. Wait for **Draft saved** to keep working privately, or choose **Publish changes → Confirm publish** to make the images public. You can publish a logo without enabling advanced appearance.
4. Start sign-in from your app in a private browser window. Verify the logo and tab icon on a fresh login page.

## Change colors, fonts and wording

Turn on **Advanced appearance**. Start with **Navy & lime** or **Daylight**, then adjust page, card, text, button, button text and link colors. Select the color mode before fine-tuning colors. Auto uses a light card and dark text on devices in light mode.

Set the heading, subtitle, heading font, logo height and corner radius. Leave the heading blank to keep the default translated title. Custom wording appears as entered. A background upload is displayed only with advanced appearance enabled. Keep passwords, personal details and private files out of branding.

If publishing is disabled, check the contrast message. Text against the card, links against the card and button text against the button each need at least 4.5 to 1 contrast. You can still save a draft.

## What do Page, Card and the presets change?

- **Page background** sets the background around the form. Remove a full-page background image to see the solid color. **Card background** sets the panel behind the fields.
- **Navy & lime** and **Daylight** are built-in starting palettes. Selecting one replaces the editor colors and mode. Customize the swatches afterward and publish when ready.
- **Auto** follows the device appearance. For the same custom dark background on every device, choose dark mode.
- Each theme has a published version, a private draft and one previous version. Select Workspace default to restore a client to its inherited design.

## Which button should I use?

| Goal | Where to go | What happens |
| --- | --- | --- |
| Keep a design private | Appearance → Design (edits auto-save) | The draft reopens next time. Visitors see the published version. |
| Go live | Appearance → Publish changes → Confirm publish | The design replaces the current version and clears the draft. |
| Undo a publication | Appearance → ••• → Restore previous version → Publish changes → Confirm publish | Restores one previous version when available. Restoring changes the private draft first. |
| Remove all overrides | Appearance → ••• → Reset to basic → Publish changes → Confirm publish | Uses your saved template, accent and image URLs again. |
| Use an existing image URL | Hosted Login Branding → Save Configurations | Saves public HTTPS URLs and fallback styling. Uploaded images take priority. Remove the upload in Appearance and publish to switch back to the URL. |

**Login Policies** controls sign-in methods and security. Leave it unchanged when editing the design. No application deployment or identity-provider changes are needed.

If an external image is missing, its host may block embedding on another site. Upload the image instead. If you see an old theme, check the workspace, confirm you published and start a new sign-in from the correct app.

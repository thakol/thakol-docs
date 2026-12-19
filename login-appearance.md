# Customize your hosted login

Sign in as the **workspace owner**. Open [Settings & Theme](https://thakol.io/dashboard/settings) and check the workspace name. All apps that use that workspace share its hosted login.

## Customize with your AI assistant

[Install Thakol instructions for your assistant](https://thakol.io/docs/ai-agents#install) or [view the skills on GitHub](https://github.com/thakol/thakol-ai-agents#install). Restart the assistant in your project. Replace the workspace name and sample colors in this request.

> Use the Thakol skill to customize my hosted login for [workspace]. Use #12355B for the card and #B9F23C for the button. Choose accessible text and link colors, check contrast and show both preview sizes. Save a draft only. If you cannot access the dashboard, give me the six hex colors to enter manually.

Installation provides instructions. It does not grant dashboard access. Sign in yourself if your assistant supports browser control. Never paste passwords, tokens or client secrets into the prompt. Otherwise enter the suggested values for Page, Card, Text, Button, Button text and Links under **Appearance → Advanced appearance**.

**Hosted Login Branding** shows the published preview. **Appearance** reopens a saved draft when one exists. Choose **Load live** to compare the published version. Review changes before choosing **Publish design**. Fallback settings are under **Hosted Login Branding → Fallback template, accent and image URLs**.

## Upload a logo

1. Choose **Appearance**. Drop a file on **Logo**, or use its file picker. Add a square **Favicon** for browser tabs.
2. Choose **Mobile** and **Desktop** to check the preview. A transparent, wide logo works well. Each file can be a PNG, JPEG or WebP up to 5 MB. Export SVG artwork as PNG first.
3. Choose **Save draft** to keep working privately, or **Publish design** to make the images public. You can publish a logo without enabling advanced appearance.
4. Start sign-in from your app in a private browser window. Verify the logo and tab icon on a fresh login page.

## Change colors, fonts and wording

Turn on **Advanced appearance**. Start with **Navy & lime** or **Daylight**, then adjust page, card, text, button, button text and link colors. Select the color mode before fine-tuning colors. Auto uses a light card and dark text on devices in light mode.

Set the heading, subtitle, heading font, logo height and corner radius. Leave the heading blank to keep the default translated title. Custom wording appears as entered. A background upload is displayed only with advanced appearance enabled. Keep passwords, personal details and private files out of branding.

If publishing is disabled, check the contrast message. Text against the card, links against the card and button text against the button each need at least 4.5 to 1 contrast. You can still save a draft.

## What do Page, Card and the presets change?

- **Page** sets the background around the form. Remove a full-page background image to see the solid color. **Card** sets the panel behind the fields.
- **Navy & lime** and **Daylight** are built-in starting palettes. Selecting one replaces the editor colors and mode. Customize the swatches afterward and publish when ready.
- **Auto** follows the device appearance. For the same custom dark background on every device, choose dark mode.
- The workspace currently has one published design, one draft and one prior publication. The same design applies to all its OIDC clients. Named personal presets and per-client assignments are not currently available.

## Which button should I use?

| Goal | Where to go | What happens |
| --- | --- | --- |
| Keep a design private | Appearance → Save draft | The draft reopens next time. Visitors see the published version. |
| Go live | Appearance → Publish design | The design replaces the current version and clears the draft. |
| Undo a publication | Appearance → Restore previous → Publish design | Restores one previous version when available. Use Load live to return to the current version before publishing. |
| Remove all overrides | Appearance → Reset to basic → Publish design | Uses your saved template, accent and image URLs again. |
| Use an existing image URL | Hosted Login Branding → Save Configurations | Saves public HTTPS URLs and fallback styling. Uploaded images take priority. Remove the upload in Appearance and publish to switch back to the URL. |

**Login Policies** controls sign-in methods and security. Leave it unchanged when editing the design. No application deployment or identity-provider changes are needed.

If an external image is missing, its host may block embedding on another site. Upload the image instead. If you see an old theme, check the workspace, confirm you published and start a new sign-in from the correct app.

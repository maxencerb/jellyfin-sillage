# Sillage for Jellyfin

A dark, responsive theme for Jellyfin Web. The stylesheet uses system fonts, your library artwork and Jellyfin’s own controls. It makes no external requests.

[Open the private preview](https://sillage-jellyfin-preview.brown-tulip-5540.chatgpt.site) · [Get the CSS](sillage.css) · [Mobile home](screenshots/mobile.jpg) · [Desktop details](screenshots/details.jpg) · [Mobile details](screenshots/mobile-details.jpg)

![The themed home screen in Jellyfin Web with sample titles](screenshots/desktop.jpg)

## Try it on your account

1. Select the **Dark** theme in Jellyfin Web. Save a copy of any CSS you use already.
2. Open [sillage.css](sillage.css) and use **Copy raw file**. You can also choose **Preview settings → Copy stylesheet** from the avatar menu in the preview.
3. In **Settings → Display → Custom CSS**, paste the entire file. Save and reload.
4. To get the wide feature shown above, open **Settings → Home** and move **Next Up** to the first position. Put **Continue Watching** and **Recently Added** next. Keep your preferred libraries accessible in the remaining rows.

The feature appears when there is an episode in Next Up. Move Next Up below another row at any time to switch back to regular cards. The arrows on desktop and a horizontal swipe on mobile change the featured episode.

For a server-wide installation, use **Dashboard → Branding → Custom CSS** instead. Avoid installing the same stylesheet in both places. To undo, restore your previous CSS and home order, then reload.

Keep this repository private. Jellyfin clients fetch CSS themselves, so a private GitHub URL cannot serve as a reliable CSS import. Paste the CSS again after an update. Never put a token in the CSS.

## Navigation and administration

On Jellyfin Web 12.4, use **Home** beside the server name on desktop. Below 900 pixels wide, one floating glass bar gives each tab an equal share of the space. It includes Home, your first movie and TV libraries if present, Dashboard for administrators, and Settings. Your other libraries remain in the menu.

The highlight slides between tabs. Turning on **Reduce Motion** in your device settings makes it switch instantly. The 10.11 and legacy layouts keep their original navigation controls.

- [Preview Settings](https://sillage-jellyfin-preview.brown-tulip-5540.chatgpt.site/#/settings) or see [the actual personal settings menu](screenshots/settings.jpg).
- [Preview Dashboard](https://sillage-jellyfin-preview.brown-tulip-5540.chatgpt.site/#/dashboard) or see [the actual dashboard with the optional stylesheet](screenshots/dashboard.jpg).

The [Jellyfin Web 12.4 dashboard](https://github.com/jellyfin/jellyfin-web/blob/v12.4/src/apps/dashboard/AppLayout.tsx) loads a separate theme and omits the Custom CSS component used in the [library](https://github.com/jellyfin/jellyfin-web/blob/v12.4/src/apps/modern/AppLayout.tsx). Pasting CSS in Branding styles the library and personal pages. For the admin screens, use [dashboard.css](dashboard.css) as an optional site-specific browser style.

1. Choose Dark as the dashboard theme under Settings → Display.
2. In your browser’s user stylesheet manager, create a style restricted to your own Jellyfin Web URL prefix, including the base path and ending in `/web/`.
3. Paste the contents of `dashboard.css`, save, and reload the dashboard. The style is scoped to the dashboard and its toolbar.
4. Disable that style to revert. The browser style applies only in browsers where you install it.

## Adjust the look

Edit the variables at the top of the file. The accent is controlled by `--sl-accent`, the card corners by `--sl-radius`, and the left and right margins by `--sl-edge`. If you change the accent, match the two Jellyfin primary and secondary color channel values to its RGB components.

## Preview and compatibility

The interactive preview uses the same stylesheet with a small sample library. The phone icon opens a narrow viewport. You can also [open the mobile preview directly](https://sillage-jellyfin-preview.brown-tulip-5540.chatgpt.site/?mobile). Open the avatar menu for Settings, Dashboard or Preview settings. Preview settings switches between the featured layout and standard rows. The sample forms illustrate the design and hold edits in memory. They do not configure a server. Playback shows a still image and simulated controls. Favorites and watch states stay in memory until you reload.

The screenshots in this repository were captured from Jellyfin Web 12.4 using local fixture data. Home, horizontal navigation and title details were also checked on 10.11.9 in desktop and mobile layouts. No live media server was connected.

- Use a current browser with CSS nesting and `:has()` support. The theme targets desktop and mobile Jellyfin Web layouts. Native clients that draw their own interface have separate themes.
- Artwork depends on your library. Jellyfin can request a small thumbnail for Next Up, so the enlarged image may be softer than in the preview. The standard rows keep the original proportions.
- Jellyfin can change selectors between releases. See [Jellyfin’s CSS guide](https://jellyfin.org/docs/general/clients/css-customization/) for installation details.

Sample artwork via [TMDB](https://www.themoviedb.org/) belongs to the respective rights holders. Jellyfin branding comes from [Jellyfin UX](https://github.com/jellyfin/jellyfin-ux) under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Sillage is an independent theme.

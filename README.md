# Sillage for Jellyfin

A dark, responsive theme for Jellyfin Web. The stylesheet uses system fonts, your library artwork and Jellyfin’s own controls.

[Get the CSS](sillage.css) · [Mobile home](screenshots/mobile.jpg) · [Desktop details](screenshots/details.jpg) · [Mobile details](screenshots/mobile-details.jpg) · [Settings](screenshots/settings.jpg) · [Dashboard](screenshots/dashboard.jpg)

## Install

Save a copy of any existing custom CSS. For the whole server, paste this line at the **top** of **Dashboard → Branding → Custom CSS**. To try it on just your account, use **Settings → Display → Custom CSS** instead. Choose one location, save and reload Jellyfin Web.

```css
@import url("https://cdn.jsdelivr.net/gh/maxencerb/jellyfin-sillage@main/sillage.css");
```

The import follows `main`. Each client needs access to [the stylesheet on jsDelivr](https://cdn.jsdelivr.net/gh/maxencerb/jellyfin-sillage@main/sillage.css). [CDN caching](https://github.com/jsdelivr/jsdelivr#caching) can delay updates. For a self-contained install, paste the complete contents of [sillage.css](sillage.css) in place of the import. Update that copy manually when you want a newer version.

## Match the screenshots

Select **Dark** in **Settings → Display**. Keep **Recently Added** in **Settings → Home** to feature new movies. The first movie library gets the wide carousel, followed by Continue Watching when available. Choose the row heading to browse the library, use the arrows on desktop or swipe on mobile.

![The themed home screen in Jellyfin Web with sample titles](screenshots/desktop.jpg)

To feature episodes instead, move **Next Up** to the first position. When there are no episodes in that row, the featured movies return automatically.

To undo, restore your previous CSS and home order, then reload.

## Navigation and administration

On Jellyfin Web 12.1 and 12.4, click the Jellyfin logo and server name to return home on desktop. Below 900 pixels wide, one floating glass bar gives each tab an equal share of the space. It includes Home, your first movie and TV libraries if present, Dashboard for administrators, and Settings. Your other libraries remain in the menu.

The highlight slides between tabs. Turning on **Reduce Motion** in your device settings makes it switch instantly. The 10.11 and legacy layouts keep their original navigation controls.

The [Jellyfin Web 12.4 dashboard](https://github.com/jellyfin/jellyfin-web/blob/v12.4/src/apps/dashboard/AppLayout.tsx) loads a separate theme and omits the Custom CSS component used in the [library](https://github.com/jellyfin/jellyfin-web/blob/v12.4/src/apps/modern/AppLayout.tsx). Pasting CSS in Branding styles the library and personal pages. For the admin screens, use [dashboard.css](dashboard.css) as an optional site-specific browser style.

1. Choose Dark as the dashboard theme under Settings → Display.
2. In your browser’s user stylesheet manager, create a style restricted to your own Jellyfin Web URL prefix, including the base path and ending in `/web/`.
3. Paste the contents of `dashboard.css`, save, and reload the dashboard. The style is scoped to the dashboard and its toolbar.
4. Disable that style to revert. The browser style applies only in browsers where you install it.

## Adjust the look

Edit the variables at the top of the file. The accent is controlled by `--sl-accent`, the card corners by `--sl-radius`, and the left and right margins by `--sl-edge`. If you change the accent, match the two Jellyfin primary and secondary color channel values to its RGB components.

## Compatibility

The screenshots use sample data in Jellyfin Web 12.1 and 12.4. The home carousel and title details were also tested on 10.11.9. On supported browsers, the desktop home rows reduce Jellyfin’s wheel movement while preserving the navigation arrows.

- Use a current browser with CSS nesting and `:has()` support. The theme targets desktop and mobile Jellyfin Web layouts. Native clients that draw their own interface have separate themes.
- Artwork depends on your library. The movie carousel uses each movie’s poster and the episode carousel uses Jellyfin’s Next Up thumbnails. Their sharpness depends on the image size requested by your client. The standard rows keep the original proportions.
- Jellyfin can change selectors between releases. See [Jellyfin’s CSS guide](https://jellyfin.org/docs/general/clients/css-customization/) for installation details.

Sample artwork via [TMDB](https://www.themoviedb.org/) belongs to the respective rights holders. Jellyfin branding comes from [Jellyfin UX](https://github.com/jellyfin/jellyfin-ux) under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Sillage is an independent theme.

# Firefox Hardening

Cross-platform Firefox profile settings focused on privacy and security, plus optional scripts for cleaning preferences from `prefs.js`.

## Firefox Preference Sources

Mozilla's [`all.js`](https://searchfox.org/firefox-release/source/modules/libpref/init/all.js) is the source of truth for shared default preferences. Firefox Desktop adds defaults in [`firefox.js`](https://searchfox.org/firefox-release/source/browser/app/profile/firefox.js), while static preferences are declared in [`StaticPrefList.yaml`](https://searchfox.org/firefox-release/source/modules/libpref/init/StaticPrefList.yaml). See Mozilla's [libpref documentation](https://firefox-source-docs.mozilla.org/modules/libpref/index.html) for how these defaults and profile `user.js` settings are loaded.

> [!NOTE]
> `all.js` is not a complete list of Firefox preferences. Check the Firefox-specific and static preference sources before treating a preference missing there as obsolete.

## Install and Maintain Preferences

1.  **Open your Firefox profile folder.**
    *   In Firefox, go to `Help` > `More Troubleshooting Information`.
    *   In the "Application Basics" section, find the "Profile Folder" line and click "Open Folder".

2.  **Backup your preferences.**
    *   It is highly recommended to back up your entire profile folder.
    *   At a minimum, you should back up your `prefs.js` file.

3.  **Copy the configuration files to your profile folder.**
    *   Copy `user.js` from this repository into your Firefox profile folder.
    *   If you plan to use the cleaner, copy the matching `prefsCleaner.bat` (Windows) or `prefsCleaner.sh` (Linux/macOS) there too. The scripts operate on the folder containing the script.

4.  **Run the cleaner when removing or changing managed preferences.**
    *   Close Firefox, then run `prefsCleaner.sh` on Linux/macOS or `prefsCleaner.bat` on Windows 10/11 from the profile folder.
    *   The cleaner backs up `prefs.js` and removes entries also present in `user.js`, allowing inactive preferences to return to their defaults.

> [!CAUTION]
> The cleaner rewrites `prefs.js`; keep a profile backup before using it. On Linux/macOS, `prefsCleaner.sh` checks for updates from the arkenfox repository at startup when `curl` or `wget` is available.

## Platform-Specific Recommendations

`user.js` is configured to work out of the box across Windows, macOS, and Linux—OS-specific settings for other platforms are harmlessly ignored by Firefox. Make platform-specific changes in the `MY OVERRIDES` section of `user.js`: uncomment to enable, comment out to revert to Firefox's default, or add an explicit override for Betterfox/Smoothfox settings. After commenting out a previously active preference, run `prefsCleaner.bat` or `prefsCleaner.sh` so `prefs.js` resets it to default.

### Windows

| Preference | Current State | Recommendation |
| --- | --- | --- |
| `network.file.disable_unc_paths` (`true`) | Enabled (`MY OVERRIDES`) | **Keep enabled** for security (blocks `\\server\share` UNC paths in `file://` URLs). Comment out only if you open SMB/network shares directly in Firefox. |
| `layout.word_select.eat_space_to_next_word` (`false`) | Enabled (`MY OVERRIDES`) | **Keep enabled** if you don't want double-clicking a word to select the trailing space (Windows default is `true`). Comment out to restore native Windows behavior. |
| `browser.privateWindowSeparation.enabled` (`false`) | Commented out | **Optional**: Uncomment to group Private windows with normal windows on the taskbar instead of giving them a separate icon. |
| `default-browser-agent.enabled` (`false`) | Enabled (`MY OVERRIDES`) | **Keep enabled** to stop the scheduled Default Browser Agent task from reporting your default browser or showing notifications. The task still runs, but exits immediately. |
| `toolkit.winRegisterApplicationRestart` (`false`) | Commented out | **Enable** if you don't want Windows to automatically relaunch Firefox after a reboot/update. |
| `geo.provider.ms-windows-location` (`false`) | Commented out | **Enable** if you grant geolocation to specific sites and want to block the Windows Location Service (Betterfox already blocks geolocation globally via `permissions.default.geo = 2`). |
| `gfx.font_rendering.cleartype_params.rendering_mode` (`5`) & `cleartype_level` (`100`) | Commented out | **Optional**: Enable for sharper natural-symmetric ClearType font rendering instead of the system default. |
| `widget.non-native-theme.win11.scrollbar.force-overlay-style` (`true`) | Commented out | **Optional (Windows 11)**: Enable for thin overlay scrollbars that expand on hover. |
| `widget.windows.uwp-system-colors.highlight-accent` (`true`) | Commented out | **Keep disabled** for privacy; enabling uses the Windows accent color for text selection highlight but exposes it to websites via CSS system colors. |
| `media.wmf.zero-copy-nv12-textures-force-enabled` (`true`) | Commented out | **Keep disabled** unless testing; forces zero-copy hardware video decoding on blocklisted GPUs/drivers, which can lower CPU usage but risks glitches or crashes. |
| `media.av1.enabled` (`false`) | Commented out | **Optional (older hardware)**: Enable on GPUs/CPUs without hardware AV1 decoding to save CPU and battery (sites fall back to VP9/H.264). |

### macOS

| Preference | Current State | Recommendation |
| --- | --- | --- |
| `browser.helperApps.deleteTempFileOnExit` (`true`) | Enabled (`MY OVERRIDES`) | **Keep enabled** to clean up temp files from downloads opened in external apps on exit (macOS default is `false`). |
| `widget.non-native-theme.use-theme-accent` (`false`) | Enabled (`MY OVERRIDES`) | **Keep enabled** for anti-fingerprinting (hides your macOS accent color from CSS `AccentColor`). Comment out if you prefer native macOS accent colors on form controls. |
| `geo.provider.use_corelocation` (`false`) | Commented out | **Enable** if you grant geolocation to specific sites and want to block macOS Core Location (Betterfox already blocks geolocation globally). |
| `media.av1.enabled` (`false`) | Commented out | **Enable on pre-M3 Apple Silicon and older Intel Macs** that lack hardware AV1 decoding, reducing CPU usage and battery drain (sites fall back to VP9/H.264). Leave commented out on M3 and newer. |

### Linux

| Preference | Current State | Recommendation |
| --- | --- | --- |
| `browser.tabs.searchclipboardfor.middleclick` (`false`) | Enabled (`MY OVERRIDES`) | **Keep enabled** to prevent middle-clicking the New Tab button from accidentally pasting/searching clipboard contents (Linux default is `true`). Comment out if you rely on this behavior. |
| `widget.non-native-theme.use-theme-accent` (`false`) | Enabled (`MY OVERRIDES`) | **Keep enabled** for anti-fingerprinting (hides your GTK/desktop accent color from CSS `AccentColor`). Comment out to match your desktop theme accent. |
| `apz.overscroll.enabled` (`true`) | Enabled (Smoothfox) | Matches Firefox's default (elastic overscroll bounce). Add `user_pref("apz.overscroll.enabled", false);` to `MY OVERRIDES` if you prefer standard non-bouncing scroll. |
| `geo.provider.use_geoclue` (`false`) | Commented out | **Enable** if you grant geolocation to specific sites and want to block the GeoClue service (Betterfox already blocks geolocation globally). |
| `media.av1.enabled` (`false`) | Commented out | **Optional (older hardware)**: Enable on GPUs/CPUs without hardware AV1 decoding to save CPU and battery (sites fall back to VP9/H.264). |

## Custom Stylesheets (`userChrome.css` & `userContent.css`)

The optional [`chrome/`](./chrome) directory contains modular CSS tweaks for Firefox's browser UI (`userChrome.css`) and built-in/web content (`userContent.css`).

### How to Enable

1.  Ensure `toolkit.legacyUserProfileCustomizations.stylesheets` is set to `true` (already enabled in `user.js`; set it in `about:config` if you aren't using `user.js`).
2.  Copy the `chrome` folder into your Firefox profile folder (alongside `user.js`).
3.  Restart Firefox. To disable individual tweaks, comment out their `@import` line in `chrome/userChrome.css` or `chrome/userContent.css`.

### What They Modify

*   **`chrome/userChrome.css`** (browser UI):
    *   `ui/bookmarks-toolbar.css`: Tightens bookmark item padding/margins on the bookmarks toolbar for a cleaner Nova layout, and adds vertical padding to bookmark highlights in compact mode. Applied only when `browser.nova.enabled` is enabled.
    *   `ui/screenshots.css`: Adjusts padding, spacing, and corner rounding on the Firefox Screenshots overlay buttons. Applied only when `browser.nova.enabled` is enabled.
    *   `ui/nova-pdf-zoom-popup.css`: Restyles the PDF.js zoom dropdown to match Nova's palette, rounded popup panel, and pill-shaped items instead of the legacy dropdown styling (scoped to the English `"Automatic Zoom"` label). Applied only when `pdfjs.enableNova` is enabled.
*   **`chrome/userContent.css`** (web pages & built-in PDF viewer):
    *   `content/epic-games-store.css`: Forces `image-rendering: auto` on `epicgames.com` and `store.epicgames.com` to fix jagged image scaling in Firefox.
    *   `content/nova-pdf-sidebar.css`: Fixes alignment and icon centering issues in the Nova PDF.js sidebar (Pages header, Views selector, Add File button, and outline toggles). Applied only when `pdfjs.enableNova` is enabled.
    *   `content/nova-pdf-toolbar.css`: Unifies the Nova PDF.js toolbar button sizing/spacing and combines the page number input and total page count into a single pill counter. Applied only when `pdfjs.enableNova` is enabled.

## Disclaimer

Modifying Firefox preferences can sometimes cause issues with certain websites or browser features. If you experience any problems, you can try to identify the problematic preference by commenting out sections of the `user.js` file. If all else fails, you can restore your `prefs.js` backup.

## Credits

*   The `user.js` file is based on the [Betterfox](https://github.com/yokoffing/Betterfox) project.
*   The `prefsCleaner.sh` and `prefsCleaner.bat` scripts were created by claustromaniac and are part of the [arkenfox/user.js](https://github.com/arkenfox/user.js) project.

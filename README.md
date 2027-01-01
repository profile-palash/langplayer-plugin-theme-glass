# Glass theme for LangPlayer

Clear liquid-glass colours with the Inter font. Colours and font only;
no code runs.

Variants: Light Glass (the default) and Dark Glass.
Glass used to be a variant of the Tokyo Night and Catppuccin themes; it
is now its own theme, so each theme stays purely itself. The main
background is a bit opaque tinted glass with a subtle gradient — no
image and no shapes — and panels, menus, and dropdowns stay near-opaque
so everything on them is clearly readable. Pick it in LangPlayer under
**Settings → Look → Theme add-on**, then choose the variant under it
(or under **Settings → Add-ons → Themes**). Choose **Default** there to
go back to the built-in look. The change applies at once, with no restart.

A theme changes colours and font only. Buttons, icons, layout, and corner
shape stay exactly as LangPlayer made them; the existing icons simply take
the theme colours. This add-on contains no code and no icons, and
LangPlayer never runs anything for a theme.

## Font

876,576 bytes: `fonts/Inter.ttf` is Inter (variable font),
from the official project at https://github.com/rsms/inter, copied from the Google Fonts
repository (`ofl/` folder). It is licensed under the SIL Open Font License
1.1; the full licence is in `FONT-LICENSE.txt`. Scripts the font does not
cover (for example Bangla) fall back to a font already on your computer.
Numbers and timecodes keep LangPlayer's system mono font so they stay aligned.

## Colours

Original colours inspired by the clear liquid-glass look of modern
macOS: translucent blue-grey surfaces over a mostly opaque tinted
background. Text, muted text, and accent colours were checked for
contrast on every surface, including menus and dropdowns over bright
and dark backdrops, so nothing fades into the glass.

## Licence

The theme manifest and docs are MIT licensed (see `LICENSE`). The font
keeps its own licence above.

## For developers

`python3 test_plugin.py` validates the manifest, colour contrast, and
package contents. `python3 make_release.py` builds the release zip and
`latest.json`. The theme contract is documented in LangPlayer's
`docs/PLUGINS.md`.

## Add-on contract

`plugin.json` declares this add-on's category, capabilities,
languages/hosts, sign-in needs, setup and settings schema version 2
for LangPlayer's pluggable add-on core. The older fields stay, so
LangPlayer 0.1.16 keeps working with it.

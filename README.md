# Test style

The colours, fonts and logos for documents, programs and websites.

A neutral look with no real branding. Copy this folder to start a new style.

A style can also have these in `style.toml`:

```toml
[background]
image = "background.jpg"

[watermark]               # a faint logo behind the cover, and for websites
light = "logo-symbol.png"
light_opacity = 0.06      # from 0 to 1; dark and dark_opacity are for dark pages

[colors_dark]             # for dark pages, with names you choose
page = "101820"
text = "F0F4F8"
```

and `symbol_black = "logo-symbol-black.png"` under `[logos]`. If there is an `.svg` file
with the same name beside a logo, projects get that too. Leave out `full` if the style
has no large logo.

`style.toml` holds the values. To give a change a version, commit it and add a
tag, such as `git tag v0.2.0`. A project gets it when its `smia.toml` names
that version. Other styles are not affected.

GitHub builds a report with every change. The PDF is at the bottom of the
workflow's page.

## License

MIT, in `LICENSE`. In projects made with smia, it can be used under the project's own
license, without the MIT notice.

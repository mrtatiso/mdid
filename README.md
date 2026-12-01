# .mdid

**Mark did a thing.**

A `.mdid` file packages a Markdown document together with its look and the assets
it needs, in a single file. Inside, it's an ordinary ZIP: rename it to `.zip` and
you'll find plain Markdown you can read anywhere.

## What's inside

    note.mdid
    ├── mimetype       ← identifies the file
    ├── content.md     ← header (look + metadata) and the Markdown body
    └── assets/        ← images and other files the document uses

The header is a small block of YAML at the top of `content.md`:

    ---
    mdid: 1
    title: "notes on monospace type"
    date: "2026-11-27T10:00:00-06:00"
    theme:
      bg: "#ffe94d"
      ink: "#111111"
    ---

    # notes on monospace type

    every letter takes the same space.

## Principles

- **Plain text first.** The body is standard Markdown. A viewer that knows nothing
  about `.mdid` still shows the whole content; it only loses the styling.
- **Describes, never executes.** No scripts, no CSS, no HTML. Style is a closed
  vocabulary of named values (hex colors, font names, a few layouts) that each tool
  renders its own way. Opening a `.mdid` from a stranger is as safe as opening a `.txt`.
- **Self-contained.** Everything the document needs is inside the file. A `.mdid`
  never loads anything from the network: it works offline and nobody can tell when
  it was opened.
- **Stable output.** The same document always produces the same bytes, so files
  that didn't change never show up as modified.

## Two kinds of file

- **Entry:** one document (`content.md` + `assets/`).
- **Profile:** a collection of entries plus a cover page that arranges them
  (`profile.md` + `entries/` + `assets/`).

## What .mdid is not

- Not HTML, and not a website builder.
- Not a way to ship code or arbitrary styling.
- Not tied to one app: any tool that follows the spec can read and write it.

## Status

Early draft. Format version `1`.

Media types (not yet registered):
`application/vnd.mdid.entry+zip`, `application/vnd.mdid.profile+zip`.

Coming next:

- [ ] `SPECS.md` — the full format rules
- [ ] `examples/` — sample files, valid and invalid
- [ ] `lang/` — editor support for VS Code

## License

Apache 2.0, see `LICENSE`. The specification will be published under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Anyone may implement the format without permission or fees.

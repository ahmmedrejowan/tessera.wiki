# How a library is stored

A library is an ordinary folder. You can open it in Finder or Explorer, copy it to another
computer, back it up with anything, and read every file in it without Tessera.

```
My Library/
├── tessera-library.json        # what this folder is: an id, a name, when it was made
├── packs/
│   ├── Mini Arcade/
│   │   ├── pack.json           # the record: name, licence, source, tags, proof
│   │   ├── original/           # your download, exactly as it came
│   │   │   └── kenney_mini-arcade.zip
│   │   └── licence/            # the licence files and proof kept with it
│   └── 1 Bit Platformer Pack/
│       └── ...
├── collections/                # one file per collection
│   └── favourites.json
└── bin/                        # what you deleted, waiting
```

## pack.json

Everything Tessera knows about a pack, in a form you can read:

```json
{
  "format": 1,
  "id": "c0a8f2e1-4d7b-4a3e-9f10-6b2d8e5c1a44",
  "name": "Mini Arcade",
  "status": "library",
  "licence": { "id": "CC0-1.0", "attribution": null, "proof": ["License.txt"], "notes": "" },
  "licences": [{ "path": "Extras/logo.png", "licence": { "id": "CC-BY-4.0" } }],
  "source": { "site": "kenney", "url": "https://kenney.nl/assets/mini-arcade", "creator": "Kenney" },
  "tags": ["arcade", "low poly"],
  "addedAt": "2026-09-24T02:14:09.412Z"
}
```

`status` is `library` or `inbox`; a pack in the inbox is the one waiting in Review.

## What is not in the library folder

The index, the previews and your settings live in Tessera's own data folder, because they are
about this computer rather than about the library:

- macOS: `~/Library/Application Support/Tessera`
- Windows: `%APPDATA%\Tessera`
- Linux: `~/.config/Tessera`

The index is a SQLite file per library. It holds nothing that is not in the library folder, so it
can be deleted at any time: Tessera builds it again, and does so by itself if it ever will not
open.

## Doing things by hand

You can. Move a pack folder, edit a `pack.json`, drop files into `original/`. Tessera watches the
folder and notices; if something looks stale, Settings, Previews and index, Read the library again.

Two things to keep in mind: a pack's `id` is what collections and games refer to, so keep it when
you copy a pack folder about; and `original/` is meant to hold the download as it came, which is
what makes the licence claim checkable later.

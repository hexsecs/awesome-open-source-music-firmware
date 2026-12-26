# Contributing

Thanks for helping keep this list accurate. It is curated, not exhaustive — a smaller list with verified licenses and install paths beats a long list of links.

## What belongs here

A project belongs in the main list if **all** of these are true:

1. **It runs on music hardware** — a groovebox, sampler, synth, drum machine, or controller — as firmware, an on-device platform, a plugin for one of those platforms, or the official SDK for building them.
2. **The source is public** in a repository anyone can read.
3. **The license is clear** and stated in the repository. Open source licenses go in the main sections; source-available licenses with use restrictions go in the source-available section, with the restrictions named.
4. **Closed components are disclosed.** Binary engines, closed SDKs, required ROMs, and similar get flagged in the entry, not omitted.

## What does not belong here

- Closed-source firmware, paid firmware, or binaries without source.
- Patchers that only modify a manufacturer's closed firmware image (they may sit in Pending verification while licensing is checked).
- Desktop editors, preset/sample packs, and file converters, unless they are the installer or SDK for on-device code.
- Physical mods, add-on hardware, and circuit bending.
- Projects with no license file or unclear licensing — suggest them for Pending verification instead.
- Anything that requires distributing a manufacturer's copyrighted firmware or ROMs.

## How to suggest an entry

Open an issue or a pull request with:

- Project name and repository link.
- Device(s) it runs on, with exact model names.
- Type: Firmware, Platform, Plugin, or SDK — and Official or Community.
- License, exactly as stated in the repository (link to the license file).
- Any closed components, required stock firmware version, or bring-your-own-ROM requirements.
- Install method and, importantly, **how to get back to stock firmware**.
- One or two sentences on what it does. No marketing copy, no star counts, no release dates — those go stale.

## Entry format

```markdown
- [Project Name](https://github.com/owner/repo) — Community · Firmware · GPL-3.0. What it does, in one or two sentences. ⚠️ Closed component: what ships as a binary, if anything.
```

Keep entries alphabetical within a device section, except that an official SDK/firmware may come first where it is the foundation others build on.

## Corrections

License changed, project archived, install path broken, entry miscategorised? Open an issue with a link to the evidence. Accuracy fixes are as welcome as new entries.

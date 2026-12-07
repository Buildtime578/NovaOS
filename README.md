# NovaOS

A custom, bootable gaming-console OS project. NovaOS starts from the Bazzite Deck image so the first milestone inherits its tested Steam Gaming Mode, Gamescope session, Proton support, and rollback/update foundation. The custom NovaOS launcher, settings UI, and branding will be layered on in later milestones.

## Important: first build is a foundation

This starter currently builds a NovaOS-named image based on Bazzite Deck. It does **not** yet contain a bespoke home screen. Building a reliable bootable base first avoids replacing the working gaming session before the custom interface exists.

## Hardware target

- x86_64 desktop PC
- AMD graphics
- Controller-first living-room setup

Older AMD Polaris cards may need extra testing in Gamescope. Test from a USB installer before installing to an internal drive.

## Build with GitHub Actions

1. Create a new **public or private** GitHub repository.
2. Upload the contents of this folder to the repository's `main` branch.
3. Open **Settings → Actions → General** and allow workflows to run.
4. Open the **Actions** tab and run **Build NovaOS**.
5. When it completes, the image will be published to GitHub Container Registry under:
   `ghcr.io/YOUR_GITHUB_USERNAME/novaos:latest`

The workflow uses BlueBuild's GitHub Action. The first build can take a while.

## Generate a bootable installer ISO

After the image has been published, use a Fedora Atomic / BlueBuild-capable Linux environment with BlueBuild CLI installed, then run:

```bash
bluebuild generate-iso --iso-name novaos.iso image ghcr.io/YOUR_GITHUB_USERNAME/novaos:latest
```

The ISO is created in the current working directory. Write it to a USB drive with Fedora Media Writer or another image writer.

**Do not install it over your Windows drive unless you intentionally want to erase Windows.** Boot the USB first and test Wi-Fi, audio, display output, controller input, sleep/resume, and game performance.

## Development milestones

1. **Bootable base** — Bazzite Deck foundation, Steam Gaming Mode, rollback.
2. **NovaOS identity** — boot splash, wallpaper, colors, system name.
3. **Custom console UI** — Home, Library, Store shortcuts, Settings, quick panel.
4. **Controller navigation** — focus states, D-pad/stick navigation, gamepad shortcuts.
5. **System integration** — launch games, desktop mode, updates, audio/network controls.

## References

- Bazzite Gaming Mode: https://docs.bazzite.gg/Handheld_and_HTPC_edition/Steam_Gaming_Mode/
- Bazzite FAQ and image variants: https://docs.bazzite.gg/General/FAQ/
- BlueBuild recipes: https://blue-build.org/reference/recipe/
- BlueBuild ISO generation: https://blue-build.org/how-to/generate-iso/

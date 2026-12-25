# william-ricchiuti/homebrew-tap

Homebrew casks for William Ricchiuti's apps.

## Notes Backdrop

[Notes Backdrop](https://github.com/william-ricchiuti/notes-backdrop) turns your notes into your
Mac's desktop wallpaper: every note is a dot and every link between notes is a line. It's free,
needs macOS 13 or later, and is a 1.0 beta.

    brew trust --cask william-ricchiuti/tap/notes-backdrop
    brew install --cask william-ricchiuti/tap/notes-backdrop

The first command tells Homebrew you trust this one cask, which Homebrew 7 and later ask for.

The app updates itself, so `brew upgrade` leaves it alone. To remove it, run
`brew uninstall --cask notes-backdrop`. Add `--zap` to remove its settings and caches too.

If you already have the Mac App Store version, use one or the other: both would draw a wallpaper.

It was called Constellate, and Vault Wallpaper before that. There is no cask under those names.

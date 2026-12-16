# labratstest builds

Builds of **labratstest**, a co-op game about four lab rats in test chambers. The source is private; this repo
only holds the builds.

## Play

1. Download the newest zip from [Releases](https://github.com/mihaps/labratstest-builds/releases):
   `labratstest_editor_vN.zip` (puzzle maker and editor, singleplayer) or `labratstest_vN.zip` (multiplayer).
2. Unzip it anywhere and run `labratstest.exe`.

After that you never need to download it again: the game checks this repo when it starts and updates itself
(a few hundred KB). Press Esc on the update screen to skip. Only a new engine version needs a fresh zip, and
the game tells you when.

## For the builders

`editor.json` and `main.json` say which version is newest for each build; the game reads them. They're written
by `tools/publish.ps1` in the source repo, along with the release.
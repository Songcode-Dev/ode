# Contributing

Ode is meant to grow with the people who use it. Songcode maintains it, and anyone can suggest where it goes next.

Found a gap, a mistake or something two readers could take differently? Open an issue. A short song that shows it is the best bug report.

- **Fixes to the text** are welcome as pull requests.
- **Changes to the language** start as an issue. An accepted change is written here first, with a new version and a line in the [changelog](CHANGELOG.md), and Songcode's reader follows it.
- **The files in `conformance/`** are played by Songcode's reader and written by a script, so a pull request that edits one by hand can't be merged. Suggest the song in an issue.

## This repo comes first

Ode is defined here and nowhere else. Songcode's docs, its MCP servers, its API and the checks on its reader all read this repo. A change merged to `main` goes out to them within minutes, once Songcode's checks pass with it: every word in the spec has to be one its reader knows, every example has to read clean, and every song in `conformance/` has to play the notes in its file. Until they pass, Songcode stays on the last version that did.

A song that played yesterday plays the same way in the next version. We don't take back what a song means.

By sending a change you agree that it can be published under the licenses of this repo: [CC BY 4.0](LICENSE) for the text and [MIT](LICENSE-CODE) for songs and code.

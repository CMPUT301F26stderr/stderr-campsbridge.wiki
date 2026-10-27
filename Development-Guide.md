## Start here

Follow the [README getting-started instructions](https://github.com/CMPUT301F26stderr/stderr-campsbridge#getting-started) for Android Studio, the SDK/JDK versions, build variants, and running the app. The ordinary debug build opens the offline demo without Firebase configuration. Cloud and emulator setup is described in [firebase/README.md](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/firebase/README.md).

Use [Team contributing](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Team-Contributing) for issue ownership, personal branches, reviews, merging, and synchronization. See [Testing and demo](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Testing-and-Demo) for verification commands and test ownership.

## UML diagrams

Use [UML notation](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Notation) for the shared lecture-based style, visual examples and expandable draw.io XML templates. [UML packages](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Packages) defines the diagram scopes and deliverables.

## Install local hooks

Run `nix develop` to enter the development shell. It includes pre-commit, Python, Go, Java, Gitleaks, and ktlint 1.8.0. The formatter and hooks use the shared `.editorconfig`: four-space indentation, a 100-character column limit, and expression bodies on a separate line. Pre-commit manages its own hook environments, so the first installation still downloads their dependencies.

Without Nix, install the pinned runner with `uv tool install pre-commit==4.6.2` or `pipx install pre-commit==4.6.2`. Make Java available on `PATH` for Kotlin checks; the project's JDK 25 works. For the format command, install [ktlint 1.8.0](https://github.com/ktlint/ktlint/releases/tag/1.8.0) on `PATH`; hooks download and verify the same release automatically.

After cloning, run from the repository root:

```bash
pre-commit install --install-hooks
```

Hooks check staged files for whitespace, final newlines, valid YAML/JSON/TOML, conflict markers, oversized files (over 1 MiB), secrets, and Kotlin formatting. Markdown hard line breaks are preserved. Whitespace, newline, and Kotlin hooks may fix files; review and stage those changes before retrying the commit. Hooks never stage files automatically.

## Kotlin formatting

Format all tracked and untracked Kotlin sources and Gradle scripts, excluding ignored build outputs:

```bash
bash scripts/format-kotlin.sh
```

Check the same files without changing them:

```bash
bash scripts/format-kotlin.sh --check
```

Use the ktlint integration in Android Studio with the pinned version and shared `.editorconfig`. Disable competing Kotlin formatters. Compose component names are allowed. Remove comment-only file exceptions from `.editorconfig` when the corresponding integration files are implemented.

Every explicitly declared Kotlin class and function needs concise KDoc, including overrides, private helpers, composables, and tests. Keep screen content driven by state and callbacks, use shared Material 3 components, and respect the package [ownership boundaries](https://github.com/CMPUT301F26stderr/stderr-campsbridge/blob/main/app/src/main/java/io/github/CMPUT301F26stderr/campsbridge/OWNERSHIP.md).

## File and secret checks

For a full checkout audit, including secrets in files that are not staged:

```bash
pre-commit run --hook-stage manual --all-files
```

Manual audits check Kotlin without modifying it, but whitespace and newline hooks can update files. Review the resulting diff.

CI checks YAML/JSON/TOML syntax, conflict markers, and file size in the PR/push diff, and scans the entire checkout for secrets. Manual workflow runs check all tracked files. Run the same file checks with:

```bash
nix develop .#hooks --command bash scripts/check-hooks.sh
```

CI file checks omit Kotlin formatting, whitespace, and final-newline checks. Keep local SDK paths, signing keys, credentials, and generated build outputs out of commits.

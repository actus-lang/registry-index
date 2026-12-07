# Actus package registry index

This repository is the source of truth of the Actus package registry at
`https://packages.actus-lang.org` (ADR-0139, ADR-0142 of
[actus-lang/actus](https://github.com/actus-lang/actus)). Its history is the
record of who published what, when, and from which commit. The code that checks
and uploads publications is in [actus-lang/registry](https://github.com/actus-lang/registry).

## What is here

- `config.json`: the download template of archives and the registry compiler.
- `index/<owner>/<name>`: one line per published version.
- `owners/<owner>`: the package names of an owner.
- `accounts/<owner>`: the numeric GitHub account id of the owner.
- `sources/<owner>/<name>`: the numeric id of the repository a package is built from.
- `provenance/<owner>/<name>/<version>.json`: the commit a version was built from.
- `stores.json` and `.github/`: how the registry is stored and checked.

Every record is compact JSON on one line, with its keys in alphabetical order and
a newline at the end.

## Publishing a version

1. In the package, set `[package] repository` in `Actus.toml` to its GitHub
   repository, commit everything, and tag the commit `v<version>` (or
   `<directory>/v<version>` for a package below the root of its repository).
   Push the commit and the tag.
2. Run `actus publish --package <owner>/<name>`. It checks the package and writes
   `index/`, `owners/` and `provenance/` files to its output directory. The
   archive it writes there stays with you: the registry builds its own.
3. On the first publication of an owner, add `accounts/<owner>`:
   `{"id":<id>,"kind":"user","provider":"github"}`, with the id from
   `gh api users/<owner> --jq .id` (`"kind":"organization"` and a
   `"publishers"` list of account ids for an organization). On the first
   publication of a package, add `sources/<owner>/<name>`:
   `{"provider":"github","repository_id":<id>}`, with the id from
   `gh api repos/<account>/<repository> --jq .id`.
4. Open a pull request to this repository with those files and nothing else.
   One pull request publishes one version.

The check `verify` confirms that you may publish for the owner, that the
repository and the tag belong to it, and that the registry, building the
package from the recorded commit, gets the same index line byte for byte. A
maintainer reviews and merges. After the merge the registry builds the archive
again and uploads it; a published archive can never be changed or deleted.

This line is a test of the publication check and is never merged.

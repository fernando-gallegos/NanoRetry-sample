# Contributing to NanoRetry

Thanks for helping! Small fixes and big ideas are both welcome.

## Before you start
- Search [existing issues](../../issues) to avoid duplicates.
- For anything bigger than a small fix, open an issue first so we can agree on the approach before you spend time.

## Set up
```bash
git clone https://github.com/<your-fork>/NanoRetry.git
cd NanoRetry
dotnet build
dotnet test
```
Requires the .NET 8 SDK or later.

## Making a change
1. Create a branch: `git checkout -b fix/short-description`.
2. Keep the change focused: one topic per pull request.
3. Add or update tests. Run `dotnet test` and `dotnet format`.
4. Update the README or XML docs if behavior changes.
5. Open a pull request using the template.

## Commit messages
Short imperative subject (max ~70 chars), e.g. `Fix jitter overflow on long delays`. Add detail in the body if needed.

## Code style
Follow `.editorconfig`. Public APIs need XML doc comments.

## Review
A maintainer will reply within about 7 days. Please be patient; this is a volunteer project.

## Reporting bugs and requesting features
Use the issue forms. For vulnerabilities, do **not** open a public issue; see [SECURITY.md](SECURITY.md).

By contributing you agree your work is licensed under the project license and you follow the [Code of Conduct](CODE_OF_CONDUCT.md).

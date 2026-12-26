# Choosing a license (plain-language guide)

*Not legal advice. Without a license, others have no right to use your code. Pick one before you publish.*

## Quick decision

| You want... | Choose |
|---|---|
| Anyone can use it, even in closed products; minimal text | **MIT** |
| Same, plus an explicit patent grant | **Apache-2.0** |
| Changes to your files must stay open, but can be linked from closed apps | **MPL-2.0** |
| Any derivative/distributed software must also be open | **GPL-3.0** (or AGPL-3.0 if used over a network) |
| Give it away with no conditions | **Unlicense / CC0** |
| Docs, images, text (not code) | **CC BY 4.0** |

## For NanoRetry (this sample)
A tiny helper library meant for wide adoption in any .NET app → **MIT**. Copy the text from https://choosealicense.com/licenses/mit/ into `LICENSE`, put the year and your name.

## Steps
1. Put the full license text in a file named `LICENSE` at the repo root.
2. Set `<PackageLicenseExpression>MIT</PackageLicenseExpression>` in the .csproj (SPDX id).
3. Mention it in the README.
4. If you accept contributions, they come under the same license (stated in CONTRIBUTING).

## Guía en español (breve)
- ¿Quieres que lo use cualquiera sin trabas? MIT.
- ¿Quieres protección de patentes? Apache-2.0.
- ¿Quieres que todo derivado siga siendo abierto? GPL-3.0.
- Sin licencia, nadie puede legalmente usar tu código. Pon el archivo `LICENSE` antes de publicar.

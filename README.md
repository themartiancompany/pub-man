[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (----------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025, 2026)
[comment]: <> (            Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (----------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the)
[comment]: <> (GNU Affero General Public License as published)
[comment]: <> (by the Free Software Foundation, either version)
[comment]: <> (3 of the License.)

[comment]: <> (This program is distributed in the hope that it)
[comment]: <> (will be useful, but WITHOUT ANY WARRANTY;)
[comment]: <> (without even the implied warranty of)
[comment]: <> (MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.)
[comment]: <> (See the GNU Affero General Public License)
[comment]: <> (for more details.)

[comment]: <> (You should have received a copy of the)
[comment]: <> (GNU Affero General Public License)
[comment]: <> (with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)

# Ur application store `pub` publishing program manuals

The [`pub` Ur application store publishing program](
  https://pub.humaninstrumentalityproject.org)
manuals.

You can browse the manuals in HTML on this
repository's
[Github Pages](
  https://themartiancompany.github.io/pub-man).

## Installation

The manuals in this source repo
can be installed from source using GNU Make.

```bash
make \
  install
```

The `pub` program is part of the uncensorable
and undeletable
[Ur](
  https://github.com/themartiancompany/ur)
user repository and application store as
`pub`.
The source code is published on the
[Ethereum Virtual Machine File System](
  https://github.com/themartiancompany/evmfs)
so it can't possibly be taken down.

To upgrade `pub` from `ur` just type

```bash
ur \
  pub
```

A censorable HTTP Github mirror of the recipe published there,
containing a full list of the software dependencies needed to run the
tools is hosted on
[pub-ur](
  https://github.com/themartiancompany/pub-ur).
Be aware the mirror could go offline any time as Github and more
in general all HTTP resources are inherently unstable and censorable.

A package stub has also been released on NPM as `publishing-program` and
can be installed with

```bash
npm \
  install \
    publishing-program
```

## License

These manuals are released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.

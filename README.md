<div align="center">

<h1>Arturo Nightly</h1> 

#### Automated nightly builds for the [Arturo programming language](https://github.com/arturo-lang/arturo).

![License](https://img.shields.io/github/license/arturo-lang/nightly?style=for-the-badge) [![Build Status](https://img.shields.io/github/actions/workflow/status/arturo-lang/nightly/publish.yml?branch=master&style=for-the-badge)](https://github.com/arturo-lang/nightly/actions) 
</div>

---

## Download

Visit [Releases](https://github.com/arturo-lang/nightly/releases) to download the latest nightly build for your platform.

## Available Builds

| Platform | Architectures | Build Types |
|----------|--------------|-------------|
| **Linux** | amd64, arm64 | standard, ui, legacy, ui-legacy |
| **macOS** | amd64, arm64 | standard, ui |
| **Windows** | amd64, arm64 | standard, ui |
| **FreeBSD** | amd64, arm64 | standard, ui |
| **Web** | js | standard |

> [!TIP]
> **UI** (`-ui`) builds come with everything UI-related too (`webview`, dialogs & clipboard): on Linux & FreeBSD, they need GTK/WebKit
>
> **Legacy** (`-legacy`) builds (Linux only) are for older systems: built against an older glibc (2.28) - and, with UI, WebKit 4.0 (e.g. Ubuntu 22.04, Debian 10, RHEL 8)

-----------------------------

License
------------------------------

MIT License

Copyright (c) 2019-2025 Yanis Zafirópulos (aka Dr.Kameleon)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Wireprobe is a browser DevTools extension for Laravel Livewire. It shows a Livewire app from the
inside: its components and their live state, every event, a timeline of commits, and each
request with what it changed. For Livewire 3 and 4, in Chrome, Edge and Firefox.

Free and open source, under the MIT licence. The extension asks the browser for no permission,
and nothing it reads leaves your browser.

| | |
|---|---|
| [wireprobe](https://github.com/wireprobe/wireprobe) | The extension and its documentation. |
| [companion](https://github.com/wireprobe/companion) | The server package of Wireprobe, an optional Laravel package. It measures each Livewire request on the server and hands the result to the extension: queries, lifecycle timings and effects, in the panel's Server tab. |
| [wireprobe.dev](https://wireprobe.dev) | The site, with the [privacy page](https://wireprobe.dev/privacy/). |

## Install

**The extension** is in the
[Chrome Web Store](https://chromewebstore.google.com/detail/dhilkkojoefhemjjpbfgimelhdkiikbe)
and at [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/wireprobe/).
Each [release](https://github.com/wireprobe/wireprobe/releases) also carries the builds the
stores receive, and
[Installation](https://github.com/wireprobe/wireprobe/blob/main/docs/installation.md) says how
to load one.

**The companion** is installed in a Laravel application:

```bash
composer require --dev wireprobe/companion
```

Wireprobe is an independent project and an original work. It is not affiliated with Laravel or
Livewire.

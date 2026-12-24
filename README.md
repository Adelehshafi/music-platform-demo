# Music Platform Demo

A clickable music streaming product, from the listener's player to the admin panel.

**[Open the live demo](https://adelehshafi.github.io/music-platform-demo/)** · [Persian version](https://adelehshafi.github.io/music-platform-demo/?lang=fa)

> **Status:** Client-side interactive demo. No live backend or payments connected. Artists, numbers, and prices are samples. Sign-in, payments, and track downloads are simulated.

[![Home page with a player bar, sidebar, and featured track](docs/home.jpg)](https://adelehshafi.github.io/music-platform-demo/)

## The business problem

A music service has to keep playing while people browse, help them find something that fits, and make each plan's limits clear. The people who run it also need to manage tracks, users, and support without calling a developer.

## Try it in 60 seconds

1. Press **Test guide** to open five shortcuts and a full tour.
2. Play a track, then change pages. The player keeps going.
3. Combine genre, mood, and format filters, then copy the address.
4. Switch between **Guest**, **Free**, and **Pro** and compare the download options.
5. Open the admin panel and create a backup file.
6. Switch to Persian with the **فا** button.

## Architecture and edge cases

| Problem or failure | How the demo handles it | Production pattern |
| --- | --- | --- |
| Changing pages stops the music | The player sits outside the page content | Persistent app shell with a shared playback state |
| One filter set has many addresses | Filters always appear in the same order | Canonical URLs handled by the server |
| YouTube is blocked | A sample track generated in the browser takes over | Licensed audio from your own storage or CDN |
| A guest tries a paid download | Options follow the selected plan | Plan checks on the server and expiring download links |
| A non-technical owner needs a backup | One button downloads the sample database | Scheduled, encrypted backups with restore tests |

## Flow

```text
Filters --> One ordered address --> Track list --> Play
                                                    |
Access level (Guest / Free / Pro)                   v
        |                               Persistent player + queue
        v                                           |
Download options                           source blocked?
                                                    |
                                                    v
                                          Generated sample track
```

## Security, accessibility, and scope

| In this browser demo | Added by a production backend |
| --- | --- |
| The catalog and users are sample data | API, database, and licensed media storage |
| Access levels change with a switch | Sign-in and plan checks on the server |
| Payments and downloads are simulated | Verified payments and signed download links |
| Changes stay in this browser | Rate limits, secret storage, and monitoring |

The demo has not had a formal accessibility or security audit.

## Screens

| Track page | Admin panel |
| --- | --- |
| ![Track page with a live equalizer](docs/track.jpg) | ![Admin overview with charts](docs/admin.jpg) |

## Local preview

1. Download the repository and open `index.html` in a browser. No build step is required.
2. To host it, publish the repository with GitHub Pages.

## Related demos and contact

[AdMetrics AI Pro](https://adelehshafi.github.io/admetrics-ai-pro/) is another operations console. [Aurelia Atelier](https://adelehshafi.github.io/aurelia-atelier/?lang=en) is another bilingual product interface.

To discuss a similar project, see [github.com/Adelehshafi](https://github.com/Adelehshafi).

## License

The code is available under the [MIT License](LICENSE). Fonts and media keep their own licenses.

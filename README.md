# are-you-late

Has my regional train left the previous stations yet? How late is it? A tiny phone-first page that answers that for one morning train and one return train.

> Personal, unofficial project. Data comes from [ViaggiaTreno](http://www.viaggiatreno.it) and may be incomplete or late. Not affiliated with Trenitalia.

## Status

Live at **https://mirkogibin.github.io/are-you-late/**, in daily use for the owner's own trains. Bugs, ideas and decisions are tracked in [Issues](https://github.com/MirkoGibin/are-you-late/issues), following the [way of working](https://github.com/MirkoGibin/.github/blob/main/WAY_OF_WORKING.md) shared by the owner's repositories.

## How it works

- A static page on GitHub Pages, meant for the phone.
- A small poller on a home server reads ViaggiaTreno, computes the train status and pushes it to a Cloudflare Worker. ViaggiaTreno blocks cloud hosts and browsers can't call it directly, so the data is fetched from home.
- The Worker stores the latest status and serves it to the page.
- The route (trains, stations, labels) is configuration kept outside this repository. See `worker/route-config.example.json` for its shape.
- Deploy: [deploy/README.md](deploy/README.md).

Design of the current system: [docs/design.md](docs/design.md). Why it is built this way: [docs/adr/](docs/adr/).

## Privacy

The site uses no cookies and collects no data. The hosting providers (GitHub, Cloudflare) may log IP addresses for technical and security purposes.

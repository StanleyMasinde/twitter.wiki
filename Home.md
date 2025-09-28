# Twitter CLI
> Tweet without going to twitter.com

## Why
Twitter is great for sharing, but the website is engineered for doomscrolling.  
This CLI lets you post without distraction. Configure once, then tweet straight from your terminal.

---

## Features
- Post tweets directly from the command line
- Pipe text or use your editor to draft tweets
- Attach images (no videos — yet)
- Run as a local server and post via HTTP
- Draft and publish threads with simple separators

---

## Installation
Grab the right binary for your OS and architecture from the [Releases](../../releases/latest) tab.  

See detailed install steps: [Installation](./Installation)

---

## Configuration
Authentication requires your own Twitter API credentials.  
Set up once, then you’re good to go.

- `twitter config --init` → interactive setup  
- `twitter config --edit` → open config file in your editor  
- Config lives at `~/.config/twitter_cli/config.toml`

More details: [Config](./Config)

---

## Usage
The simplest way to tweet:

```bash
twitter tweet —body "Building without distractions"
````

You can also:

* Pipe text in
* Attach an image
* Draft in an editor
* Run in server mode and post via HTTP
* Publish threads

Examples: [[Usage](https://github.com/StanleyMasinde/twitter/wiki/Usage)](./Usage)

---

## Roadmap

* Richer thread support via stdin
* Multiple account profiles
* Expanded media support

---

## Tech

* Written in Rust (Axum)
* Powered by Twitter API v2

---

## Contributing

Contributions welcome. See [[Dev](https://github.com/StanleyMasinde/twitter/wiki/Dev)](./Dev).
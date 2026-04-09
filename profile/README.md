# TCG Price Lookup

> **One API for every major trading card game.**
> Live prices for Pokemon, Magic: The Gathering, Yu-Gi-Oh!, Disney Lorcana, One Piece TCG, Star Wars: Unlimited, and Flesh and Blood — TCGPlayer market data, eBay sold averages, and PSA / BGS / CGC graded comps.

[**🌐 tcgpricelookup.com**](https://tcgpricelookup.com) · [**📡 Get a free API key**](https://tcgpricelookup.com/tcg-api) · [**📚 Awesome TCG**](https://github.com/TCG-Price-Lookup/awesome-tcg) · [**📝 Blog**](https://tcgpricelookup.com/blog)

---

## What we ship

| | | |
|:---|:---|:---|
| 🎴 | **[The API](https://tcgpricelookup.com/tcg-api)** | One REST endpoint, 8 trading card games, raw + graded prices |
| 📦 | **5 official SDKs** | JavaScript, Python, Go, Rust, PHP |
| 💻 | **[Terminal CLI](https://github.com/TCG-Price-Lookup/tcglookup-cli)** | Live prices in your shell |
| 🧪 | **[8 code examples](https://github.com/TCG-Price-Lookup/tcg-api-examples)** | Runnable samples in JS, Python, Go, Rust, PHP, Ruby, Java, C# |
| 🤖 | **[Discord bot](https://github.com/TCG-Price-Lookup/tcg-discord-bot)** | Self-hosted slash-command bot for any Discord server |
| 📚 | **[awesome-tcg](https://github.com/TCG-Price-Lookup/awesome-tcg)** | The complete ecosystem index |

## Official SDKs

| Language | Repo | Package |
|---|---|---|
| **JavaScript / TypeScript** | [tcglookup-js](https://github.com/TCG-Price-Lookup/tcglookup-js) | [`@tcgpricelookup/sdk`](https://www.npmjs.com/package/@tcgpricelookup/sdk) on npm |
| **Python** | [tcglookup-py](https://github.com/TCG-Price-Lookup/tcglookup-py) | [`tcglookup`](https://pypi.org/project/tcglookup/) on PyPI |
| **Go** | [tcglookup-go](https://github.com/TCG-Price-Lookup/tcglookup-go) | `github.com/TCG-Price-Lookup/tcglookup-go` |
| **Rust** | [tcglookup-rs](https://github.com/TCG-Price-Lookup/tcglookup-rs) | [`tcglookup`](https://crates.io/crates/tcglookup) on crates.io |
| **PHP** | [tcglookup-php](https://github.com/TCG-Price-Lookup/tcglookup-php) | [`tcgpricelookup/sdk`](https://packagist.org/packages/tcgpricelookup/sdk) on Packagist |

## 30-second quickstart

Get a free API key at **[tcgpricelookup.com/tcg-api](https://tcgpricelookup.com/tcg-api)**, then:

```js
// JavaScript
import { TcgLookupClient } from "@tcgpricelookup/sdk";
const client = new TcgLookupClient({ apiKey: "tlk_live_..." });
const results = await client.cards.search({ q: "charizard", game: "pokemon" });
```

```python
# Python
from tcglookup import TcgLookupClient
client = TcgLookupClient(api_key="tlk_live_...")
results = client.cards.search(q="charizard", game="pokemon")
```

```bash
# Or just use the CLI
npm i -g tcglookup
tcglookup search "blue-eyes white dragon" --game yugioh
```

See [tcg-api-examples](https://github.com/TCG-Price-Lookup/tcg-api-examples) for runnable samples in **8 languages**.

## Supported games

| Slug | Game | Catalog |
|---|---|---|
| `pokemon` | Pokemon TCG (English) | [pokemon](https://tcgpricelookup.com/pokemon) |
| `pokemon-jp` | Pokemon TCG (Japanese) | [pokemon-japan](https://tcgpricelookup.com/pokemon-japan) |
| `mtg` | Magic: The Gathering | [mtg](https://tcgpricelookup.com/mtg) |
| `yugioh` | Yu-Gi-Oh! | [yugioh](https://tcgpricelookup.com/yugioh) |
| `lorcana` | Disney Lorcana | [lorcana](https://tcgpricelookup.com/lorcana) |
| `onepiece` | One Piece TCG | [one-piece-card-game](https://tcgpricelookup.com/one-piece-card-game) |
| `swu` | Star Wars: Unlimited | [star-wars-unlimited](https://tcgpricelookup.com/star-wars-unlimited) |
| `fab` | Flesh and Blood | [flesh-and-blood](https://tcgpricelookup.com/flesh-and-blood) |

## Why TCG Price Lookup

- **8 games, 1 API.** Stop stitching together TCGPlayer scrapers, eBay APIs, and game-specific catalogs.
- **Real eBay sold data.** Not asking prices — actual completed sales, rolling 1-day, 7-day, and 30-day averages.
- **Graded prices across PSA, BGS, CGC, SGC, ACE, TAG.** The only API that covers every major grading service in one place.
- **Free tier with 10K req/month.** No credit card. Real production-grade prices on the free plan.
- **Plain REST + JSON.** No GraphQL. No SDKs required. The published SDKs are convenience wrappers, not lock-in.

## Free plan vs Trader

| | Free | Trader |
|---|:---:|:---:|
| Requests / month | 10,000 | 500,000 |
| TCGPlayer market prices | ✅ | ✅ |
| eBay sold-listing averages | — | ✅ |
| PSA / BGS / CGC graded prices | — | ✅ |
| Daily price history (1 year) | — | ✅ |
| Cards across all 8 games | ✅ | ✅ |

[**Compare plans →**](https://tcgpricelookup.com/pricing)

## Learn more

- 📚 **[awesome-tcg](https://github.com/TCG-Price-Lookup/awesome-tcg)** — full ecosystem index
- 📝 **[Blog](https://tcgpricelookup.com/blog)** — tutorials, market analysis, rarity guides, listicles
- 🛠️ **[API reference](https://tcgpricelookup.com/docs/api-reference)** — full HTTP endpoint documentation
- 💬 **[Get support](https://tcgpricelookup.com/support)** — questions, feature requests, bug reports

---

<div align="center">

**[tcgpricelookup.com](https://tcgpricelookup.com) · [Get a free API key](https://tcgpricelookup.com/tcg-api)**

Live trading card prices for every major TCG, in one place.

</div>

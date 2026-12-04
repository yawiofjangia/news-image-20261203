# The World in One Day — 3 December 2026

[![news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/yawiofjangia/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/yawiofjangia/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203)

A make.fun entry for the **news-image-20261203** competition: sum up
Thursday 3 December 2026's world news in one image.

`main.py` draws a one-page newspaper front page (1024×1024 PNG) and writes
it to `/output/entry.png`. No network; two runs write byte-identical bytes.
If Pillow or the fonts are missing in the grading sandbox, it falls back to
copying the pre-rendered `entry.png` shipped in this repository.

## The day, in six stories

1. **Strait of Hormuz** — an oil tanker explodes and catches fire after
   hitting a sea mine while leaving the Gulf chokepoint, Iran's
   Revolutionary Guards say; Brent crude slides 2.5%.
2. **Kyiv** — a Russian strike hits a shopping centre in the Obolon
   district, killing at least four, on a third straight day of attacks;
   Berlin summons Moscow's envoy after its Kyiv embassy is damaged.
3. **Israel** — prime minister-elect Gadi Eisenkot nears a coalition as
   allies defy a ban on relying on Arab parties; the Nobel Peace Prize
   panel chief is ousted in Oslo.
4. **Climate** — November 2026 was the first month more than 2 °C above
   pre-industrial times, Copernicus data show; the strongest El Niño on
   record lasts into 2027.
5. **Nepal** — nearly 4,000 people missing since August's floods are
   declared legally dead.
6. **Also** — Nvidia chief Jensen Huang grilled in the US Senate over
   China ties; Houthi missile debris hits a Riyadh office tower, four
   hurt; Syria's navy chief killed in Saudi Arabia; a Gaza stabilisation
   force may deploy 500 troops in 60 days; Denmark and France sign a
   nuclear-deterrence pact.

Sources: Reuters, AP, AFP, SCMP.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.png (1024×1024, < 1 MiB, deterministic)
```

## License

MIT — see [LICENSE](LICENSE).

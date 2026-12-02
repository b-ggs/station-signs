# station-signs

Vector recreations of train station signs that mean something to me, from rail systems around
the world. They're built in **VectorCraft**, with an AI agent drawing live in the app.

## Stations

| Sign | Station | City, Country | Date |
|---|---|---|---|
| <a href="stations/formosa-boulevard/"><img src="stations/formosa-boulevard/formosa-boulevard.svg" alt="Formosa Boulevard, Entrance 1 sign" width="240"></a> | [Formosa Boulevard](stations/formosa-boulevard/) | Kaohsiung, Taiwan | Oct 2026 |
| <a href="stations/akihabara/"><img src="stations/akihabara/akihabara.svg" alt="Akihabara, station name sign" width="240"></a> | [Akihabara](stations/akihabara/) | Tokyo, Japan | Sep 2026 |
| <a href="stations/istanbul-airport/"><img src="stations/istanbul-airport/istanbul-airport.svg" alt="Istanbul Airport Metro entrance sign" width="240"></a> | [Istanbul Airport](stations/istanbul-airport/) | Istanbul, Türkiye | Aug 2026 |
| <a href="stations/garibaldi/"><img src="stations/garibaldi/garibaldi-compact.svg" alt="Garibaldi compact bus stop sign" width="240"></a> | [Garibaldi](stations/garibaldi/) | Nice, France | Aug 2026 |
| <a href="stations/gare-de-lyon/"><img src="stations/gare-de-lyon/gare-de-lyon.svg" alt="Gare de Lyon Métro and RER entrance sign" width="240"></a> | [Gare de Lyon](stations/gare-de-lyon/) | Paris, France | Aug 2026 |
| <a href="stations/ujezd/"><img src="stations/ujezd/ujezd-compact.svg" alt="Újezd compact tram direction sign" width="240"></a> | [Újezd](stations/ujezd/) | Prague, Czechia | Aug 2026 |
| <a href="stations/rochor/"><img src="stations/rochor/rochor-compact.svg" alt="Rochor compact station name sign" width="240"></a> | [Rochor](stations/rochor/) | Singapore | Jun 2026 |
| <a href="stations/phrom-phong/"><img src="stations/phrom-phong/phrom-phong.svg" alt="Phrom Phong, Platform 2 sign" width="240"></a> | [Phrom Phong](stations/phrom-phong/) | Bangkok, Thailand | Apr 2026 |
| <a href="stations/ueno/"><img src="stations/ueno/ueno.svg" alt="Ueno, station name sign" width="240"></a> | [Ueno](stations/ueno/) | Tokyo, Japan | Mar 2026 |
| <a href="stations/anneessens-fontainas/"><img src="stations/anneessens-fontainas/anneessens-fontainas.svg" alt="Anneessens-Fontainas station name sign" width="240"></a> | [Anneessens-Fontainas](stations/anneessens-fontainas/) | Brussels, Belgium | Sep 2025 |
| <a href="stations/artis/"><img src="stations/artis/artis-compact.svg" alt="Artis/Nationaal Holocaustmuseum compact stop sign" width="240"></a> | [Artis](stations/artis/) | Amsterdam, Netherlands | Aug 2025 |
| <a href="stations/prince-edward/"><img src="stations/prince-edward/prince-edward.svg" alt="Prince Edward station name wall" width="240"></a> | [Prince Edward](stations/prince-edward/) | Hong Kong | Feb 2025 |
| <a href="stations/roma-termini/"><img src="stations/roma-termini/roma-termini.svg" alt="Roma Termini entrance sign" width="240"></a> | [Roma Termini](stations/roma-termini/) | Rome, Italy | Sep 2024 |
| <a href="stations/vilnius/"><img src="stations/vilnius/vilnius-compact.svg" alt="LTG ribbon from Vilnius railway station" width="240"></a> | [Vilnius](stations/vilnius/) | Vilnius, Lithuania | Aug 2024 |
| <a href="stations/sutthisan/"><img src="stations/sutthisan/sutthisan-compact.svg" alt="Sutthisan, compact Exit 4 sign" width="240"></a> | [Sutthisan](stations/sutthisan/) | Bangkok, Thailand | Mar 2024 |
| <a href="stations/prospect-av/"><img src="stations/prospect-av/prospect-av.svg" alt="Prospect Av entrance sign for Manhattan and Queens" width="240"></a> | [Prospect Av](stations/prospect-av/) | New York City, USA | May 2019 |
| <a href="stations/vito-cruz/"><img src="stations/vito-cruz/vito-cruz.svg" alt="Vito Cruz station name sign" width="240"></a> | [Vito Cruz](stations/vito-cruz/) | Manila, Philippines | 2012–2016 |

## Requirements

- VectorCraft 0.25.1 (desktop app) and `vectorcraft-cli` at the same version
- [uv](https://docs.astral.sh/uv/) for the occasional Python helper (image measuring and color
  sampling)
- Whatever fonts a sign's design spec calls for. The Bangkok BTS signs use Thonburi and Helvetica
  Neue, which come with macOS. The Bangkok MRT sign uses Thonburi, Arial, and Avenir Next.
  The New York City Subway sign uses Helvetica Neue Medium.
  The JR East signs use Hiragino Sans, Helvetica Neue and Apple SD Gothic
   Neo (also built in), plus Hind (`brew install --cask font-hind`). The Kaohsiung Metro sign uses
    Songti TC, Hiragino Sans GB, and Arial. The Prague tram and Paris RATP signs use
    Source Sans 3; the RATP sign also uses Parisine. The Amsterdam GVB sign uses Helvetica
    Neue, and the Brussels STIB sign uses Parisine. The Nice bus sign uses Helvetica Neue
    and Arial Rounded MT Bold. The Hong Kong MTR wall uses Songti TC and Helvetica Neue. The
    Roma Termini sign uses Futura and Avenir Next. The
    Singapore MRT sign uses LTAIdentity (the
    [IdentityFont](https://github.com/jglim/IdentityFont) reconstruction, installed from its
    TTF), Hiragino Sans GB and InaiMathi.

## Working on a sign

1. Start VectorCraft with its control server and token (create the token once with
   `mkdir -p ~/.config/vectorcraft && openssl rand -hex 32 > ~/.config/vectorcraft/control-token && chmod 600 ~/.config/vectorcraft/control-token`):

   ```sh
   open -a VectorCraft --args --control 7979 --control-token-file ~/.config/vectorcraft/control-token
   ```

2. Open this folder in Claude Code (or another agent) and approve the `vectorcraft` MCP server
   from `.mcp.json` when asked.
3. Open a station's `.vectorcraft` file, or ask for a new one, and describe what you want. The
   agent draws in your VectorCraft window, so you can watch and edit alongside it. For
   subjective tweaks it lays out numbered variants on extra artboards for you to choose from.

## Notes

These are personal, fan-made recreations, not official artwork from any rail operator. Where an
operator publishes no typeface or color specification, the fonts are stand-ins and the colors
were matched from photos. The sources are recorded in the `AGENTS.md` files.

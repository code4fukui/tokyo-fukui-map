# tokyo-fukui-map
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

A map of locations in Tokyo related to Fukui Prefecture.

## Demo
https://code4fukui.github.io/tokyo-fukui-map/

## Features
- Displays locations in Tokyo associated with Fukui Prefecture, such as birthplaces and graves of famous Fukui figures
- Provides links to more information about each location
- Displays the Geo3x3 code for each location's coordinates

## Usage
The project uses Deno for the build process. To run it:

1. Install Deno: https://deno.land/
2. Clone the repository: `git clone https://github.com/code4fukui/tokyo-fukui-map.git`
3. Change to the project directory: `cd tokyo-fukui-map`
4. Run the conversion scripts: `deno run --allow-read --allow-write deno/cnv2.js` and `deno run --allow-read --allow-write deno/toml2html.js`
5. Open the generated `index.html` file in a web browser.

## Data / API
The project uses data from the Fukui Prefecture website: https://www.pref.fukui.lg.jp/doc/tokyo/fukuinoasiato/fukuinoasiato.html

## License
This project is licensed under the [MIT License](LICENSE).

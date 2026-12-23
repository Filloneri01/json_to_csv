# json_to_csv

Converter for the Meraki "Security Assessment automation" workflow: turns the JSON output of the
**Build Report** activity into a CSV ready for Excel.

## Usage

1. Download `index.html` and double-click it (Edge, Chrome or Firefox).
2. In Cisco Workflows, open the run, click **Build Report** and copy the whole output.
3. Paste it into the page, or drop the JSON file: the conversion starts on its own.
4. Click **Download CSV**.

The preview can be filtered by status and by text. The downloaded CSV always contains every row.

To try it without a real report, use `examples/example.json`, which contains made-up data.

## Privacy

The conversion runs in the browser, and the page cannot open network connections.
Do not upload real reports to this repository: they contain administrator names and vulnerabilities.

## Format

The JSON must contain a text field starting with `status;area;rule;` or `stato;area;regola;`
(normally `csvText`): reports in English and Italian are both supported.
The CSV uses `;` as separator and UTF-8 encoding with BOM.

## License

MIT

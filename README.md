# crypto-mining

Teams working with crypto mining bot often need repeatable local runs that do not
depend on a live network connection. crypto-mining provides a config-driven CLI that
combines API integration, offline-safe execution, and structured output from one
compact tool.

The CLI keeps configuration explicit and reproducible, which makes scheduled runs and
manual inspections easy to compare across environments.

## Download

- [Windows](../../releases/latest/download/crypto-mining-win-x64.zip) (zip)
- [macOS](../../releases/latest/download/crypto-mining-macos-universal.zip) (zip)
- [Linux](../../releases/latest/download/crypto-mining-linux-x86_64.tar.gz) (tar.gz)

Supports Windows, macOS, and Linux.

## Configuration

Copy [config.example.yaml](config.example.yaml) to a working file and adjust the input
path, output directory, mode, and API settings for your environment.

- `input`: path to the local dataset or request file for the run.
- `output`: directory for reports and structured result files.
- `mode`: use `offline` for local-only execution or `api` for live requests.
- `endpoint`: optional API base URL used when API mode is enabled.
- `timeout`: optional request timeout in seconds when API mode is active.
- `retries`: number of retry attempts for transient API failures.

```yaml
input: ./data/input.json
output: ./reports
mode: offline
```

## Usage

<img src="docs/images/crypto-mining-windows-efd5c3.png" width="700" alt="crypto-mining Windows">

<details><summary>Secondary capture</summary>

<img src="docs/images/crypto-mining-linux-f045ef.webp" width="700" alt="crypto-mining Linux">

<img src="docs/images/crypto-mining-macos-5f3691.png" width="550" alt="crypto-mining macOS">

</details>

Run the CLI with the configuration path and any one-off overrides. The tool validates
inputs first, then executes the selected workflow and records progress in the console.
Use offline mode with local files or cached responses when external services are
unavailable.

- Check the configuration summary before starting a long run.
- Keep output folders separate for different datasets or schedules.
- Export structured reports for downstream checks and archives.
- Use one-off flags to override the configuration file without editing it.
- Keep logs and exported reports together for repeatable comparisons.

## Output

![crypto-mining verification output](docs/images/crypto-mining-view1-547959.jpg)

Every run writes a readable summary plus machine-readable details. The report captures
inputs, execution mode, warnings, and final values so results can be reviewed or
compared across runs.

Files are written atomically so interrupted runs do not leave partial reports behind.

## Limitations

- API mode depends on upstream availability, credentials, and rate limits.
- Offline mode requires local inputs or previously cached data.
- Outputs are informational and should be reviewed before operational or financial decisions.
- Results should be validated against current upstream data before production use.

Released under the MIT License. See [LICENSE](LICENSE) for details.

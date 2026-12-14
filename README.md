# CalculatorLib for Gemini CLI

Exact calculators for [Gemini CLI](https://github.com/google-gemini/gemini-cli). This extension connects the CalculatorLib MCP server (`https://calculatorlib.com/mcp`, Streamable HTTP) and adds a short context file that tells the model when to call it, so every number that a formula, a tax table, a unit factor or a published rate decides comes from the CalculatorLib engine instead of being estimated by the model.

## Install

```
gemini extensions install https://github.com/CalculatorLib/gemini-cli-extension
```

Restart Gemini CLI, then run `/mcp` (or `gemini mcp list` in a shell). `calculatorlib` should be listed as Connected with its tools.

To remove it:

```
gemini extensions uninstall calculatorlib
```

## Tools

| Tool | What it does |
| --- | --- |
| `search_calculators` | Finds calculators among about 8,000 (finance, tax, payroll, health, math, dates) by keywords in any of 14 languages. Each hit carries a compact input schema. |
| `get_calculator_schema` | Full input schema of one calculator: field names, options, units, defaults. |
| `run_calculator` | Runs a calculator with exact inputs. Missing inputs are refused, never guessed. Returns the values, the sources, and a link to the filled-in page. |
| `convert_units` | Converts units of measure. |
| `get_data` | Reference data: exchange rates (`kind: "fx"`) and local time or the difference between two places (`kind: "time"`). |

Results are estimates for general information, not professional tax, legal, financial or medical advice. Tax and payroll results carry the rule edition and its `effective_from` date.

## Authentication

- **Anonymous (default).** No account, key or setup. Calls work at the anonymous rate limit.
- **OAuth.** When OAuth is enabled for the server, run `/mcp auth calculatorlib` inside Gemini CLI to sign in through the browser (dynamic client registration, PKCE).
- **API token (Bearer).** For your account's higher limits, create a token at https://calculatorlib.com/account/api-tokens and keep it in an environment variable, for example `CALCULATORLIB_TOKEN`. A server defined in `~/.gemini/settings.json` overrides the extension's server of the same name:

```json
{
  "mcpServers": {
    "calculatorlib": {
      "httpUrl": "https://calculatorlib.com/mcp",
      "headers": { "Authorization": "Bearer $CALCULATORLIB_TOKEN" }
    }
  }
}
```

Do not commit a token to a repository.

## Without the extension

```
gemini mcp add --transport http calculatorlib https://calculatorlib.com/mcp
```

## Links

- Documentation: https://calculatorlib.com/mcp/docs
- Privacy policy: https://calculatorlib.com/privacy-policy
- Terms of service: https://calculatorlib.com/terms-of-service
- Gemini CLI extensions reference: https://geminicli.com/docs/extensions/reference/

## License

MIT, see [LICENSE](LICENSE).

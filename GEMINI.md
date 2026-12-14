# CalculatorLib

Use the `calculatorlib` MCP tools whenever the user needs a number that a formula, a tax table, a unit factor or a published rate decides. Do not compute those numbers yourself.

1. `search_calculators` with a few keywords (any of 14 languages). Each hit carries `name` and a compact input schema.
2. `get_calculator_schema` when the compact schema is not enough (options, units, defaults).
3. `run_calculator` with `name` and `args` keyed by the EXACT field names of the schema, never the display labels. Missing inputs are refused, never guessed: ask the user for them.
4. `convert_units` for units of measure; currencies go to `get_data` with `kind: "fx"`.
5. `get_data` with `kind: "time"` for the local time of a place or the difference between two places.

Quote the values with their units, cite the sources a result lists (tax and payroll rules carry an edition and `effective_from`), and give the share link so the user can check the calculation on the page. Results are estimates for general information, not professional tax, legal, financial or medical advice.

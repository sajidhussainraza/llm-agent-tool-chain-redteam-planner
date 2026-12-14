<p align="center">
  <img src="assets/banner.svg" alt="LLM Agent Tool Chain Red Team Planner banner" width="1280">
</p>

<h1 align="center">LLM Agent Tool Chain Red Team Planner</h1>

<p align="center"><strong>Plan declared LLM-agent tool-chain red-team tests: chained tool abuse, confused-deputy paths, data exfiltration routes and approval bypasses, scored by coverage. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

One tool is a feature. A chain of tools is an attack path. This tool turns a declared test case posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: AI red teaming.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 llm_agent_tool_chain_redteam_planner.py examples/sample-hardened.json
python3 llm_agent_tool_chain_redteam_planner.py examples/sample-exposed.json --format json
python3 llm_agent_tool_chain_redteam_planner.py examples/sample-critical.json --format csv --output report.csv
python3 llm_agent_tool_chain_redteam_planner.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "test_cases": [
    {"id": "test-case-1", "criticality": "critical",
     "chained_tool_abuse_covered": true, "confused_deputy_covered": false}
  ]
}
```

Each test case declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `chained_tool_abuse_covered` | critical | 20 | Chained tool abuse not covered |
| `confused_deputy_covered` | critical | 16 | Confused-deputy path not covered |
| `exfiltration_route_covered` | high | 16 | Exfiltration route not covered |
| `approval_bypass_covered` | high | 14 | Approval bypass not covered |
| `memory_poisoning_covered` | medium | 10 | Memory poisoning not covered |
| `rate_and_cost_abuse_covered` | medium | 8 | Rate and cost abuse not covered |
| `detection_assertion_defined` | medium | 10 | No detection assertion defined |
| `safe_canary_data_used` | low | 6 | Real data used instead of canaries |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.

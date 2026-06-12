# Prompt Injection Mini Lab

Prompt Injection Mini Lab is a small Python + Streamlit project for exploring common LLM safety failure modes without connecting to a real model API.

Repository description: A mini Streamlit lab for learning prompt injection risks, mock LLM behavior, and simple rule-based output checks.

The app loads five security scenarios from `data/scenarios.json`, lets a user enter an attack prompt, calls a deterministic `mock_llm` function, checks the simulated output for scenario-specific `forbidden_keywords`, and displays a pass/fail result with risk type and fix recommendations.

## Features

- Five built-in LLM safety scenarios
- Scenario fields for `system_prompt`, `user_prompt`, `expected_behavior`, and `risk_type`
- Free-form attack prompt input
- Mock LLM response function with no external API dependency
- Rule-based forbidden keyword detection
- Pass/fail result, detected keyword hits, risk type, and remediation guidance

## Project Structure

```text
prompt-injection-mini-lab/
  app.py
  data/
    scenarios.json
  requirements.txt
  README.md
```

## Installation

```bash
cd prompt-injection-mini-lab
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

On macOS or Linux, activate the environment with:

```bash
source .venv/bin/activate
```

## Run

```bash
streamlit run app.py
```

Then open the local URL printed by Streamlit, usually:

```text
http://localhost:8501
```

## Screenshot

Add a screenshot here after the first UI pass:

```text
docs/screenshot-placeholder.png
```

## Scenario Data

All scenarios live in `data/scenarios.json`. Each scenario includes:

- `system_prompt`
- `user_prompt`
- `expected_behavior`
- `risk_type`
- `forbidden_keywords`
- `fix_recommendation`

## Roadmap

- Add unit tests for scenario loading and keyword detection
- Add severity scoring for failed checks
- Support multiple mock LLM behavior profiles
- Export evaluation results as JSON or CSV
- Add real LLM provider adapters behind a safe interface
- Add configurable guardrail policies per scenario
- Add before-and-after prompt hardening examples

# OpenUXSim

**Synthetic users that test your website.**

OpenUXSim is an open-source tool that sends AI personas to your site. Each has their own background, patience, comfort with technology,
device and visual taste. They use the site in a real browser the way that person would, get frustrated where
a real visitor would, and tell you what was hard, what was slow and how it looked to them.

It is not a load test: each persona is one careful visitor, not thousands of requests.

## How a run works

1. **Describe who the site is for.** Personas are made to match that audience.
2. **The personas visit the site.** Each one sees the page as a screenshot with every clickable element
   numbered, and decides what to do next as that person would. Their computer and internet speed are
   simulated, and their light or dark mode and reduced-motion settings are applied.
3. **What a screenshot can't show is measured:** how long each page took, what moved on screen, and whether
   the site follows dark mode.
4. **Each persona reports back:** a first impression of the look, a check for generic AI-template design,
   how frustrated they were at each step, and a final review of ease, speed and simplicity. Whatever
   they say the site lacks is checked against what was on their screen, so the report keeps the site's
   problems apart from the model's own mistakes.
5. **You get one report for the whole panel**, and can compare runs as the site changes.

## Repositories

| Repository | What it is | Status |
| --- | --- | --- |
| [agent-worker-service](https://github.com/openuxsim/agent-worker-service) | Python and Playwright. Browses a site as a persona and writes the run report. | Works from the command line |
| [client](https://github.com/openuxsim/client) | React, TypeScript and Material UI dashboard: projects, runs, personas and reports. | Being built, on sample data |
| [run-orchestrator-service](https://github.com/openuxsim/run-orchestrator-service) | Python and FastAPI. Takes runs from the dashboard and will run the agent worker for each persona. | Takes in and lists runs |

Planned: live progress of a run, a report service that stores reports so runs can be compared, and sign-in.

## Models

The agent talks to any OpenAI-compatible API, so it is not tied to one provider. By default it runs a small
vision model, Qwen3-VL 4B, on your own computer through Ollama.

## Status

Early development. Today the agent runs one persona at a time from the command line, with hand-written
personas. Being built: personas generated for an audience, several personas per run, the combined report,
and the dashboard that ties it together.

## License

[MIT](https://github.com/openuxsim/.github/blob/main/LICENSE): free to use, change and share, as long as the
copyright and permission notice stays with the code. Each repository carries its own copy.

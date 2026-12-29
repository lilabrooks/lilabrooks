<div align="center">

# Lila Brooks

**Engineering leadership · Cloud platforms · Applied AI**

[AWS Public Change Alerting](#aws-public-change-alerting) · [my-local-platform](#my-local-platform) · [Personal Agent Skills](#personal-agent-skills) · [BreedFrame](#breedframe)<br>
[Technical expertise](#technical-expertise) · [Claude Code Monitor](#claude-code-monitor) · [Repo Pulse](#repo-pulse)

</div>

I lead engineering teams and build cloud platforms, distributed systems, and developer tools.

My projects explore how teams can test services locally, manage changes in AWS,
and use AI coding agents effectively. I document the design decisions, trade-offs,
and test results along the way.

## Technical expertise

| Area | Technologies and practices |
| --- | --- |
| [Cloud infrastructure](#aws-public-change-alerting) | AWS, Terraform, Lambda, DynamoDB, SQS, [EKS](https://github.com/lilabrooks/my-local-platform#real-aws) |
| [Platform engineering](#my-local-platform) | Kubernetes, Docker Compose, Argo CD, GitOps, KEDA |
| [Distributed systems](#my-local-platform) | Kafka, RabbitMQ, PostgreSQL, event-driven architecture |
| [Observability](#my-local-platform) | OpenTelemetry, Grafana, distributed tracing |
| [AI-assisted development](#personal-agent-skills) | Claude Code, OpenAI Codex, agent skills, [token cost analysis](#claude-code-monitor) |
| [Applied AI](#breedframe) | Ollama, Qwen3, PyTorch, computer vision, Vision Transformers |

## Featured projects

### [AWS Public Change Alerting](https://github.com/lilabrooks/aws-public-change-feed)

This service helps teams spot AWS announcements that may affect their
applications. It checks public AWS feeds against a service catalog and risk
rules, then sends matches to the right Slack channels for review.

https://github.com/user-attachments/assets/53e15d89-b7b0-4a27-9309-61e485f4c0eb

[**Watch the walkthrough with captions**](https://lilabrooks.github.io/aws-public-change-feed/#mvp-demo) · [View the architecture](https://lilabrooks.github.io/aws-public-change-feed/#flow) · [Repository](https://github.com/lilabrooks/aws-public-change-feed)

### [my-local-platform](https://github.com/lilabrooks/my-local-platform)

I built this platform to test distributed services on a laptop before deploying
to AWS. Relay, a webhook delivery service, shows how the pieces fit together.
It records events in PostgreSQL, publishes them to Kafka, and retries failed deliveries.

<a href="https://github.com/lilabrooks/my-local-platform/blob/main/docs/diagrams/local-platform.svg">
  <img src="https://raw.githubusercontent.com/lilabrooks/my-local-platform/main/docs/diagrams/local-platform.svg" width="85%" alt="Local platform architecture showing Docker Compose services, Kubernetes workloads, Argo CD, KEDA, and observability tools.">
</a>

*Relay runs locally. End-to-end testing on AWS is still pending.*

[**Explore the platform**](https://github.com/lilabrooks/my-local-platform#what-runs-here) · [View the full-size diagram](https://github.com/lilabrooks/my-local-platform/blob/main/docs/diagrams/local-platform.svg) · [How Relay works](https://github.com/lilabrooks/my-local-platform#relay) · [Repository](https://github.com/lilabrooks/my-local-platform)

### [Personal Agent Skills](https://github.com/lilabrooks/lila-agent-skills)

These reusable skills help developers plan projects, record architecture
decisions, review repositories, and publish code with Claude Code and OpenAI
Codex. Each skill explains what the agent can do, when it needs approval,
and how to verify its work.

<a href="assets/selected-agent-skills.svg">
  <img src="assets/selected-agent-skills.svg" width="80%" alt="Nine skills for planning and research, building and verification, and Git workflows. Each package includes a SKILL.md file and optional supporting files.">
</a>

[**Browse the skill catalog**](https://lilabrooks.github.io/lila-agent-skills/) · [View the full-size skills map](assets/selected-agent-skills.svg) · [Repository](https://github.com/lilabrooks/lila-agent-skills)

### [BreedFrame](https://github.com/lilabrooks/breedframe)

I built BreedFrame to test whether a local AI agent could identify dog breeds
from photos. Scout uses Qwen3 to choose tools and a Vision Transformer to rank
possible matches. The app shows each step and the evidence behind it.

<a href="https://github.com/lilabrooks/breedframe/blob/main/docs/screenshots/scout-working.png">
  <img src="https://raw.githubusercontent.com/lilabrooks/breedframe/main/docs/screenshots/scout-working.png" width="90%" alt="Scout analyzing a beagle photo in BreedFrame. The activity panel shows the tools Scout chose and the evidence they returned.">
</a>

Beagle photo by [sannse](https://commons.wikimedia.org/wiki/File:Beagle_600.jpg) · [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) · [Screenshot and photo credits](https://github.com/lilabrooks/breedframe/blob/main/docs/screenshots/README.md#photo-attribution-and-license)

*Prototype complete. In the 20-photo test, no match met the threshold for reporting a breed, even when the top prediction was correct.*

[**Read the findings**](https://github.com/lilabrooks/breedframe/blob/main/docs/findings.md) · [Repository](https://github.com/lilabrooks/breedframe)

<details>
<summary>View BreedFrame architecture and inference details</summary>

[![BreedFrame connects a browser and FastAPI to Scout, Qwen3 through Ollama, a separate vision model, and saved cases.](https://raw.githubusercontent.com/lilabrooks/breedframe/main/docs/diagrams/breedframe-architecture.svg)](https://github.com/lilabrooks/breedframe/blob/main/docs/diagrams/breedframe-architecture.svg)

[View the full-size diagram](https://github.com/lilabrooks/breedframe/blob/main/docs/diagrams/breedframe-architecture.svg) · [How the models work together](https://github.com/lilabrooks/breedframe/blob/main/docs/diagrams/breedframe-inference.svg)

</details>

## Developer tools

### [Claude Code Monitor](https://github.com/lilabrooks/claude-code-monitor)

Compare token usage across projects and trace a costly Claude Code task down
to individual calls. This Python CLI turns local transcripts into a searchable
HTML dashboard that works offline. For flagged tasks, compare estimated API
costs across models while holding token and cache usage constant.

<a href="https://github.com/lilabrooks/claude-code-monitor/blob/main/docs/images/demo-dashboard.png">
  <img src="https://raw.githubusercontent.com/lilabrooks/claude-code-monitor/main/docs/images/demo-dashboard.png" width="70%" alt="Claude Code Monitor shows 17 tasks and 316 calls. Cache writes account for $440.46 of the $495.14 estimated API cost.">
</a>

*In the synthetic orchard demo, one task accounts for 72 calls and $179.23 in estimated API costs.*

[**Try the interactive demo**](https://lilabrooks.github.io/claude-code-monitor/) · [Investigate a task](https://github.com/lilabrooks/claude-code-monitor#investigate-a-task) · [Use your own sessions](https://github.com/lilabrooks/claude-code-monitor#use-your-own-sessions) · [Repository](https://github.com/lilabrooks/claude-code-monitor)

<details>
<summary>View the task breakdown and project picker</summary>

<a href="https://github.com/lilabrooks/claude-code-monitor/blob/main/docs/images/demo-review-queue-detail.png">
  <img src="https://raw.githubusercontent.com/lilabrooks/claude-code-monitor/main/docs/images/demo-review-queue-detail.png" width="42%" alt="The frost alarm task cost an estimated $179.23 at Opus 4.1 rates. The same usage would cost $23.57 at Sonnet 5.5 rates.">
</a>
<a href="https://github.com/lilabrooks/claude-code-monitor/blob/main/docs/images/demo-projects.png">
  <img src="https://raw.githubusercontent.com/lilabrooks/claude-code-monitor/main/docs/images/demo-projects.png" width="46%" alt="In a separate sample, the project picker selects the dev directory in atlas and the plugin repository for comparison.">
</a>

</details>

### [Repo Pulse](https://github.com/lilabrooks/repo-pulse)

Before adopting a dependency, check how long maintainers take to merge pull
requests and close issues. Repo Pulse also shows recent commits and release
frequency for public GitHub repositories. The dashboard runs locally with
Python and FastAPI.

If a lookup fails, Repo Pulse walks you through token and permission checks
or shows when to retry after a rate limit or outage.

<a href="https://github.com/lilabrooks/repo-pulse/blob/main/docs/images/dashboard.jpg">
  <img src="https://raw.githubusercontent.com/lilabrooks/repo-pulse/main/docs/images/dashboard.jpg" width="70%" alt="Repo Pulse shows 80 commits across 21 active days, a median pull request merge time of 2.5 days, and a release 12 days ago.">
</a>

*Sample dashboard with simulated GitHub data.*

[**Run Repo Pulse locally**](https://github.com/lilabrooks/repo-pulse#quickstart) · [Maintenance metrics](https://github.com/lilabrooks/repo-pulse#maintenance) · [Error recovery](https://github.com/lilabrooks/repo-pulse#error-recovery) · [Repository](https://github.com/lilabrooks/repo-pulse)

---

<details>
<summary>Earlier experiments</summary>

I archived [Claude OKF repo kit](https://github.com/lilabrooks/claude-okf-repo-kit)
after testing ways to share repository guidance across coding agents.
I'm retiring [spec-drift](https://github.com/lilabrooks/spec-drift), an experiment
in detecting when code diverges from specifications and architecture decisions.

</details>

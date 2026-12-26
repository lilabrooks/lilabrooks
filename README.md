<div align="center">

# Lila Brooks

**Engineering leadership · Cloud & platform engineering · Applied AI**

[AWS Public Change Alerting](#aws-public-change-alerting) · [my-local-platform](#my-local-platform) · [Personal Agent Skills](#personal-agent-skills) · [BreedFrame](#breedframe)

</div>

## About

I lead engineering teams and build cloud platforms, distributed services, and
developer tools. My public projects span AWS infrastructure, reusable agent
workflows, and experiments with local AI and vision models.

## Featured projects

### [AWS Public Change Alerting](https://github.com/lilabrooks/aws-public-change-feed)

Public AWS announcements are matched against configured services and risk
phrases, mapped to Slack routes, stored in DynamoDB, and delivered through SQS.

https://github.com/user-attachments/assets/53e15d89-b7b0-4a27-9309-61e485f4c0eb

[**Open walkthrough page · captions and downloads**](https://lilabrooks.github.io/aws-public-change-feed/#mvp-demo) · [Architecture](https://lilabrooks.github.io/aws-public-change-feed/#flow) · [Repository](https://github.com/lilabrooks/aws-public-change-feed)

### [my-local-platform](https://github.com/lilabrooks/my-local-platform)

A local development platform for building and testing distributed services with
Docker Compose, Kubernetes, messaging, databases, and observability. Relay, a
webhook delivery service, is its first application, with more services planned.
A separate Terraform workflow supports brief AWS validation runs.

[![Local platform system diagram showing Compose services, minikube GitOps workloads, ArgoCD, KEDA, and observability stacks.](https://raw.githubusercontent.com/lilabrooks/my-local-platform/main/docs/diagrams/local-platform.svg)](https://github.com/lilabrooks/my-local-platform/blob/main/docs/diagrams/local-platform.svg)

[**View the full-size system diagram ↗**](https://github.com/lilabrooks/my-local-platform/blob/main/docs/diagrams/local-platform.svg)

*Local development comes first. The live EKS, RDS, and MSK relay proof is pending.*

[**Explore the platform**](https://github.com/lilabrooks/my-local-platform#what-runs-here) · [Relay service](https://github.com/lilabrooks/my-local-platform#relay) · [Repository](https://github.com/lilabrooks/my-local-platform)

### [Personal Agent Skills](https://github.com/lilabrooks/lila-agent-skills)

Reusable workflows for Codex and Claude Code, covering project planning,
architecture decisions, repository checks, and Git publishing. Each skill
packages instructions and supporting tools with explicit verification and
permission boundaries.

[![Personal Agent Skills collection: nine selected workflows grouped into planning and research, building and verification, and Git workflows. Each package contains SKILL.md and optional supporting files for use by Codex or Claude Code. Repository checks cover structure, behavioral contracts, tests, types, and lint.](assets/selected-agent-skills.svg)](assets/selected-agent-skills.svg)

[**View the full-size skills map ↗**](assets/selected-agent-skills.svg)

[**Browse the skill catalog**](https://lilabrooks.github.io/lila-agent-skills/) · [Skill inventory](https://github.com/lilabrooks/lila-agent-skills#skill-inventory) · [Repository](https://github.com/lilabrooks/lila-agent-skills)

### [BreedFrame](https://github.com/lilabrooks/breedframe)

A local dog-photo investigation prototype experimenting with local vision
models and agent-directed tool use. Scout uses Qwen3 to choose investigation
steps, while a separate vision model ranks visual breed matches and records
evidence for the assessment.

[![BreedFrame's photo workspace with a beagle photo and Scout running the vision model. The activity panel shows the choose-action, run-tool, and return-evidence steps.](https://raw.githubusercontent.com/lilabrooks/breedframe/main/docs/screenshots/scout-working.png)](https://github.com/lilabrooks/breedframe/blob/main/docs/screenshots/scout-working.png)

*Scout running a local vision model during a real demo investigation.*

[Screenshot and photo credits](https://github.com/lilabrooks/breedframe/blob/main/docs/screenshots/README.md#photo-attribution-and-license) · Beagle photo by [sannse](https://commons.wikimedia.org/wiki/File:Beagle_600.jpg) · [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)

*Completed prototype; model experiments closed. Findings document the reporting limits.*

[**Explore the architecture**](https://github.com/lilabrooks/breedframe#architecture) · [Findings and limits](https://github.com/lilabrooks/breedframe/blob/main/docs/findings.md) · [Repository](https://github.com/lilabrooks/breedframe)

<h3 id="how-it-works"><a href="https://github.com/lilabrooks/breedframe/blob/main/docs/diagrams/breedframe-architecture.svg">How it works · View architecture diagram ↗</a></h3>

<details>
<summary><strong>Show diagram on this page</strong></summary>

[![BreedFrame runtime architecture: browser and FastAPI, Scout, Ollama with text-only Qwen3, a separate vision worker, local tools, evidence, and case storage.](https://raw.githubusercontent.com/lilabrooks/breedframe/main/docs/diagrams/breedframe-architecture.svg)](https://github.com/lilabrooks/breedframe/blob/main/docs/diagrams/breedframe-architecture.svg)

[**Open the full-size diagram**](https://github.com/lilabrooks/breedframe/blob/main/docs/diagrams/breedframe-architecture.svg) · [AI and ML inference detail](https://github.com/lilabrooks/breedframe/blob/main/docs/diagrams/breedframe-inference.svg)

</details>

## Other work

### [Claude Code Monitor](https://github.com/lilabrooks/claude-code-monitor)

This local CLI turns Claude Code session logs into a dashboard of token usage
and estimated cost by task. For flagged tasks, you can see what the same usage
would cost on a different model.

<a href="https://github.com/lilabrooks/claude-code-monitor/blob/main/docs/images/demo-dashboard.png">
  <img src="https://raw.githubusercontent.com/lilabrooks/claude-code-monitor/main/docs/images/demo-dashboard.png" width="70%" alt="Claude Code Monitor demo dashboard showing estimated cost, potential savings, monthly spending, and token usage.">
</a>

[**Try the interactive demo**](https://lilabrooks.github.io/claude-code-monitor/) · [Repository](https://github.com/lilabrooks/claude-code-monitor)

---

[**Compact Theme**](https://github.com/lilabrooks/compact-theme) is a framework-free HTML, CSS, and JavaScript theme used across my GitHub Pages sites.

## Technical expertise

- **Platform engineering.** I test distributed services with Docker Compose
  and Kubernetes in [my-local-platform](#my-local-platform). I use Argo CD for
  GitOps and OpenTelemetry for distributed tracing.
- **Event-driven systems.** [AWS Public Change Alerting](#aws-public-change-alerting)
  uses AWS Lambda, DynamoDB, and SQS to route relevant announcements to Slack.
  I manage the infrastructure with Terraform.
- **AI developer tools.** I write [reusable workflows](#personal-agent-skills)
  for Codex and Claude Code. I built [Claude Code Monitor](#claude-code-monitor)
  to track token usage and estimate costs by task.
- **Computer vision and local AI.** In [BreedFrame](#breedframe), I used Qwen3
  through Ollama to choose tools and a Vision Transformer in PyTorch to rank
  visual matches for dog photos.

<details>
<summary>Earlier experiments</summary>

[Claude OKF repo kit](https://github.com/lilabrooks/claude-okf-repo-kit) is
archived. Its useful repository-governance ideas now inform the smaller tools
and skills above. [spec-drift](https://github.com/lilabrooks/spec-drift) is also
being retired after its experiment concluded.

</details>

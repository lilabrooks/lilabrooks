<div align="center">

# `Lila Brooks`

**Engineering leadership · Cloud platforms · Applied AI**

[AWS Public Change Alerting](#aws-public-change-alerting) · [my-local-platform](#my-local-platform) · [Personal Agent Skills](#personal-agent-skills) · [BreedFrame](#breedframe)<br>
[Technical expertise](#technical-expertise) · [Claude Code Monitor](#claude-code-monitor) · [Repo Pulse](#repo-pulse)

</div>

I lead engineering teams and build cloud platforms, distributed systems, and developer tools.

My projects explore how teams can test services locally, manage changes in AWS,
and use AI coding agents effectively. I document the design decisions, trade-offs,
and test results along the way.

## `Technical expertise`

| Area | Technologies and practices |
| --- | --- |
| [Cloud infrastructure](#aws-public-change-alerting) | AWS, Terraform, Lambda, DynamoDB, SQS, [EKS](https://github.com/lilabrooks/my-local-platform#real-aws) |
| [Platform engineering](#my-local-platform) | Kubernetes, Docker Compose, Argo CD, GitOps, KEDA |
| [Distributed systems](#my-local-platform) | Kafka, RabbitMQ, PostgreSQL, event-driven architecture |
| [Observability](#my-local-platform) | OpenTelemetry, Grafana, distributed tracing |
| [Developer tools](#developer-tools) | [Python CLIs](#claude-code-monitor), FastAPI, JavaScript, [GitHub API](#repo-pulse) |
| [AI-assisted development](#personal-agent-skills) | Claude Code, OpenAI Codex, agent skills, [token cost analysis](#claude-code-monitor) |
| [Applied AI](#breedframe) | Computer vision, Apple Vision, PyTorch, Vision Transformers, Qwen3, Ollama |

## `Featured projects`

### [`AWS Public Change Alerting`](https://github.com/lilabrooks/aws-public-change-feed)

Get Slack alerts when AWS announces a change that could affect your
applications, such as the end of support for a Lambda runtime. The service
checks public AWS feeds against your service catalog and risk rules, then
sends matches to the right channel for review.

[![Watch the AWS Public Change Alerting walkthrough with captions (5 minutes, 9 seconds)](assets/aws-walkthrough.png)](https://lilabrooks.github.io/aws-public-change-feed/#mvp-demo)

[**Watch the walkthrough with captions**](https://lilabrooks.github.io/aws-public-change-feed/#mvp-demo) · [View the architecture](https://lilabrooks.github.io/aws-public-change-feed/#flow) · [Repository](https://github.com/lilabrooks/aws-public-change-feed)

### [`my-local-platform`](https://github.com/lilabrooks/my-local-platform)

I built this platform so you can develop and test distributed services on
your laptop without an AWS account. Relay, the sample webhook service,
records events in PostgreSQL, publishes them to Kafka, and retries failed
deliveries.

<a href="https://github.com/lilabrooks/my-local-platform/blob/main/docs/diagrams/local-platform.svg">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/lilabrooks/lilabrooks/main/assets/local-platform-mobile.svg">
    <img src="https://raw.githubusercontent.com/lilabrooks/my-local-platform/main/docs/diagrams/local-platform.svg" width="100%" alt="Relay records events in PostgreSQL and publishes them to Kafka for signed webhook delivery. It runs in Docker Compose or Kubernetes, where Argo CD deploys it and KEDA scales delivery workers.">
  </picture>
</a>

*Relay runs locally. End-to-end testing on AWS is still pending.*

[**Explore the platform**](https://github.com/lilabrooks/my-local-platform#what-runs-here) · [View the full-size diagram](https://github.com/lilabrooks/my-local-platform/blob/main/docs/diagrams/local-platform.svg) · [How Relay works](https://github.com/lilabrooks/my-local-platform#relay) · [Repository](https://github.com/lilabrooks/my-local-platform)

### [`Personal Agent Skills`](https://github.com/lilabrooks/lila-agent-skills)

Guide Claude Code and OpenAI Codex with the questions you ask, the
trade-offs you weigh, and the checks you run in your own engineering work.

Choose a skill to plan a project, record an architecture decision, review
a repository, or publish code. With offline replays, you can compare where
simulated first-time users get stuck in two versions of an interface.
Before a push, the publishing skill flags suspicious filenames like `.env`
in outgoing commits, even if a later commit deleted the file.

<a href="assets/selected-agent-skills.svg">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/lilabrooks/lilabrooks/main/assets/skills-mobile.svg">
    <img src="assets/selected-agent-skills.svg" width="100%" alt="Twelve skills grouped by task, including defining MVP completion criteria, testing interfaces with simulated first-time users, and planning stacked pull requests.">
  </picture>
</a>

[**Browse the skill catalog**](https://lilabrooks.github.io/lila-agent-skills/) · [View the full-size skills map](assets/selected-agent-skills.svg) · [Repository](https://github.com/lilabrooks/lila-agent-skills)

### [`BreedFrame`](https://github.com/lilabrooks/breedframe)

Explore and test computer vision models locally on an Apple silicon Mac.
Use Scout to compare how a Vision Transformer (ViT) and ResNet-50 rank
breeds in the same dog photo. Try a tighter crop or a different camera
angle to see how each model’s predictions and scores change.

<a href="https://github.com/lilabrooks/breedframe/blob/main/docs/screenshots/scout-matches.png">
  <img src="https://raw.githubusercontent.com/lilabrooks/breedframe/main/docs/screenshots/scout-matches.png" width="100%" alt="Scout suggests Beagle, Walker hound, and English foxhound for the whole photo and asks for another view of the dog.">
</a>

Beagle photo from the [Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/) · [Screenshot credits](https://github.com/lilabrooks/breedframe/blob/main/docs/screenshots/README.md#source-photos-and-license) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

*I’m testing Scout against an earlier version. On clear photos where both suggested breeds, the new version ranked the correct breed first more often. It also made fewer guesses when a dog was hard to see or several dogs were in the frame.*

[**Run Scout on your Mac**](https://github.com/lilabrooks/breedframe#run-it) · [How I evaluate Scout](https://github.com/lilabrooks/breedframe#measured-results) · [Repository](https://github.com/lilabrooks/breedframe)

<details>
<summary>View BreedFrame architecture and inference details</summary>

Open **Inspect input & result** in Scout to follow a photo through the
models. Apple Vision locates dogs and facial features. The two breed
classifiers run in PyTorch. SigLIP 2 checks for obstructions and
lookalikes, and RT-DETRv2 looks for a second dog.

<p>
<a href="https://github.com/lilabrooks/breedframe/blob/main/docs/diagrams/breedframe-architecture.svg">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/lilabrooks/lilabrooks/main/assets/breedframe-mobile.svg">
    <img src="https://raw.githubusercontent.com/lilabrooks/breedframe/main/docs/diagrams/breedframe-architecture.svg" alt="Scout receives a photo through FastAPI. Apple Vision and four local models inspect the photo. Qwen3 uses text evidence to choose an action.">
  </picture>
</a>
</p>

[View the full-size diagram](https://github.com/lilabrooks/breedframe/blob/main/docs/diagrams/breedframe-architecture.svg) · [How the models work together](https://github.com/lilabrooks/breedframe/blob/main/docs/diagrams/breedframe-inference.svg)

</details>

## `Developer tools`

### [`Claude Code Monitor`](https://github.com/lilabrooks/claude-code-monitor)

See which Claude Code projects and tasks use the most tokens and where you
could cut back. This Python CLI turns local transcripts into a searchable
offline dashboard. It flags tasks where lowering reasoning effort could
save tokens or switching models could cut API costs.

Run it from source for a [local summary](https://github.com/lilabrooks/claude-code-monitor#read-the-overview-summary)
that suggests which task to review first. For an optional AI summary, you
can send aggregate usage data to Claude CLI or Amazon Bedrock.

<a href="https://github.com/lilabrooks/claude-code-monitor/blob/main/docs/images/demo-dashboard.png">
  <img src="https://raw.githubusercontent.com/lilabrooks/claude-code-monitor/main/docs/images/demo-dashboard.png" width="100%" alt="The orchard dashboard shows $495.14 in estimated API costs and $385.05 in potential savings. The local summary recommends reviewing Task 1 first.">
</a>

*In the synthetic orchard demo, switching models could cut the frost alarm task’s estimated API cost by $155.66 at the same token and cache usage.*

[**Try the interactive demo**](https://lilabrooks.github.io/claude-code-monitor/) · [Investigate a task](https://github.com/lilabrooks/claude-code-monitor#investigate-a-task) · [Use your own sessions](https://github.com/lilabrooks/claude-code-monitor#use-your-own-sessions) · [Repository](https://github.com/lilabrooks/claude-code-monitor)

<details>
<summary>View the task comparison, project picker and sample AI summary</summary>

<a href="https://github.com/lilabrooks/claude-code-monitor/blob/main/docs/images/demo-review-queue-detail.png">
  <img src="https://raw.githubusercontent.com/lilabrooks/claude-code-monitor/main/docs/images/demo-review-queue-detail.png" width="49%" alt="The frost alarm task’s 72 calls cost an estimated $179.23 at Opus 4.1 rates and $23.57 at Sonnet 5.5 rates.">
</a>
<a href="https://github.com/lilabrooks/claude-code-monitor/blob/main/docs/images/demo-projects.png">
  <img src="https://raw.githubusercontent.com/lilabrooks/claude-code-monitor/main/docs/images/demo-projects.png" width="49%" alt="In a separate example, the project picker shows atlas and plugin selected across 7 directories.">
</a>

<a href="https://github.com/lilabrooks/claude-code-monitor/blob/main/docs/images/demo-ai-summary.png">
  <img src="https://raw.githubusercontent.com/lilabrooks/claude-code-monitor/main/docs/images/demo-ai-summary.png" width="100%" alt="The sample AI summary attributes 49% of February’s tokens to exploration. The dashboard recommends reviewing Task 16 for $97.72 in potential API savings.">
</a>

</details>

### [`Repo Pulse`](https://github.com/lilabrooks/repo-pulse)

Before you adopt a dependency, check how actively its public GitHub project
is maintained. Compare release frequency, issue closure times, and
contributor activity. Repo Pulse also shows how bots can skew the median
time to merge a pull request.

The Python and FastAPI dashboard runs locally without a GitHub token.
If a lookup fails, it walks you through token and permission checks or
shows when to retry after a rate limit or outage.

<a href="https://github.com/lilabrooks/repo-pulse/blob/main/docs/images/dashboard.jpg">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lilabrooks/repo-pulse/main/docs/images/dashboard-dark.jpg">
    <img src="https://raw.githubusercontent.com/lilabrooks/repo-pulse/main/docs/images/dashboard.jpg" width="70%" alt="Bots opened 40 of 50 closed pull requests. Of the 43 that merged, 3 came from user accounts.">
  </picture>
</a>

*In this simulated example, the median time to merge was 10 minutes overall and 20 days for pull requests opened by user accounts.*

[**Run Repo Pulse locally**](https://github.com/lilabrooks/repo-pulse#quickstart) · [How merge times are calculated](https://github.com/lilabrooks/repo-pulse#pull-request-merge-times) · [Error recovery](https://github.com/lilabrooks/repo-pulse#error-recovery) · [Repository](https://github.com/lilabrooks/repo-pulse)

<details>
<summary>View release frequency and issue closure reasons</summary>

In another simulated project, [3 of 4 issues closed within a week](https://github.com/lilabrooks/repo-pulse#explore-maintenance-details).
Maintainers marked 1 as completed, 1 as a duplicate and 1 as not planned.

<a href="https://github.com/lilabrooks/repo-pulse/blob/main/docs/images/maintenance.jpg">
  <img src="https://raw.githubusercontent.com/lilabrooks/repo-pulse/main/docs/images/maintenance.jpg" width="70%" alt="Repo Pulse shows 4 stable releases in the past year with a median interval of 30 days. The median time to close an issue was 6 days.">
</a>

</details>

---

<details>
<summary>Archived experiments</summary>

I built [Claude OKF repo kit](https://github.com/lilabrooks/claude-okf-repo-kit)
to help Claude Code find the specs and architecture decisions behind the
code it edits.

[spec-drift](https://github.com/lilabrooks/spec-drift) flagged code changes
that conflicted with a spec or architecture decision and cited the relevant
lines in both the code and the document.

</details>

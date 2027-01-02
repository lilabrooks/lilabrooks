# Profile media

These SVGs are simplified profile illustrations, edited directly as vector
source. They use a light background so their labels
remain visible in either GitHub theme. The skills map uses a terminal-style
monospace font. The profile supplies text descriptions
and links to each project's detailed documentation.

## Responsive diagrams

At viewport widths up to and including 600px, the profile uses three
single-column SVGs. Each image links to its full-size desktop diagram.

- [Relay delivery](local-platform-mobile.svg) follows an event through
  the [webhook service](https://github.com/lilabrooks/my-local-platform#relay)
  and summarizes local deployment.
- [Personal Agent Skills](skills-mobile.svg) lists the same twelve tasks
  as the [desktop map](selected-agent-skills.svg) in three stacked groups.
- [BreedFrame](breedframe-mobile.svg) shows how Scout uses local tools and
  text evidence to [assess a photo](https://github.com/lilabrooks/breedframe#investigate-a-photo-with-scout).

When updating these diagrams, check both sides of the 600px breakpoint.
The mobile sources point to the published files on `main`.

## Desktop and earlier illustrations

- [my-local-platform](my-local-platform.svg) is the earlier simplified profile
  diagram. The profile now embeds the system diagram directly from the project's
  README. This retained illustration shows the shared platform, Relay as its
  first service, and future services as planned. Runtime components and AWS
  status follow the [project README](https://github.com/lilabrooks/my-local-platform).
  Future services reflect the owner's stated direction on 2026-09-12. The arrows
  indicate use of shared capabilities, not an event-delivery path.
- [Personal Agent Skills](selected-agent-skills.svg) maps twelve packages from the
  [skill inventory](https://github.com/lilabrooks/lila-agent-skills#skill-inventory),
  their documented package structure, compatible hosts, and repository checks.
  The **Build & verify** group includes `first-use-test`, which checks how
  simulated first-time users interact with real interfaces.
  The three groups organize skills by purpose without prescribing a sequence.
  Package support files are optional, and the host supplies its tools and
  permissions. The map describes documented usage. It makes no guarantees
  about how a host executes each instruction.
- [BreedFrame](breedframe.svg) is the earlier simplified profile diagram. The
  profile now embeds the full runtime diagram directly from BreedFrame's README.
  This retained illustration summarizes the default runtime from its
  [architecture documentation](https://github.com/lilabrooks/breedframe/tree/main/docs/diagrams).
  Qwen3 receives text evidence, while the ViT reads images. Process boundaries,
  return paths, and optional direct classification are omitted from this overview.
  The [findings](https://github.com/lilabrooks/breedframe/blob/main/docs/findings.md)
  own the measured results and model limitations.

Source documentation checked on 2026-09-12. Keep these illustrations and the
profile descriptions consistent when a project's architecture or status changes.

## AWS walkthrough

The profile links [the thumbnail](aws-walkthrough.png) to the
[captioned walkthrough](https://lilabrooks.github.io/aws-public-change-feed/#mvp-demo).
The image is based on the [v4 poster](https://github.com/lilabrooks/aws-public-change-feed/blob/main/site/media/walkthrough-v4/poster.png).
It gives mobile readers a preview before they open the player.

When the walkthrough changes, check the destination, the duration on the
thumbnail and the alt text in the profile README.

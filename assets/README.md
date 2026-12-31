# Profile media

These SVGs are simplified profile illustrations, edited directly as vector
source. They use a light background so their labels
remain visible in either GitHub theme. The skills map uses a terminal-style
monospace font. The profile supplies text descriptions
and links to each project's detailed documentation.

- [my-local-platform](my-local-platform.svg) is the earlier simplified profile
  diagram. The profile now embeds the system diagram directly from the project's
  README. This retained illustration shows the shared platform, Relay as its
  first service, and future services as planned. Runtime components and AWS
  status follow the [project README](https://github.com/lilabrooks/my-local-platform).
  Future services reflect the owner's stated direction on 2026-09-12. The arrows
  indicate use of shared capabilities, not an event-delivery path.
- [Personal Agent Skills](selected-agent-skills.svg) maps ten selected packages from the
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

The profile player uses a [GitHub video attachment](https://github.com/user-attachments/assets/53e15d89-b7b0-4a27-9309-61e485f4c0eb)
uploaded from the AWS repository's [v4 web rendition](https://github.com/lilabrooks/aws-public-change-feed/blob/main/site/media/walkthrough-v4/README.md)
on 2026-09-12. The 720p file is unchanged; its SHA-256 matches the repository's
[published manifest](https://github.com/lilabrooks/aws-public-change-feed/blob/main/site/media/walkthrough-v4/SHA256SUMS):

```text
6afca51c306c4fac544b7848504048e83ede4b08c492fb181ecba12db5635194
```

When the video changes, upload the new rendition and replace the attachment URL
in the profile README. The walkthrough page owns the captions and downloads.

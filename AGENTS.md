# 0SFS agent entry point

Applies to every repository in this organization. Read this file, then follow
only the task-relevant rows below. Linked guides are required for the work they
cover; do not preload the whole documentation tree. In a conversation, point
at a workspace file by its checkout path (`~/gh/foss-earth/research/docs/example.md`).
A github.com blob URL 404s until that commit is pushed, and the person in the
conversation has the repos. In documentation that will be read in a browser,
use a GitHub link whenever the file has a repository, so a reader without the
other checkouts can open it.
Check `~/gh/0sfs/docs-priv` for developer-specific non-public docs; when it
exists, read its AGENTS.md.

- Write modular, reusable code. Put a behavior in one shared module and call it. Do not copy it into a feature, a screen, or a package.
- Every camera a person steers has inertia: input eases in, and a flick or pinch carries on and slows to a stop, as FOSS Earth's [camera motion](https://github.com/foss-earth/docs/blob/main/docs/camera-motion.md) rules require. Steer a chase camera with `attachChaseCameraInput` (`@0sfs/controls/chaseCameraInput`), which glides every gesture with Controls → Camera → Glide. Never wire camera input without that glide, and never write another one.
- No vendor lock-in. Do not bind the program, its files, or its reports to one editor, one agent product, one host, or one vendor SDK when a standard interface exists.
- Write numeric kernels in Rust/WebAssembly as twins of a TypeScript reference in the same package (`ground-contact/wasm/`, `multirotor/wasm/`; no separate `native/` tree). Use shared-memory threads where they help, and keep work off the main thread unless it has to be there. See [WebAssembly cores](https://github.com/foss-earth/docs/blob/main/docs/webassembly-cores.md).
- Preserve existing uncommitted work; stage explicit paths only.
- Put scratch files, logs and screenshots in the target repo’s ignored `build/`.
- **Documentation format (`.html`):** We are switching documentation from `.md` to self-contained `.html`. Write new docs in `.html`, and whenever you update an existing `.md` doc, rewrite it in `.html` (with inline light/dark CSS and GitHub cross-repo links) and update its index links in `README.md`. Keep GitHub-rendered entry points (`README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`) in `.md`.
- Specifications, design documents and proposals belong in the repository documentation tree (`docs/proposals/` in 0SFS/owning repos, `docs/docs/proposals/` in FOSS Earth). Never write them into tool artifact directories, `~/.gemini/`, or outside the workspace.
- Never write project files or documentation into `~/.gemini/`.
- Never expose/commit credentials or send personal data to another service.
- Never push source, branches, tags or deployment output unless the user explicitly
  requests that specific push. Publishing/deploying (including GitHub Pages)
  requires its own explicit request; building, prototyping, creating a repository
  or naming a URL/path does not authorize it. Let the user test locally first;
  agent tests are not the user's approval to publish. Check scripts for hidden pushes.
- When local work is ready, give the exact source push command(s) and offer to
  run them if the user asks. Inspect each affected repository's branch and push
  remote first; keep unrelated uncommitted work out of any suggested commit.
- For autonomous checks, use `npm run llm-dev` when a server is needed.
  Before returning, stop every server and child process you started unless the
  user explicitly asked to keep it running. Never stop someone else's server.
- For user testing, give an exact `cd ~/gh/<org>/<app> && npm run dev` command
  for their own terminal and what to test. Do not leave a background server as
  the handoff; normal user startup includes the network link and QR code.
- New UI belongs in the app's tabbed interface. Add a tab unless the user requests
  an existing tab; do not add top bars, floating panels or overlays unless explicitly requested.
- 0SFS is an open-source flight simulator: create new repositories public, with
  `gh repo create 0SFS/<name> --public`.
- Rewrite published history or change repository settings only if asked.
- Never add AI author, committer or co-author attribution.
- Keep laptop checks short: one quick configuration first; stop when clear.
  Hand off runs longer than a few minutes with commands and expected duration.
- When a task needs hands-on feedback, also provide a custom test link and
  downloadable feedback bundle using the guide below. The link must work after
  the user starts their own server, and must be short and readable, such as
  `https://localhost:7470/fly/test/<name>`, never a long encoded address.

| When the task touches… | Read / inspect |
| --- | --- |
| Setup, commands, exports | The target repository’s README headings and `package.json`; open relevant sections only |
| Find the owner / cross-repo work | [Repository map](https://github.com/foss-earth/docs/blob/main/docs/agent-start.md) |
| Documentation layout & `.html` format | [Documentation layout](https://github.com/foss-earth/docs/blob/main/docs/documentation-layout.html) |
| UI / visible controls | [UI](agent-reference.md#ui); full shared layout spec linked there |
| A camera, its input or its motion, in any view or page | FOSS Earth [camera motion](https://github.com/foss-earth/docs/blob/main/docs/camera-motion.md) and [physical UX](https://github.com/foss-earth/docs/blob/main/docs/physical-ux.md); [camera gestures](https://github.com/0SFS/controls/blob/main/docs/camera-gestures.md) and `chaseCameraInput.ts` in `controls` |
| Maps / height preparation / key access | [Maps and prepared data](agent-reference.md#maps-and-prepared-data) |
| Checks / performance / app code | [Checks](agent-reference.md#checks) |
| UI screenshots / browser automation | [Browser testing](agent-reference.md#browser-testing) |
| Phone, tablet or VR headset tests | [Testing as an agent](https://github.com/foss-earth/docs/blob/main/docs/agent-testing.md) |
| Custom test link / user feedback file | [Test feedback](https://github.com/foss-earth/docs/blob/main/docs/test-feedback.md) |
| A pilot's bug report zip, a crash to reproduce | [Reading a downloaded report](https://github.com/0SFS/fly/blob/main/docs/bug-reporting.md#reading-a-downloaded-report) |
| Ground, landing, underground or hard impacts | [Ground contact](https://github.com/0SFS/ground-contact/blob/main/docs/ground-contact.md); open designs in its `docs/proposals/` |
| Deploy / publish (only when requested) | [Publishing](agent-reference.md#publishing) |
| Commit / release / licensing | [Contributions](agent-reference.md#contributions) and [CONTRIBUTING.md](CONTRIBUTING.md) |
| Previous conversation supplied | [History](agent-reference.md#history) |
| Creating a mod | [Creating a mod](agent-reference.md#creating-a-mod). A new mod is opt-in. Do not add it to `0SFS/default-modpack` or to fly unless the user asks for it to ship with every flight. Try an unpublished checkout with Mods → This computer, not the GitHub field. |
| 360° drone mod, drone capture, optical flow, quadcopter phone controls, drone flight model | [SPEC-360-DRONE](../docs/proposals/SPEC-360-DRONE.md); its section 4.8 gives the frames and signs. WebGPU is the only backend for that pipeline. The drones are the declarative `0SFS/Quadcopter`, `0SFS/DJI-Quadcopter`, `0SFS/DJI-Mini2`, and `0SFS/DJI-Air-2S` mods, in the default modpack. Runtime code loads through `droneGate.ts` only when a drone aircraft is applied. The flight model is [`multirotor/`](../multirotor/README.md). The [flight-model roadmap](../docs/proposals/360-drone-flight-model-roadmap-2026-10-28.md) has its status and open decisions. |

Keep future AGENTS.md files as entry points: essential universal rules plus
a task index. Put detailed procedures in linked guides, retain their information,
and update the relevant index when adding a workflow.

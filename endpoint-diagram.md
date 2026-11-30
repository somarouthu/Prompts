Create a Claude Code skill named `endpoint-diagrams` in this repo, at
`.claude/skills/endpoint-diagrams/` in the repo root. Don't create it at user level
(`~/.claude/skills/`). I'll copy the same folder to my other repos, so it must work in any
project, with any language or framework, without edits.

Before creating anything, check that folder and `~/.claude/skills/endpoint-diagrams/`. Claude
Code would use a user-level skill with the same name instead of this one. If either exists, stop,
tell me what's there and ask what to do. Don't change or delete an existing skill without my OK.
Otherwise, create the files and test them as described in section 11.

Use the current project only for testing. Don't put its names, paths, endpoints or settings, or
any personal details, in the skill. Don't commit unless I ask.

## 1. Purpose
The skill takes an endpoint, class, module or feature, traces it through the code, and draws
diagrams that someone can understand without reading the code. There are four types:
- **System:** what runs where and how the parts talk.
- **Components:** packages, classes and the calls between them.
- **Sequence:** who calls whom, in time order.
- **Functional flow:** every decision and outcome, as a swimlane flowchart.

System, components and sequence matter most. Flow is good to have.

Rules for every diagram:
- Everything drawn comes from the code, with no guessed steps. Label anything the code relies on
  but doesn't show (such as an external API's behaviour or an undocumented time zone) **TBD**.
- Draw only what the project has. Leave out template parts that don't apply (UI, dev tools,
  database, external systems, build, refused clients), along with their arrows, key lines and
  legend entries.
- Use real names exactly: endpoints, methods, config keys and values, tables, log messages,
  UI labels and UI messages.
- Never show secret values (tokens, passwords, keys), only the name of the key or variable.
- Include every error path.
- Don't put line numbers in images. They belong only in the facts list used to check the drawing.
- Save images where the project keeps its docs. The folder differs per project (section 4).
- Write the SVG by hand. Don't use Mermaid, PlantUML, Graphviz or draw.io, and don't use
  external fonts, images or scripts.

## 2. Files to create
| File | Content |
|---|---|
| `SKILL.md` | The skill's instructions, about 200 lines: short bullets and tables |
| `USAGE.md` | A short guide for people using the skill |
| `templates/system.svg`, `components.svg`, `sequence.svg`, `flow.svg` | A starting drawing for each type |
| `scripts/render.sh` | Checks each SVG's XML and renders it to PNG |

SKILL.md frontmatter:
- `name: endpoint-diagrams`
- `description:` say what the skill does (traces an endpoint, class, module or feature and draws
  it as hand-written SVGs in one house style) and name and briefly explain the four types. Say
  that it works in any project and stack, saves the diagrams where the project keeps its docs,
  and checks each one by rendering it. Then add: "Use when the user wants to understand, explain,
  visualise, document or diagram an endpoint, flow, class, module or feature, e.g.
  "/endpoint-diagrams order-service" or "draw the sequence for GET /api/orders/{id}"."
- Make sure the frontmatter is valid YAML. Plain-English requests must trigger the skill too, not
  just the slash command.

SKILL.md sections, in this order: priorities (section 1), learn the project first (section 3),
the brief, input and defaults, then the numbered steps: 0 Where to save, 1 Trace the code,
2 Pick the diagrams, 3 Draw, 4 Check, 5 Save and report.

In step 2, list each type, what it shows and its template, with template paths relative to the
skill's folder. If the project already has a diagram of the same type in this house style, the
skill must open it and match its look. Otherwise it follows the template.

Include this brief word for word:
"Read all the code the feature touches - entry point, business logic, data access, external
clients, config, any UI caller, and the runtime setup (app config, database schema, dev proxy,
build). Draw (1) a system view: what runs inside the app's environment and outside it, with
numbered calls; (2) a components diagram of packages, classes, network calls, settings use and
database tables; (3) a sequence diagram with one lifeline per class or external system, calls
solid, returns dashed, phases as grey bands, rules and error paths as notes; (4) a functional
flow with one swimlane per place the code runs and every decision. Use real names and messages;
skip no error path. Render each SVG and fix every overlap before finishing."

After the brief, explain that each run draws only the types named in the request, or the defaults
in section 4. If the code isn't organised into packages and classes, the skill uses the code's own
units, such as folders, files, functions or UI components.

Use neutral examples throughout the skill, such as `order-service`, `OrderService`,
"Place an order" and `GET /api/orders/{id}`.

## 3. Learn the project first
Don't save any project details in the skill. On every run, it must find them in the current
project and ask about anything still unclear. Rules that should last belong in that project's own
docs, not in the skill. Include this table in SKILL.md:

| Find | Where to look |
|---|---|
| Docs rules, save folder, doc that links the images | Project instructions (e.g. `CLAUDE.md`, `AGENTS.md`), README, contributing notes |
| Language, framework, modules | Build and dependency files, folder layout |
| Entry points | Routes, controllers, handlers, message consumers, scheduled jobs, commands |
| UI code | Pages and components, and the code that calls the API |
| App config | Config files, environment variables, deployment files (note secret names, never values) |
| Database schema | Migrations, schema scripts, data models |
| Dev server / proxy | Dev tool config, run scripts, container files |
| Existing diagrams | Image folders and images linked from the docs |

## 4. Input, defaults and save folder
| Input | Default diagrams |
|---|---|
| Endpoint or class | sequence + flow |
| Module or feature | system + components + sequence, plus flow when it has decisions worth showing |

- Treat any other entry point (message consumer, scheduled job, command) like an endpoint.
- Types named in the request (`system`, `components`, `sequence`, `flow`) override the defaults.
- If the input matches nothing in the code, ask.

Choose the save folder before drawing, in this order:
1. A folder named in the request.
2. The project's docs rule, from its instructions, README or contributing notes (e.g. "diagrams
   live in docs/architecture").
3. The pattern existing diagrams follow. If one module keeps its diagrams in its own `images/`
   folder, use the same folder in the target module. Search for `**/*.svg`, skipping build and
   dependency folders such as `node_modules`, `dist` and `target`. Ignore icons, logos, other UI
   images and this skill's templates.
4. Otherwise ask once, suggesting an `images/` folder next to the README closest to the code.

## 5. Trace the code (read only, before drawing)
1. **Entry point:** search where the framework defines its routes (annotations, decorators, a
   router or a routes file), or for the class, consumer, job or command. A path can be split
   between a prefix and a route, or come from config, so work out the full path.
2. **Follow every call to the end:** business logic; data access (queries and the tables used);
   network clients (URL, params, headers, body, timeouts); messages and events; config keys and
   where their values come from (config files, environment variables); validation; transactions;
   background and parallel work; caches; locks.
3. **UI caller, if there is one:** search the UI code for the path. Read the code that makes the
   call, what it does with the response, and the component that shows the result. Note what the
   UI shows for each response.
4. **Runtime setup, for system views:** listening address and port, who can reach the app,
   database and schema, schema changes, dev server and proxy, and how the parts are built and
   packaged.
5. **Every branch:** validation failures, early returns, error handling, retries, loops and
   logging. Quote messages exactly.
6. **Facts list:** write fact → `file:line` for everything to be drawn. Every box, arrow and
   message must match a fact or be labelled TBD.

## 6. House style
**Canvas**
- 1100 wide and as tall as needed. Allow about 30 px per message row in a sequence.
- Set `width` and `height` as plain numbers (no `px` or `%`), with a matching `viewBox`.
  `render.sh` uses them as the window size.
- Draw a full-size white `<rect>` first, so the image is readable in dark mode.
- Set `font-family="Segoe UI, Helvetica, Arial, sans-serif"` and add a `<title>`.
- Put shared styles and arrowheads in `<defs>`. For a new diagram, copy the template, keep its
  `<defs>` / `<style>`, and replace all the example content, including the `<title>`.

**Box colours, each with a fixed use**
| Use | Fill / stroke |
|---|---|
| Class boxes, flow steps, our modules in a system view | `#ffffff` / `#4f46e5` |
| Our classes' sequence headers | `#eef2ff` / `#4f46e5` |
| Package | `#eef2ff` / `#a5b4fc` |
| Browser / UI, start, success | `#ecfdf5` / `#059669` |
| Dev-only tool | `#f0fdf4` / `#059669`, dashed `5 4` |
| Module container, runnable app or hosting module | `#f8fafc` / `#64748b` |
| Consumer module, one that uses this module (and its sequence header) | `#f0f9ff` / `#0284c7` |
| External system (third-party APIs, other services) | `#fff7ed` / `#ea580c`; endpoint groups inside it `#ffffff` / `#fb923c` |
| Database (cylinder; a normal header box in a sequence) | `#fefce8` / `#ca8a04` |
| Decision diamond | `#fffbeb` / `#d97706` |
| Note, environment variables | `#fffbeb` / `#f59e0b` |
| Build | `#f3f4f6` / `#9ca3af` |
| Failure, error path, refused client | `#fef2f2` / `#ef4444` |
| Phase band | `#f3f4f6`, no stroke |
| Environment boundary | `#ffffff` / `#94a3b8`, dashed `8 5` |
| Sub-flow frame | no fill / `#6366f1`, dashed `5 4` |
| Flow lanes | UI `#f0fdf4` / `#86efac`; request `#f0f9ff` / `#7dd3fc`; background job `#eef2ff` / `#a5b4fc`; external `#fff7ed` / `#fdba74` |

**Lines**
| Use | Style |
|---|---|
| HTTP or another network call (system, components) | `#1d4ed8`, 1.6 px, solid; always numbered in a system view, and numbered in components when order matters |
| Dev-only network call | `#1d4ed8`, 1.4 px, dashed `5 4` |
| Database call (system, components) or code call (components) | `#374151`, 1.4 px, solid |
| Settings, schema use or build | `#6b7280`, 1.3 px, dashed `5 4` |
| Refused call | `#ef4444`, 1.6 px, no arrowhead, ends in a bold red ✗ |
| Sequence call / return | `#1f2937`, 1.4 px solid / 1.2 px dashed `6 4` |
| Lifeline | `#9ca3af`, 1 px, dashed `4 4` |
| Flow control | `#1f2937`, 1.4 px, solid |
| Call into / result from a sub-flow | `#4f46e5`, 1.3 px, dashed `6 4` |

- Arrowhead marker: `viewBox="0 0 10 10"`, `refX="9"`, `refY="5"`, `markerWidth="8"`,
  `markerHeight="8"`, `orient="auto-start-reverse"`, path `M0,0 L10,5 L0,10 z`.
- In system and components diagrams, use a matching marker for each arrow colour. Sequence and
  flow diagrams use one `#1f2937` marker.
- End each arrow about 2 px before its target.

**Text**
- Box titles: 15 px bold `#0f172a`. Lane titles: 13 px bold `#0f172a`.
- Names: 13 px bold `#111827` (12.5 px in sequence headers). Package names: 12 px bold `#4338ca`.
- Body: 11.5 px, `#374151` in system and components, `#111827` in sequence and flow.
- Note text: 11 px `#374151`. Header and lane subtitles: 10.5 px, muted (`#4b5563` / `#475569`).
- Code (method calls, paths, JSON, environment variables): 11 px `Consolas, Menlo, monospace`,
  `#374151` in system and components, `#1f2937` in sequence and flow.
- Phase labels: 12 px bold `#374151`. Yes / no labels: 10.5 px bold `#b45309`.
- Network call labels in components: 11 px semi-bold `#1d4ed8`. Call numbers in system views:
  12 px bold `#1d4ed8`. Both use ① ② ③.
- Settings and other side labels: 11 px italic `#4b5563`.
- To estimate text width, allow 6.2 px per body character, 6.6 px for monospace and 7 px for bold
  names. Leave 10 px of padding inside boxes. For example, a 20-letter class name needs a header
  box about 160 px wide.
- Split long text over several lines instead of shrinking it. Never cut an exact message short.
- Escape `&`, `<` and `>` as `&amp;`, `&lt;` and `&gt;`.

## 7. Rules for each diagram type
These describe a full diagram. Leave out any part the project doesn't have.

**System**
- Draw a dashed, rounded boundary around everything in the app's environment. Name it after where
  the app really runs, such as a developer's machine, a server, a cluster or a cloud account. If
  parts run in different places, draw one boundary for each. Put external systems outside, on the
  right.
- Show refused clients only when the code or config refuses them. Put them outside on the right
  and say why they are refused.
- Left column: browser, dev-only tools, environment variables (names only, optional ones marked)
  and build. Put a browser that runs outside the app's environment outside its boundary.
- Draw the app as a grey box with its name as the title and `address:port · stack` in monospace
  below. Inside, draw its modules (UI green, ours indigo), each with 2-3 short lines for
  endpoints and the key rule. Add a box for app setup: settings, schema changes, startup checks
  and listening address.
- Label the database cylinder with its engine and `host:port`, `database / schema` and its
  tables.
- Blue arrows are HTTP or other network calls, and dashed blue arrows are dev-only. Name their
  protocol in the legend. Dark arrows are database calls, dashed grey arrows are settings or
  build, and red lines ending in ✗ are refused calls.
- Number the network and database calls in order. Below the boundaries, add a two-column key with
  one line per number, then a legend row.

**Components**
- Draw each module as a large grey rounded box containing package boxes, or the code's own units.
  Inside those, draw white class boxes with 2-4 short lines (role, key rule).
- Around them, draw the browser or other caller, the external system with its base URL, the
  database cylinder and, below, any consumer module in blue.
- Blue arrows are HTTP or other network calls, numbered ① ② ③ when order matters. Dark arrows are
  code or database calls, and dashed grey arrows are settings or schema use. Add a legend.
- Route arrows with right angles through the gaps between packages. A settings line can run along
  the module's title row. Lines must never cross text, and should cross each other only when
  unavoidable.

**Sequence**
- Give each class (or the code's own unit) and external system a 50 px high header box (name and
  one-line role) and a dashed lifeline. Order them left to right by first call, for example
  caller → entry point → business logic → clients → external systems → data access → database.
- Space lane centres 150-185 px apart, and wider where a label needs it (caller → entry point
  often needs about 220 px). If the lanes don't fit in 1100 px, split the diagram by phase and
  tell me. Don't shrink the text.
- Put the method or network call above its solid arrow, and the returned value above its dashed
  arrow. Include the arguments.
- Divide the story with full-width grey phase bands, 20 px high, labelled "A · …", "B · …", for
  example trigger, checks, main work, result.
- Put rules, formats and side effects in amber notes. Put error paths in red notes beside the step
  they belong to, with the exact log or UI message.
- Keep labels off lifelines. Centre a label on its arrow if it fits. Otherwise shorten the method
  arguments, such as `createOrder(request)`, or left-align the label just past a lifeline, in
  clear space.
- If an arrow spans several lanes, give its label a white outline using class `halo`:
  `paint-order: stroke; stroke: #ffffff; stroke-width: 4px; stroke-linejoin: round`.

**Functional flow**
- Use one tinted swimlane, with a title and subtitle, for each place the code runs. In each lane,
  keep the main steps in one column, with failures and loop-backs in a side column.
- Use a green pill for the start, rounded boxes for steps, diamonds with yes / no labels for
  decisions, red boxes with the exact message for failures, and green pills for success.
- A diamond about 190 x 60 px suits a short condition. Make it larger for longer text.
- Use solid arrows for control flow.
- Use orange boxes for external calls. Write database access in the step, such as
  "DB: table_name".
- Draw a shared sub-flow once, inside a dashed frame. Connect each caller with dashed indigo
  arrows.
- When several failures share an outcome, end each failure box with it, such as
  "→ order rejected". Draw the outcome once, labelled: After any "no" above: …
- Add a legend row at the bottom.

## 8. Templates
Each template must be a valid SVG that renders without overlaps. Use neutral placeholders that
don't name a product, framework or database, and short XML comments explaining each building
block. Follow sections 6 and 7, and include at least:
- **System:** environment boundary, the four left-column boxes, app with inner modules and setup,
  database cylinder, external system with endpoint groups, refused client with ✗, network,
  dev-only, database and dashed grey lines, numbered key and legend.
  - Use placeholders such as "Environment name", "host:port · language · framework",
    "Database engine · host:port" and "External system".
  - In the key, describe the database call as "App → database: what it reads and saves".
  - Mark the refused client optional in its box, its comment and the legend.
  - Add a comment saying to delete any block that doesn't apply, with its arrows, key lines and
    legend entries.
- **Components:** "UI / caller", "External system", module with at least two packages and several
  classes, config class with a dashed settings line, numbered network arrows, "Database" cylinder
  and legend. Show a code call, labelled "code call / mapping" in the legend, and a blue consumer
  module below the module.
- **Sequence:** "UI / caller" (component / client), "EntryPoint" (route / handler),
  "External system" and "Database" headers, plus the consumer module's header style. Add
  lifelines, two phase bands, calls, returns, an amber note, a red error note and a multi-lane
  call with a `halo` label.
- **Flow:** three lanes plus the background-job lane style, start, steps, a decision with yes and
  no paths, failure, success, a dashed sub-flow frame with an external call and arrows in and
  out, and legend.

For the database cylinder, use one path for the body and an unfilled arc for the front rim.
Example: `M360,450 a85,12 0 0,1 170,0 l0,58 a85,12 0 0,1 -170,0 z` for the body and
`M360,450 a85,12 0 0,0 170,0` for the rim.

## 9. `scripts/render.sh`
Usage: `render.sh <out-dir> <file.svg> [more.svg ...]`
- Write it in bash so it works in Git Bash on Windows and on Linux. Also look for Chrome in its
  standard macOS location. Quote all paths, and support spaces in them.
- It must work from any current folder, whether the skill is inside or outside the project.
- With fewer than two arguments, print the usage and exit with code 2. Create the output folder
  if needed.
- Use the first of `python`, `py` and `python3` that actually runs `import sys`. On Windows,
  `python3` can be a Microsoft Store shortcut that does nothing. If none works, say so and exit
  with code 2.
- Look for Chrome, then Edge, in `/c/Program Files/...` and `/c/Program Files (x86)/...`. Then try
  the macOS location, and `google-chrome` and `chromium` on the PATH.
- Parse each SVG with `python -I` and `xml.dom.minidom`, and read its width and height. Print
  `xml ok: <file> (<width>,<height>)`. If parsing fails, print `INVALID XML: <file> -> <error>`
  and carry on with the other files.
- Delete any old PNG first, so it can't pass as a new one. Render at the SVG's own size to
  `<out-dir>/<name>.png`, using `--headless=new --disable-gpu --hide-scrollbars`,
  `--window-size=<width>,<height>`, `--screenshot=<png>` and an absolute `file:///` URL. Get the
  absolute folder with `pwd -W` in Git Bash and `pwd` elsewhere.
- Print `rendered: <png>` only if the PNG exists and isn't empty. Otherwise print `RENDER FAILED`.
- If no browser is found, still check the XML and say the SVG must be opened by hand.
- After processing every file, exit with code 1 if any XML check or attempted render failed,
  otherwise 0.

## 10. Check, save and report (put these steps in SKILL.md)
**Check every time**
1. Run
   `bash "<skill folder>/scripts/render.sh" "<temp folder>" "<save folder>/<name>.svg" ...`
   - `<skill folder>` is the full path of the folder SKILL.md was loaded from. It can be inside
     or outside the project, so don't hard-code it in the skill.
   - `<temp folder>` is the session's scratchpad, or another temporary folder outside the project.
2. Open every PNG with the Read tool. A successful render alone is not enough.
3. Look for overlapping or cut-off text, text running out of its box, arrows through labels,
   labels on lifelines without a `halo`, and content beyond the canvas.
4. Check the drawing against the facts list again: names, call order, messages and every error
   path. Also check that nothing is left over from the template.
5. Fix the SVG, render it and read the PNG again until it's clean. Never finish with a known
   overlap. If no PNG could be made (e.g. no browser was found), say in the report that the
   layout wasn't checked.

Edit the SVGs in their save folder. The PNGs are only for checking, so keep them out of the
project. If a hook or permission blocks a file, tell the user instead of working around it.

**Save**
- Save as `<save folder>/<topic>-<type>.svg`, in lower case with dashes, such as
  `place-order-sequence.svg` or `order-service-components.svg`. If the project names its diagrams
  differently, follow that.
- If that file already exists, read it before updating it. Ask before replacing a diagram of
  something else.
- Link images only when the user asks, following the project's rule on when docs are updated. Use
  the doc named in the project's rules, or else the README closest to the save folder. Make the
  image path relative to that doc, for example
  `![Place an order - sequence](images/place-order-sequence.svg)`. Put system and components near
  the top, and sequence and flow with the technical details.

**Report:** list the files written, what each one shows, anything marked TBD and the result of the
visual check. Then offer to link the images. Don't paste SVG code in the chat.

**USAGE.md:** keep it short, use the neutral examples, and say that people should replace them
with names from their own project. Cover:
- Inputs and defaults, how the save folder is chosen, and how files are named. Say that each run
  learns the project and traces the code before drawing, then renders and checks each image.
- Example commands with output file names for each type, example commands for combinations, and
  plain-English requests.
- How to view the images and link them from a doc.
- How to use it in another repo: copy the whole `endpoint-diagrams` folder into that repo's
  `.claude/skills/` and commit it there, so it moves with the repo.
- Each repo has its own copy. After changing one, copy the folder to the other repos to keep them
  the same.
- Don't also keep a copy in the user folder (`~/.claude/skills/`), because Claude Code would use
  it instead of the repo's.
- There is nothing to edit for each repo. To set a rule for one repo, such as its save folder,
  write it in that repo's own instructions or README, not in the skill.
- What it needs: Bash (Git Bash on Windows) and Python for the checks, and Chrome, Edge or
  Chromium for the PNGs. Without a browser, it still checks the XML, and the layout must be
  checked by opening the SVG in a browser.
- A table of the skill's files, including how to run `render.sh`.

## 11. Test before you finish
Keep PNGs and the broken test file outside the project and the skill folder.
1. Run `bash -n` on `render.sh`. Then render all four templates with the current folder set to
   somewhere outside the skill folder. Read every PNG and fix any problems.
2. Using bash, create a broken SVG in the temporary folder. Confirm `render.sh` prints
   `INVALID XML`, still processes a valid SVG listed after it, and exits with code 1. If a hook
   blocks creating the file, tell me this test was skipped.
3. Search every file in the skill for:
   - this project's names, paths, endpoints and settings, and personal details;
   - wording that ties the skill to one stack, such as Spring, JDBC or PostgreSQL.
   Remove anything you find. General examples of where to look, such as `CLAUDE.md` or
   `node_modules`, are fine, and so are the tools `render.sh` needs.
4. Suggest one real endpoint (or other entry point) and one real module from this project,
   preferably with a UI, database or external call. Also suggest where to save the test diagrams.
   After I agree, follow the new SKILL.md to draw the default diagrams for both. Show me each
   facts list in the chat; don't save it as a file. If this folder has no suitable code, skip
   steps 4 and 5 and tell me.
5. Render, read and fix those diagrams. Check that they leave out everything the project doesn't
   have, including its arrows, key lines and legend entries. Give me their paths to review, and
   ask whether to keep or delete them. If a problem came from unclear instructions, update
   SKILL.md too, without adding project details. If you change any skill files, repeat step 3,
   and repeat steps 1 and 2 too if you changed the templates or `render.sh`.
6. Finish with a list of the files created, the result of each test, and anything skipped or
   still TBD.

# architecture-design-skill

A Claude Code skill that designs a system's architecture and delivers it as **one self-contained 2D HTML page**:

- official icons with no card around them: Azure (az-icons.com / V25), AWS, GCP, plus brand and AI-provider logos;
- labelled, directional connections;
- icons marked `+` that open to show their internal parts;
- **left-click any icon** for a popover with the exact managed service and tier, what it does, and why it matters;
- light theme by default, with a dark toggle, zoom, fullscreen and a phone layout.

Before writing the page, the skill reviews the architecture: gateways in front of what they protect, no redundant hops, every edge labelled. It also validates the layout in a headless browser: no overlaps, no edges through icons, popovers stay on screen.

## Example output

The full page is [`examples/transfers-io-architecture.html`](examples/transfers-io-architecture.html). Download it and open it in a browser.

**System map.** Official Azure icons, labelled arrows, and dashed arrows for replies and feedback:

![System map, light theme](examples/screenshots/board-light.png)

**Left-click an icon.** The popover shows the exact service, what it does and why it matters:

![Info popover on Azure Boards](examples/screenshots/popover.png)

**Icons with `+` open to show their parts.** The parts are clickable too:

![AI Gateway opened, with a part popover](examples/screenshots/expanded.png)

**Dark theme**, one click on Theme:

![System map, dark theme](examples/screenshots/board-dark.png)

## Install

```bash
git clone https://github.com/DavitGadyan/architecture-design-skill.git
mkdir -p ~/.claude/skills
ln -s "$PWD/architecture-design-skill/architecture-design" ~/.claude/skills/architecture-design
```

To install a fixed copy instead of a link to the clone, use `cp -R` in place of `ln -s`.

Requirements: `python3`, `node`, and Playwright for the layout check:

```bash
pip install playwright && python3 -m playwright install chromium
```

Restart Claude Code. The skill is now available in every project.

## Use

```
/architecture-design design a ticket-to-PR AI agent on Azure for a fintech
```

The skill also triggers on requests like "architecture diagram for our RAG bot on AWS" or "system design page for this repo". It writes `<name>.arch.js` (the editable source) and `<name>-architecture.html` (the page). To change the page, edit the `.arch.js` file and rebuild:

```bash
python3 ~/.claude/skills/architecture-design/scripts/build.py my-system.arch.js --check
```

## Evals

The skill was tested with the [skill-creator](https://github.com/anthropics/skills) loop. Each of 3 realistic prompts was run **with** the skill and **without** it (same model, no skill), and the page was graded by a separate agent in headless Chromium. Prompts and checks are in [`architecture-design/evals/evals.json`](architecture-design/evals/evals.json).

### Test prompts

| # | Prompt (short) | Cloud |
| --- | --- | --- |
| 1 | Upwork pitch: Azure Boards ticket → AI agent → pull request in Azure Repos; ask the ticket author when info is missing; fintech, security matters | Azure |
| 2 | Customer-support RAG bot: CloudFront, API Gateway, Lambda, Bedrock (Claude), OpenSearch Serverless, DynamoDB, S3 + ingestion Lambda | AWS |
| 3 | Payments webhooks: Stripe → Cloud Run → Pub/Sub → worker → Cloud SQL + BigQuery, dead-letter topic, Slack alert, Secret Manager | GCP + SaaS |

### Checks (each run is graded on all 8)

1. One self-contained HTML page that works offline
2. Official vendor icon artwork for cloud services (not generic shapes, emoji or letter badges)
3. Left-click on any component opens a popover next to it, fully inside the viewport
4. Every component names the exact managed service and tier
5. Every component says why it is there for this client
6. Connections have arrowheads and labels saying what flows
7. No layout defects (overlaps, labels on components, edges through components)
8. One architecture check per prompt:
   - Azure: the gateway screens tickets before the agent and model calls before the model; a clarification path back to the author is drawn.
   - AWS: both the query path and the ingestion path are drawn.
   - GCP: the dead-letter path and the Slack alert are drawn, with real Stripe and Slack logos.

### Results (iteration 2)

| Prompt | With skill | Without skill | Where the run without the skill fell short |
| --- | --- | --- | --- |
| Azure ticket → PR | **8/8** | 4/8 | two-letter badges instead of icons; popovers run off screen; half the components have no "why"; model calls bypass the gateway |
| AWS RAG bot | **8/8** | 7/8 | details in a fixed side panel that runs past the bottom of the screen |
| GCP Stripe webhooks | **8/8** | 5/8 | hand-drawn icons; side panel instead of a popover; lookalike Stripe and Slack logos |
| **Total** | **100%** | **67%** | |

The skill runs took about 8% longer: 450 s against 417 s on average.

The skill runs also found real design flaws in the prompts and fixed them on the board:
- **Azure:** Service Hooks can't set Service Bus sessions; Azure Repos has no CODEOWNERS file.
- **AWS:** question and document embeddings must use the same model; API Gateway must be locked to CloudFront.
- **GCP:** a dead-letter topic with no subscription drops messages; the worker needs a duplicate-event guard.

### Boards built by the skill in the evals

| Azure ticket → PR | AWS RAG support bot | GCP Stripe webhooks |
| --- | --- | --- |
| ![Azure eval board](examples/evals/azure-ticket-to-pr.png) | ![AWS eval board](examples/evals/aws-rag-support-bot.png) | ![GCP eval board](examples/evals/gcp-stripe-webhooks.png) |

### Run the evals yourself

With the skill-creator plugin installed, tell Claude Code: *"run the evals in architecture-design/evals/evals.json with skill-creator"*. Results go to `architecture-design-workspace/`, which git ignores.

# Suparagent website SEO improvements

Status: proposed implementation brief; website changes are not deployed by this document.
Prepared 16 December 2026; published 18 December 2026.

## Scope and source location

These changes target the public marketing pages at https://suparagent.ai/.
This repository contains the agent application and self-host deployment code.
The source that publishes the marketing pages has not been identified here.
Apply the changes in the marketing site's actual source repository or CMS, after
checking the current values. Do not add replacement marketing routes to the agent
application merely to reproduce the public URLs.

This brief contains public page observations and proposed copy. Private analytics,
account identifiers, and credentials are intentionally excluded.

## 1. Make the human-approval guide more actionable

URL: https://suparagent.ai/research/ai-agents-human-approval-controls/

Current title:

> AI Agents with Human Approval Controls

Proposed title:

> AI Agents with Human Approval: Modes and Review Checklist | Suparagent

Proposed meta description:

> Compare AI agent approval modes and use a practical checklist to review commands, file changes and connected-account actions before approving them.

Add a section near the introduction titled **What to check before approving an AI agent action**:

1. Review the proposed action, target, and expected change.
2. Confirm access is limited to the accounts and files the task requires.
3. Check whether the action can be reversed and how to stop the run.
4. Inspect the result and activity record after execution.

Keep the existing engine-specific caveats. An approval label alone does not prove
that every action pauses. Link to one verified product example; add screenshots
or recordings only after testing that exact action path.

## 2. Give Claude Code users a clearer setup path

URL: https://suparagent.ai/providers/claude-code/

Current title:

> Claude Code in Suparagent | Suparagent

Proposed title:

> Claude Code AI Agents: Setup and Approvals | Suparagent

Proposed meta description:

> Connect Claude Code to Suparagent, check sign-in, and try a file summary followed by a proposed edit. Bring your own eligible Claude account.

Present the supported first-task sequence prominently:

1. Open engine settings and choose the available Claude connection.
2. Complete the engine's sign-in flow.
3. Confirm the engine reports that it is ready.
4. Ask for a summary of a supplied file, followed by a proposed edit; review
   approval requests and inspect the result.

Verify interface labels against the deployed product before publishing.
Preserve provider eligibility, usage-limit, billing, and deployment caveats.

## 3. Strengthen homepage brand identification and cost clarity

URL: https://suparagent.ai/

Current title:

> Open-Source AI Coworker Workspace | Suparagent

Proposed title:

> Suparagent AI | Open-Source AI Coworker Workspace

Replace the setup section's broad statement:

> You bring the AI account and sandbox.

With:

> Bring your AI account. Choose included compute on a paid plan or your own sandbox provider for the free preview.

The FAQ currently qualifies paid compute with "when available", whereas the hero
and pricing page describe included paid compute. Verify the paid provisioning
path first. If it is available, use this consistent FAQ wording:

> Paid plans include Suparagent-operated compute; the free preview requires your own MuAPI or Boat account.

Update the corresponding FAQ JSON-LD answer in the same change.
Preserve the improved primary CTA and sample-task section.

## 4. Make pricing discoverable without client-side loading

URL: https://suparagent.ai/pricing/

Current title:

> Know what you bring. Know what you pay for. | Suparagent

Proposed title:

> Suparagent Pricing | Hosted Plans and Provider Costs

Render plan names, current prices, billing intervals, and included compute from
the configured billing catalog into the initial HTML. Keep client-side refresh
and provide a useful unavailable state when the catalog cannot be read.

Do not hard-code historical prices or change checkout behavior.
A loading placeholder in fetched HTML is not proof that the rendered pricing
page fails; this change improves resilience and initial content availability.

## Validation and rollout

- Match the current page content before applying replacements.
- Keep canonical URLs and hreflang relationships intact unless a separate,
  verified defect warrants changing them.
- Align document titles, social titles, and structured-data names where relevant.
- Validate JSON-LD syntax and ensure it agrees with visible page content.
- Run the marketing site's existing build and relevant checks.
- Review desktop and mobile rendering.
- Test pricing with a successful catalog response and with a failed response.
- Test the documented first-task flow in a controlled account.
- Record the eventual deployment date; compare search performance over at least
  28 days while accounting for query, country, device, and position mix.

No ranking, click-through-rate, or authority-score increase is guaranteed.
Ahrefs Domain Rating and Moz Domain Authority are different metrics.

## Follow-up product work

Instrument signup, provider connection, first completed task, saved result, and
repeat task completion within seven days. Avoid collecting prompts, files,
credentials, or output contents in marketing analytics.

Record one authentic short workflow demonstration that includes necessary setup
and the finished output. Creator outreach and other public promotion are outside
this implementation brief.

## Public reference pages

- https://suparagent.ai/
- https://suparagent.ai/pricing/
- https://suparagent.ai/providers/claude-code/
- https://suparagent.ai/research/ai-agents-human-approval-controls/

Public text was checked on 16 December 2026 and may change before implementation.

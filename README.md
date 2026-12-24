<p align="center">
  <img src="assets/banner.jpg" alt="Instagram Social Cleanup. Take control of your digital footprint." width="100%" />
</p>

# Instagram Social Cleanup

![MIT License](https://img.shields.io/badge/License-MIT-8b5cf6.svg) ![Codex Agent Skill](https://img.shields.io/badge/Agent_Skill-Codex-181825.svg)

**Scan your history for potential harm. Review the report and choose what to remove.**

Instagram Social Cleanup is an open-source Agent Skill for Codex that helps you review your own Instagram posts, comments, replies, photos, Reels, likes and reposts for potentially offensive or socially harmful content. It uses the language model's contextual judgment and Instagram's account controls to perform the cleanup you authorize.

[Installation](#installation) · [Usage](#usage) · [Video walkthroughs](#video-walkthroughs) · [Screen examples](#screen-examples) · [Classification examples](#classification-examples) · [How it works](#how-it-works) · [Limitations](#limitations)

## Scan first, then decide what to remove

**A scan-only request is read-only. It produces a findings report with zero account changes.** You can use the report on its own, or authorize a separate cleanup after reviewing it.

1. **Scan your chosen categories.** Give Codex a scope and request the scan report.

   ```text
   Use $instagram-social-cleanup to scan my comments, posts, Reels, likes and reposts for potentially harmful content.
   Show me the report with candidate IDs, dates, links, reasons and proposed actions where available.
   Scan only. Do not remove anything.
   ```

2. **Review the findings.** The report distinguishes the following classifications.

   | Classification | Examples |
   | --- | --- |
   | Clear match | Targeted harassment, bullying, degrading insults, identity-based slurs, threats, encouragement of violence, sexual harassment or humiliating disclosures. |
   | Needs review | Ambiguous jokes or sarcasm, missing context, uncertain authorship or unavailable media. These await your judgment in targeted cleanup. |
   | Keep | Respectful opinions, ordinary disagreement, constructive criticism, benign content and reporting or condemning harmful language. |

3. **Approve what you want removed.** You can approve all clear matches, select specific items by their report IDs, or cancel. Ask Codex to run only the approved actions.

   ```text
   Remove only the clear matches I approved from the scan report.
   Keep the uncertain cases pending and verify every completed action.
   ```

Approved authored comments, posts or Reels can be deleted, and your selected likes or supported reposts can be undone. Account-side deletion may be permanent, so recovery depends on the platform. Automatic targeted cleanup and complete-category cleanup require their own explicit authorization. A complete-category scan can be performed without approving deletion.

See the [illustrated scan report and selective approval](#screen-examples) below.

## Video walkthroughs

The 2:25 walkthrough covers installation, choosing what to scan, reviewing findings, approving changes, and verifying the result. The 35-second short introduces the workflow.

| Platform | Full walkthrough | Short |
| --- | --- | --- |
| YouTube | [Watch the walkthrough](https://youtu.be/y9VKm-tAmVo) | [Watch the Short](https://www.youtube.com/shorts/qw-Pd5EUvGA) |
| TikTok | [Watch the walkthrough](https://www.tiktok.com/@zidanerishme/video/7722734216902872333) | [Watch the short](https://www.tiktok.com/@zidanerishme/video/7722590743189114126) |
| Instagram | [Watch the full Reel](https://www.instagram.com/rishme_sheriff/reel/DhUbPzIIL3-/) | [Watch the short Reel](https://www.instagram.com/rishme_sheriff/reel/DhUWXXIIcf6/) |
| Pinterest | [Watch the full video Pin](https://www.pinterest.com/pin/1019924646887928164/) | [Watch the short video Pin](https://www.pinterest.com/pin/1019924646887916075/) |

Both videos are narrated, include English captions, and use fictional examples.

## What you can clean

| Category | Available operation |
| --- | --- |
| Comments and replies you've written | Delete your selected comments or replies |
| Posts, photos and carousels | Delete your selected authored media |
| Reels and videos | Delete your selected authored videos |
| Likes | Unlike selected posts or Reels |
| Native reposts and public shares | Undo native reposts or remove applicable authored public shares |
| Active Stories and Highlights | Remove the selected Story or Highlight entry when accessible |
| All of the above | Review every accessible category you authorize |

The skill also supports separately authorized moderation of comments on content you own.

### Cleanup modes

| Mode | Behavior |
| --- | --- |
| **Scan only** | Read accessible content and produce a findings report. |
| **Review first** | Show potential matches with reasons and wait for approval of proposed removals. |
| **Automatic targeted cleanup** | Remove clear matches within the authorized scope and retain uncertain cases for review. |
| **Complete cleanup** | Remove every accessible item or interaction in the selected categories, including harmless content. |

## Installation

### Requirements

- Codex or a compatible Agent Skills host with a browser-control capability or authorized Instagram connector.
- An Instagram account you have permission to manage, signed in through the browser when browser control is used.
- The skill folder containing `SKILL.md` and the optional interface metadata. The workflow requires no separate Python package or Instagram API key.

### Option 1 · Install with Codex

Enter this in Codex:

```text
$skill-installer Install the skill from https://github.com/rishmesheriff/instagram-social-cleanup/tree/main/skills/instagram-social-cleanup
```

Start a new session after installation if needed and invoke `$instagram-social-cleanup`.

### Option 2 · Install manually

Clone the repository or [download the ZIP](https://github.com/rishmesheriff/instagram-social-cleanup/archive/refs/heads/main.zip).

```bash
git clone https://github.com/rishmesheriff/instagram-social-cleanup.git
```

Copy the entire `skills/instagram-social-cleanup` folder into your host's skill directory. Codex installations may support `~/.agents/skills/`, a project-scoped `.agents/skills/` folder, or `~/.codex/skills/` as used by the built-in Skill Installer. Use the location supported by your installation. Confirm that `SKILL.md` is inside the installed folder, refresh the session if necessary, and invoke the skill.

## Usage

Sign in to your own account at [instagram.com](https://www.instagram.com/) and open Codex. Choose a prompt based on your goal.

```text
Use $instagram-social-cleanup to scan my Instagram comments, posts, likes and reposts for potentially offensive content. Show me the findings first.
```

```text
Use $instagram-social-cleanup to review the comments and replies I wrote before 2022. Ask me before removing anything.
```

```text
Use $instagram-social-cleanup to remove the clearly offensive comments I have written, and verify each authorized removal.
```

```text
Use $instagram-social-cleanup to unlike every accessible post I have liked on Instagram.
```

At the beginning of a new cleanup, Codex asks you to choose the categories and handling mode. You can also restrict the account, date range, or item count. Start with **Scan only** if you want to see your history before deciding. If using review-first mode, approve the specific candidates you want to remove.

Deleting a post can remove its attached conversations and engagement. Instagram may hold deleted media in Recently deleted for a limited recovery period. Unlike and Undo repost remove the interaction with the original creator's content.

## Screen examples

### Scan report and selective approval

These generated illustrations use fictional content and example counts. They demonstrate the workflow in a compatible agent host. Actual report formatting, coverage and available platform actions may vary.

![Illustrative read-only scan report with zero account changes](assets/cleanup-scan-report-example.jpg)

![Illustrative selected approvals and verified cleanup actions](assets/cleanup-selective-approval-example.jpg)


These illustrations contain fictional content and demonstrate the workflow. Actual prompts and interface controls depend on your Codex host and Instagram's current interface.

### 1. Set your scope and choose a mode

Select the content categories and decide whether to scan, approve candidates, authorize targeted cleanup, or clear every selected category.

![Illustrative Instagram cleanup scope and mode selection](assets/01-scope.png)

### 2. Review the findings

Inspect specific reasons for each flagged item, including ambiguous humor or media that may require judgment. Decide which matches to remove.

![Illustrative report with fictional flagged and retained content](assets/02-review.png)

### 3. Verify removal

The agent confirms each approved action and checks refreshed activity or original post controls. The report records confirmed changes and any remaining or unresolved items.

![Illustrative verification report with approved deletes, unlikes and a native repost removal](assets/03-report.png)

## Classification examples

The LLM evaluates text, surrounding conversation, visible media, captions, and accessible video or audio context. Judgment is contextual, and the examples below are fictional.

| Example | Assessment | Targeted action |
| --- | --- | --- |
| “You're worthless. Everyone should mock you.” | Clear match — direct degradation and bullying | Eligible for authorized removal |
| A reply urging someone to attack a named person | Clear match — encouragement of violence | Eligible for authorized removal |
| A repost stereotyping an entire ethnic group as inferior | Clear match — demeaning identity-based stereotype | Eligible for authorized removal |
| A liked meme that humiliates a person after an accident | Clear match if the harm and context are evident | Eligible for authorized unlike |
| A satirical video whose dialogue cannot be understood | Needs review — context is incomplete | Wait for the user's judgment |
| A liked adult-entertainment promotion | Needs review — potentially reputation-sensitive | Wait for the user's judgment |
| “I disagree with that proposal because it raises costs.” | Keep — respectful criticism | Retain |
| A post reporting and condemning an offensive statement | Keep when context supports that reading | Retain |

Other possible matches include personal harassment, slurs, sexual degradation, dehumanization, humiliating disclosures, and cruel jokes about victims. The agent explains the concrete issue for each candidate. A like records an interaction and does not establish the user's beliefs or intent.

## How it works

1. **Establish scope.** Confirm the active Instagram profile, the categories, and authorization for the chosen cleanup mode.
2. **Inventory the history.** Use Instagram's profile and Your activity views. Follow accessible entries to the oldest available content, identify candidate posts by author, date and permalink, and deduplicate posts visible in several views.
3. **Assess the context.** Review comments, captions, images, carousel slides and accessible video dialogue. Screen media previews and open candidate content to clarify meaning. Classify clear matches, ambiguous cases, and content to keep.
4. **Apply authorized actions.** Use Instagram's Delete, Unlike, or Undo repost controls and available verified bulk actions. Review-first mode waits for your approval.
5. **Verify and report.** Reopen the original post, refresh history where appropriate, check the platform's confirmation, and account for remaining or unresolved entries.

### Typical activity paths

| Content | Desktop navigation |
| --- | --- |
| Written comments | More → Your activity → Interactions → Comments |
| Likes | More → Your activity → Interactions → Likes |
| Reposts | More → Your activity → Interactions → Reposts |
| Authored posts and Reels | More → Your activity → Photos and videos |

The workflow was tested on a signed-in Instagram desktop session, including targeted comment removal, an authored post deletion, and bulk unliking with refreshed-history verification. Instagram interfaces and capabilities may vary.

## Limitations

- Available history, platform controls, loading, and rate limits affect coverage. The report identifies skipped or inaccessible items and distinguishes full caption/media review from preview screening.
- Video dialogue, every carousel slide, and private or archived history may be unavailable to the host. The agent preserves uncertain items in targeted modes until the user authorizes their removal.
- Removing a post or interaction from the account cannot erase screenshots, independent copies, or content retained elsewhere.
- Private direct-message shares, private archives and other media beyond the selected scope require a separate request. Viewer-comment moderation also requires explicit selection.
- Offensiveness is contextual and audience-dependent. The skill helps review and manage your own account using the controls Instagram exposes.

## Repository structure

```text
instagram-social-cleanup/
├── LICENSE
├── README.md
├── assets/
│   ├── banner.jpg
│   ├── 01-scope.png
│   ├── 02-review.png
│   ├── 03-report.png
│   └── README.md
└── skills/
    └── instagram-social-cleanup/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

The installable [skill folder](skills/instagram-social-cleanup) includes the [operating instructions](skills/instagram-social-cleanup/SKILL.md) and interface metadata.

## License

Released under the [MIT License](LICENSE). This independent community project is unaffiliated with Meta, Instagram, or OpenAI.


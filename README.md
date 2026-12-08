# skills

Skills for Claude that help you think through products, services and go-to-market plans.

## Product Idea Review

A guided strategic interview that pressure-tests a product, service or go-to-market idea **before** you spend money or time on it. It's built on Pragmatic Marketing's 20 practical rules for product management: outside-in thinking, market facts over opinions, distinctive competence, positioning for each buyer, a real business case, and support for every stage of the sales cycle.

### How a session works

1. You describe the idea, what kind it is (a new product or service, or a marketing / go-to-market plan), the business it's for, and the decision coming up.
2. Claude interviews you **one question at a time** across five areas:
   - the problem and the market facts
   - why you, and for whom
   - buyers and positioning
   - the business case
   - go-to-market

   That's about 12–15 questions. Say **quick** for a 6–8 question version.
3. Claude acts as a **direct challenger**. It sorts each important claim into fact, informed opinion or assumption, and asks "How do you know that?". It also calls out common traps: a feature passed off as a reason to choose you, "everyone" as the target, positioning that never says what the product is, and tactics with no strategy behind them.
4. You can share notes, interview trackers or screenshots at any point. Claude takes answers from them instead of asking.
5. Say **skip**, **don't know**, or **wrap up** whenever you like.

### What you get

A strategy brief saved to `product-briefs/YYYY-MM-DD-<idea>.md` in the folder you're working in, containing:

- a **20-rule scorecard** (Met / Partial / Missed / Unknown / N/A, each with a reason)
- a **verdict**: Go, Go after evidence, Rework, or Stop
- an **evidence to-do list**: who to talk to, what to ask, how many people, and what answer would change the decision
- your positioning, buyers, pricing, success and stop criteria, and the ideas you parked

Bring the brief back later and Claude will update it with what you've learned. It adds a dated revision section and keeps the earlier history.

> Briefs can contain customer names and interview notes. Don't commit them to a public repo. This repo's `.gitignore` already excludes `product-briefs/`.

## Install

### Claude Code: as a plugin (recommended)

In Claude Code, run:

```
/plugin marketplace add tiabaithia/skills
/plugin install product-idea-review@tiabaithia-skills
```

### Claude Code: manual

Copy the `skills/product-idea-review` folder into your personal skills folder:

- macOS / Linux: `~/.claude/skills/`
- Windows: `C:\Users\<you>\.claude\skills\`

### Claude.ai (web and desktop apps)

1. Download this repo (**Code → Download ZIP**) and unzip it.
2. Zip **just** the `skills/product-idea-review` folder, so the zip contains the `product-idea-review` folder with `SKILL.md` inside it.
3. In Claude, open **Settings → Capabilities** and upload the zip in the **Skills** section. Skills need to be enabled for your account.

## Use it

Start a new conversation and say something like:

- "Talk me through a product idea"
- "Pressure-test this new service"
- "Review my go-to-market plan"

In Claude Code you can also type `/product-idea-review`.

## Credits and licence

The 20 rules come from the [Pragmatic Marketing Framework](https://www.pragmaticinstitute.com/). The commentary in `skills/product-idea-review/references/rules.md` is adapted from *Practical Rules for Product Management* by Maureen Rogers (© Pragmatic Marketing, Inc.). It has been paraphrased and restructured as interview prompts under the [Creative Commons Attribution 3.0](http://creativecommons.org/licenses/by/3.0) licence. This project isn't affiliated with or endorsed by Pragmatic Marketing / Pragmatic Institute.

Everything else in this repo is under the [MIT License](LICENSE).

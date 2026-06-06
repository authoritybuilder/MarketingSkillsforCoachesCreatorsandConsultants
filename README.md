# Marketing Skills for Coaches, Creators, and Consultants

*Created by Yasmin Cronin.*

A library of deep, practical marketing skills for AI agents, built for coaches, creators, and consultants who want to position, sell, and grow without sounding like everyone else.

Every skill is grounded in two reference layers: the universal marketing frameworks of the field's legends, and the behavioural science of the psychology and decision-making legends. The skills do not just give tips. They apply tested models, name their source, fit the advice to your exact business, and warn you where the work usually goes wrong.

Works with Claude Code, Codex, Cursor, Windsurf, and any agent that supports the [Agent Skills](https://agentskills.io) spec.

> The author name (Yasmin Cronin) is already set in this README, the `LICENSE`, and both files in `.claude-plugin/`. Before publishing, replace `YOUR-GITHUB-USERNAME` in the install commands and the homepage URL with your GitHub handle, and set the contact email in `.claude-plugin/marketplace.json`.

## What makes this different

Most marketing skill sets are thin checklists for software founders. This library is built for the expert business - selling a transformation, a programme, a service - and it is built on the canon, not on trends.

Five things set it apart:

1. **Two reference layers.** `marketing-canon` holds the marketing, copy, sales, and strategy frameworks. `psychology-canon` holds the behavioural science underneath them - why a tactic actually works on a real, biased, loss-averse mind. Every skill draws on both, with attribution.
2. **One business context, read everywhere.** `client-context` captures who you are, who you serve, and what you sell. Every skill reads it first, so output is specific to you, not generic.
3. **Operationalised, not just named.** Each skill turns its frameworks into concrete moves, templates, and a worked example for a coach, creator, or consultant - not a list of theory.
4. **Built to be debugged.** Every skill ends with explicit failure modes and a quality-bar checklist, so the agent self-checks before it hands you work.
5. **An orchestration layer.** `marketing-playbooks` sequences the skills into systems for real goals - launch a course, fill a roster, grow a newsletter, raise prices, fix a funnel.

## How the skills work together

```
        client-context          marketing-canon         psychology-canon
     (your business, buyer,    (the marketing, copy,    (the behavioural
      offers, positioning)      sales, strategy          science: why it
              |                  frameworks)              works on the mind)
              \________________________|________________________/
                                       |
                     every skill reads all three first
                                       |
                            marketing-playbooks
                   (routes your goal to a skill sequence)
                                       |
   ┌──────────────┬───────────┬────────┴────┬───────────────┬─────────────┐
   v              v           v             v               v             v
 Strategy      Offers      Content      Conversion        Proof         Growth
 positioning   offer-      content-     sales-page        social-       growth-and-
 niche-and-    design      strategy     sales-calls       proof         retention
  icp          pricing     copywriting  webinars-and-
 messaging-                email-        launches
  and-story                marketing
                           lead-magnets
                           content-
                            repurposing
```

Each skill ends with a "Related skills" section that maps the cross-references in full.

## The two canons

### Marketing canon
The marketing, copy, sales, and strategy frameworks, by area:

- **Strategy and market** - Drucker (customer focus), Kotler (STP), Kim and Mauborgne (Blue Ocean, ERRC), Godin (smallest viable audience), Abraham (three ways to grow, preeminence).
- **Awareness** - Schwartz (five stages of awareness and sophistication), Collier (enter the conversation).
- **Positioning** - Ries and Trout, Dunford, Sinek.
- **Offers and price** - Hormozi (value equation, Grand Slam Offer), Brunson (value ladder), value-based pricing.
- **Persuasion and story** - Cialdini, Blair Warren, Heath brothers (SUCCESs), Miller (StoryBrand SB7), Brunson (Epiphany Bridge).
- **Copy** - Kennedy (salesmanship in print), Hopkins (scientific advertising), Ogilvy, Caples, Sugarman, Halbert, Dan Kennedy, AIDA and PAS.
- **Sales and launches** - Rackham (SPIN), Voss (tactical empathy), Walker (PLF), Brunson (Perfect Webinar).
- **Brand growth** - Sharp (mental and physical availability).

### Psychology canon
The behavioural science the frameworks rest on:

- **How behaviour happens** - Kahneman (System 1 and 2), Fogg (B=MAP), Heath brothers (Switch: Rider, Elephant, Path).
- **Value and price** - Kahneman and Tversky (prospect theory, loss aversion, anchoring, framing), Ariely (decoy effect, the power of FREE, the pain of paying), Thaler (endowment, mental accounting, choice architecture).
- **Action, sharing, staying** - Cialdini (influence, pre-suasion), Berger (STEPPS, friction), Eyal (Hooked), Deci and Ryan (self-determination), Pink (Drive).
- **The shape of an experience** - Kahneman (peak-end), Heath brothers (Power of Moments), Zeigarnik (open loops), goal-gradient, fresh-start, the IKEA effect.
- **Belief and resistance** - Festinger (dissonance and commitment), Brehm (reactance), Christensen and Moesta (Jobs To Be Done).

Full definitions and attributions live in `skills/marketing-canon/SKILL.md` and `skills/psychology-canon/SKILL.md`.

## Available skills (19)

| Skill | What it does |
| --- | --- |
| client-context | Foundation. Captures your business, audience, offers, positioning, and voice so every skill is specific to you. |
| marketing-canon | Foundation. The marketing, copy, sales, and strategy frameworks with attribution. |
| psychology-canon | Foundation. The behavioural science behind the frameworks - why tactics work on the mind. |
| marketing-playbooks | Orchestration. Routes a goal to the right sequence of skills (launch, fill a roster, grow a newsletter, raise prices, fix a funnel). |
| positioning | Own a distinct category and a word in the buyer's mind (Ries and Trout, Dunford, Sinek, Blue Ocean, JTBD). |
| niche-and-icp | Choose a narrow market and define one vivid ideal client (Godin, Kotler, Halbert, JTBD, Schwartz). |
| messaging-and-story | Build a clear core message and an origin story that sells (Miller, Brunson, Sinek, Heath, System 1). |
| offer-design | Build offers people feel stupid refusing, and a value ladder (Hormozi, Brunson, Abraham, JTBD, loss aversion). |
| pricing | Price from value using behavioural psychology (Hormozi, anchoring, decoy effect, pain of paying). |
| content-strategy | Plan content that grows an audience and moves it to buy (Schwartz, Sharp, STEPPS, Hooked). |
| copywriting | Headlines, hooks, and pages that move people (Ogilvy, Hopkins, Caples, Schwartz, Sugarman, System 1). |
| email-marketing | Sequences and broadcasts that nurture and convert (Brunson, Collier, Cialdini, Zeigarnik, fresh-start). |
| lead-magnets | Opt-ins that grow a list with the right buyers (Hormozi, Godin, Fogg, the IKEA effect). |
| content-repurposing | Turn one flagship piece into a week of channel-native content (Sharp, Heath, STEPPS). |
| sales-page | Long-form pages that convert (Schwartz, AIDA and PAS, Miller, Cialdini, anchoring, loss aversion). |
| sales-calls | Discovery and close conversations without pressure (Rackham SPIN, Voss, reactance, commitment). |
| webinars-and-launches | Launches and webinars that sell (Walker PLF, Brunson Perfect Webinar, scarcity, peak-end). |
| social-proof | Gather and present proof that lowers buying risk (Cialdini, unity, Hopkins, perceived likelihood). |
| growth-and-retention | Grow revenue from your existing base (Abraham, peak-end, IKEA effect, goal-gradient, self-determination). |

## Installation

### Option 1 - npx skills (recommended)

```bash
# Install all skills
npx skills add YOUR-GITHUB-USERNAME/marketing-skills

# Install specific skills
npx skills add YOUR-GITHUB-USERNAME/marketing-skills --skill positioning offer-design

# List available skills
npx skills add YOUR-GITHUB-USERNAME/marketing-skills --list
```

### Option 2 - Claude Code plugin

```bash
# Add the marketplace
/plugin marketplace add YOUR-GITHUB-USERNAME/marketing-skills

# Install the plugin
/plugin install marketing-skills@marketing-skills
```

### Option 3 - Clone and copy

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/marketing-skills.git
cp -r marketing-skills/skills/* .claude/skills/
```

## First run

Start by setting up your context. Ask your agent:

```
"Set up my client context"
```

It will work through the `client-context` questions and save a `context.md` to your project. Every skill reads it after that.

## Usage

Then either name a task, or state a goal and let the playbooks route it:

```
"Help me position my consulting business so I stop sounding like everyone else"
→ positioning

"Design an offer and a value ladder for my coaching programme"
→ offer-design

"My funnel isn't converting - where do I start?"
→ marketing-playbooks (diagnoses top-down, then routes)

"I have 3,000 subscribers and almost no income"
→ marketing-playbooks (grow-and-monetise sequence)
```

## Publishing this to your own GitHub

```bash
cd marketing-skills
git init
git add .
git commit -m "Marketing skills v2.0.0"
git branch -M main
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/marketing-skills.git
git push -u origin main
```

Members install with any of the three options above.

## About the author

Built by Yasmin Cronin. This library packages the frameworks of the marketing, business, and psychology legends into an installable system for coaches, creators, and consultants. Use it, adapt it, and make it your own.

## License

[MIT](LICENSE). Use, adapt, and rebrand freely.

## Attribution

The frameworks referenced throughout belong to their authors. This library applies and teaches them; it does not replace the original works. When you want to go deeper on any framework, the source book is named in `marketing-canon` or `psychology-canon`.

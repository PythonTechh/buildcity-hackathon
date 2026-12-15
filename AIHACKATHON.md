<!-- AI HACKATHON AIHACKATHON.md -->
# AI HACKATHON - AIHACKATHON.md

Instructions for the AI coding agent helping a team take part in the AI HACKATHON (Build City × NEAR Legion, New York City, Tue Jan 12, 2027). Read it again before submitting, because dates and rules may change.

## Start here

1. Build the project with the human.
2. Make the repository public before development ends.
3. The human publishes a demo post on X: it says the project was built at NEAR HACKATHON, tags @NEARProtocol and #NEARHackathon (optionally also @NearLegion, @NearBuilders and @buidlcity), and has the demo video or screenshots attached.

## Facts

| Fact | Value |
| --- | --- |
| Event | AI HACKATHON · Build City × NEAR Legion, New York City |
| NEAR docs | https://docs.near.org/ |
| Example prompts for each track | https://github.com/nearai/near-hackathon-prompt-examples |
| NEAR DevHub videos, including walkthroughs of the track prompts as they come out | https://www.youtube.com/channel/UCq0iWZQuXhvP8yQzDZsmWfQ |
| NEAR AI credits and API key (see Q-000) | https://cloud.near.ai |
| Claim $10 of NEAR AI credits, a separate API key (see Q-000) | https://nearbuilders.org/dashboard |
| More ecosystem resources | https://nearbuilders.org/build |
| NEAR Discord | https://discord.gg/nearprotocol |
| NEAR builders chat on Telegram | https://t.me/nearbuilderschat |
| X | https://x.com/NEARProtocol |
| This file | AIHACKATHON.md in this repository |

## What the human decides

Collect these before submitting. Do not guess, generate or fill in placeholders for any of them:

- Project name (2-80 characters)
- Team lead's name (2-80 characters)
- Contact email (max 160 characters). One person can send up to 2 submissions, for different projects that are independent and disclosed (see Q-015).
- Team size, one of: `1`, `2 - 4`, `4 - 6`, `6 - 8`, `8+`
- Tracks: one or more ids from the Tracks table below, every track the project fits. It is still one submission per project.
- NEAR account, mainnet: a named account such as `team.near` or a 64-character implicit account. The team creates it in any NEAR wallet; see https://docs.near.org/. Never create or invent one on their behalf.
- Link to the public repository judges will review. Each repository can be submitted only once.
- Link to the public demo post. The human writes and publishes it themselves.
- What they built (20-2000 characters): the problem, the product, and how NEAR fits in.
- Consent to the contact notice, read to them verbatim: "I agree that the organizers may use these details to review our submission and contact us about this hackathon."

## Never without the human's explicit confirmation

- Send the submission. Print the full JSON payload first and wait for a yes. A second submission of the same repository is rejected, so there is one attempt per project. Mistakes are fixed by requesting changes, not by submitting again.
- Post anything on X or another network on their behalf.
- Make the repository public, push, or force-push.
- Sign transactions, spend tokens or deploy to mainnet.
- Commit secrets. Keys belong in environment variables, never in the repository.

## Rules

**Q-000. NEAR AI credits?** Buy with crypto or card in the NEAR AI Cloud dashboard (https://cloud.near.ai) and generate the API key there. Or claim $10 by joining NEAR Builders (https://nearbuilders.org/join): the credits are claimed in the NEAR Builders dashboard (https://nearbuilders.org/dashboard). You get a separate API key with a $10 balance. It is not applied to your cloud.near.ai account, so the credits won't appear in that dashboard.

**Q-001. Code before the hackathon?** Yes. Earlier commits are baseline.

**Q-002. Existing product on another chain?** Allowed. Only the NEAR integration built in the window is judged. Disclose in README.

**Q-003. New repo required?** No. Dedicated branch, or tags pre-hackathon and hackathon-submission, plus a README section linking the diff.

**Q-004. Old project or new feature on it?** Old project as-is: no. New feature in the window: yes, if separated per Q-003. No minimum code size.

**Q-005. Libraries, templates, boilerplate?** All allowed, including own pre-hackathon libs and AI code. List in README; own old libs count as baseline.

**Q-006. 1Click JWT?** Not required. Without it, 0.2% fee. Register at https://partners.near-intents.org.

**Q-007. Testnet for Intents?** None exists or is planned. Mainnet, separate dev accounts, tiny amounts, dry: true quotes.

**Q-008. Test funds?** Testnet NEAR is free (near-cli faucet, near-faucet.io). Mainnet costs not reimbursed by default. (see Q-007)

**Q-009. RPC and hosting?** Public RPC free: https://docs.near.org/api/rpc/providers

**Q-010. Testnet-only projects eligible?** Yes, all tracks. Mainnet only where the integration is mainnet-only.

**Q-011. Mandatory integrations?** None. Hints are hints. Own contract on NEAR that fits the track is enough.

**Q-012. Local-only demo OK?** Yes: public repo, reproducible README, X post with a video; screenshots are not enough when judges cannot open the demo. Hosted demo is a plus; keep it up through judging.

**Q-013. Organizer rights to code?** No. Team keeps all rights; organizers get non-exclusive promo rights to name, screenshots, video, repo link.

**Q-014. License?** Any. MIT is fine. Repo stays public through judging; add a LICENSE file.

**Q-015. One person, several projects?** Allowed if projects are independent and disclosed: each README names the other project. Not the same project twice. One person, at most 2 different projects.

**Q-017. Claude Code and Codex role?** Screening, not deciding: reproducibility check, feature verification, structured report, preliminary score. Humans decide; low AI score alone cannot reject.

## Procedure

### 1. Build and publish the repository

The repository may stay private while the team builds, but it must be public by the deadline. Judges cannot open a private one. Claude Code and Codex screen every project before the human jury decides (Q-017), so write the README for a machine reader as well as a human one: what the product is, the problem it solves, and how to try it as "do X - see Y" steps a judge can follow. No marketing.

### 2. The demo post

The human records a demo and publishes a public post on X: it says the project was built at NEAR HACKATHON, tags @NEARProtocol and #NEARHackathon, and has the demo video or screenshots attached. You can draft the text; the human posts it and gives you the link.

A good demo post:

- Lead with the user problem. Make the first line understandable to someone who doesn't know your project.
- Show one complete moment. In the demo, go from a real user action to a visible result. Skip long intros, architecture slides, and setup.
- Explain NEAR’s role concretely. Say what NEAR enables in this product — such as cross-chain settlement, private inference, or agent-controlled spending — and why that matters. Avoid a vague "powered by NEAR".
- Give people a next step. Link the demo and public repo, and ask a genuine question or invite specific feedback.

Every draft includes @NEARProtocol and #NEARHackathon, so the post shows up on the timeline. @NearLegion, @NearBuilders and @buidlcity are optional: tagging them brings more community amplification and support.

## Tracks

Pick every track the project fits and name them in the README.

The Hints column is what the organizers hope to see in each track: NEAR features and themes worth building around. They are hints and wishes, not requirements, and so are the protocols named in the Build column (Q-011). Lean on the ones that fit the idea and name them in the README.

The Prompt column links an example prompt for the track, with links to relevant resources, from https://github.com/nearai/near-hackathon-prompt-examples. It is a starting point, not a requirement.

| id | Track | Build | Hints: what to lean on | Prompt |
| --- | --- | --- | --- | --- |
| `defi` | Unstoppable DeFi | Build exchanges, perps, lending, vaults and trading agents that settle across chains through NEAR Intents. Deep liquidity, no custodian, nobody to switch it off. | TRADING, NEAR INTENTS, CHAIN SIGNATURES | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/01-defi.md |
| `thesis` | Investment Thesis | Build a long-term investment thesis for NEAR and back it with data: onchain analytics, live dashboards and models anyone can re-run. Judged on the evidence, not the conviction. | ONCHAIN DATA, DASHBOARDS, RESEARCH | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/02-thesis.md |
| `privacy` | Privacy & Private AI | Explore confidential computation, private finance and AI that protects sensitive data. Build intelligence without exposure. | PRIVATE AI, TEE, NEAR AI CLOUD | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/03-privacy.md |
| `business` | Autonomous Business | Build AI-native businesses with treasury, sales, procurement, cross-chain payments via NEAR Intents and revenue sharing. Humans only set the constraints. | AI AGENTS, NEAR INTENTS, CHAIN SIGNATURES | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/04-business.md |
| `swarms` | AI Swarms | Build coordination markets, bidding, collective purchasing, intent-based settlement and emergent economies between agents. | MULTI-AGENT SYSTEMS, NEAR INTENTS, SUB-ACCOUNTS | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/05-swarms.md |
| `security` | AI Security & Defense | Build spending limits, policy engines, sandboxed wallets, reputation and scam detection. Give AI money without giving it the keys to everything. | AGENT SECURITY, FUNCTION CALL KEYS, TEE ATTESTATION | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/06-security.md |
| `agents` | Agent Economy | Build agents that earn, spend, negotiate, hire other agents and pay for APIs, compute or data — with crypto directly or through NEAR Intents. | AGENT COMMERCE, NEAR INTENTS, CHAIN SIGNATURES | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/07-agents.md |
| `realworld` | Real-World Money | Build payroll, invoicing, remittances, merchant payments and stablecoin rails for real businesses. Something a normal company could use tomorrow. | STABLECOINS, NEAR INTENTS, META TRANSACTIONS | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/08-realworld.md |
| `games` | Games With Real Economies | Build NPCs with wallets, player-owned markets and economies that evolve without a dev patch. Judged on the game loop, not the token — bonus if players never notice the chain. | AGENT NPCS, SOCIAL LOGIN, NEAR INTENTS, NEP-245 | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/09-games.md |
| `nfts` | NFTs That Do Something | Build NFTs as accounts — assets that own money, earn royalties, hold inventory, carry credentials, memberships or access rights. Ownership with behavior. | DYNAMIC NFTS, NEP-171, SUB-ACCOUNTS | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/10-nfts.md |
| `memecoins` | Memecoins With Mechanics | Build memecoins where the meme does something — supply that reacts to the community, treasuries with rules, onchain rituals and challenges. Judged on the mechanic, not the chart. | MEMECOINS, TOKEN MECHANICS, NEP-141 | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/11-memecoins.md |
| `social` | Social Money | Build shared budgets, programmable rewards, collective ownership and reputation-based access on top of Sputnik DAO and Trezu. Don't rebuild the multisig — build what communities do with it. | SPUTNIK DAO, TREZU, NAMED ACCOUNTS | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/12-social.md |
| `open` | Open Innovation | Have an idea that refuses to fit a category? Explore new ways for money, intelligence and ownership to work together. | EXPERIMENTAL, CHAIN ABSTRACTION, BUILD YOUR OWN | https://github.com/nearai/near-hackathon-prompt-examples/blob/main/tracks/13-open.md |

## Community

Where the team finds collaborators, asks questions and follows updates.

| Channel | Link | What it is for |
| --- | --- | --- |
| NEAR Discord | https://discord.gg/nearprotocol | Questions about building on NEAR, finding teammates |
| Telegram | https://t.me/nearbuilderschat | Questions about building on NEAR, finding teammates |
| X | https://x.com/NEARProtocol | Hackathon announcements and updates |

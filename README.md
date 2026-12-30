# Seller Agent Skills

> **Status: private test version.** This pack is being tested locally and is not published yet. Do not redistribute it until a public release is announced.

A small pack of **Agent Skills** for small online sellers. Each skill is a plain Markdown file (`SKILL.md`) that teaches an AI coding agent — such as Claude Code or Codex — how to do one seller job well: the workflow, the questions to ask first, the exact output format, quality checks, and the guardrails to respect.

You do not need to be a programmer. You describe what you want in plain words (English, French, or Arabic), and the agent follows the skill step by step, showing you drafts and results for approval before anything is published, sent, or changed.

## The 4 skills

| Skill | What it does |
|---|---|
| [`scrape-to-excel`](skills/scrape-to-excel/SKILL.md) | Turn public web pages (a catalog, a price list, a directory) into a clean, organized Excel workbook with one row per item and image/link columns. |
| [`competitor-review-mining`](skills/competitor-review-mining/SKILL.md) | Read competitors' public reviews and turn complaints into a fix list: what buyers hate, what they love, and how your product can be better. |
| [`etsy-listing-seo`](skills/etsy-listing-seo/SKILL.md) | Write or improve an Etsy listing: front-loaded title, 13 tags within the 20-character limit, description, and FAQ — without inventing product facts. |
| [`pinterest-pin-planner`](skills/pinterest-pin-planner/SKILL.md) | Plan a batch of Pinterest pins: free-value hooks, titles, descriptions, boards, schedule, and where each pin should link. |

## What is an Agent Skill?

An Agent Skill is a folder containing a `SKILL.md` file with two parts:

1. **Frontmatter** — a `name` and a `description` that tells the agent *when* to use the skill (including the phrases a user might say).
2. **Instructions** — the workflow, inputs to ask for, output format, quality checks, and safety rules.

When your request matches a skill's description, the agent loads those instructions and follows them instead of improvising. The same skill files work across agents that support the Agent Skills format.

## Install / use

### Claude Code

Copy the skill folders you want into your skills directory:

```bash
# Personal skills (available in every project)
cp -r skills/scrape-to-excel ~/.claude/skills/

# Or project skills (only inside one project)
cp -r skills/scrape-to-excel .claude/skills/
```

Then start Claude Code and ask in plain words, for example: *"Scrape this public catalog page into an Excel file with titles, prices, and image links."* The matching skill loads automatically. You can also invoke a skill explicitly by name if your agent supports it.

### Codex and other agents

Copy the skill folders into the skills directory your agent reads (for Codex, typically `~/.codex/skills/`), or point the agent at this repository and ask it to follow the relevant `SKILL.md`. If your agent has no skills support, paste the `SKILL.md` contents into the chat as instructions — the workflow still works.

### No agent? Use them as checklists

Each `SKILL.md` is written to be readable by a human. You can follow the workflow, output format, and quality checks yourself, or paste a skill into any AI chat as a prompt.

## Example prompts

See [`examples/prompts.md`](examples/prompts.md) for ready-to-copy prompts in English, French, and Arabic. A few examples:

- "Scrape this public product catalog into Excel: title, price, product link, and all image links. Show me a 5-row sample first."
- "Mine the negative reviews of these three competitor listings and give me a fix list ranked by how often each complaint appears."
- "Rewrite my Etsy title and tags for maximum search visibility. Do not invent any material or size I didn't give you."
- "Plan 14 Pinterest pins for the next 7 days, 2 per day, mixing seasonal hooks with evergreen free printables."

## Safety and rules (built into every skill)

These skills are designed to keep the seller in control and inside platform rules:

- **Respect site terms and `robots.txt`.** No bypassing paywalls, logins, rate limits, or anti-bot protections. Only collect data the site makes public and allows to be collected.
- **No personal data.** Never scrape or store people's names, emails, addresses, or private messages.
- **Approval before action.** The agent must show the exact draft — message, listing change, pin batch, price change — and wait for the seller's explicit approval before publishing, sending, or changing anything.
- **Never invent product facts.** Materials, sizes, certifications, and delivery times come from the seller or the product itself, never from a guess. Unknown fields stay blank or are marked "to confirm".
- **Honest marketing.** No fake reviews, no misleading claims, no copying competitors' text or images. Learn from competitors; do not clone them.

## En français (résumé)

**Seller Agent Skills** est un petit pack de compétences pour agents IA (Claude Code, Codex, etc.), pensé pour les petits vendeurs en ligne. Quatre compétences : transformer des pages publiques en fichier Excel propre, analyser les avis négatifs des concurrents pour en faire une liste d'améliorations, optimiser un titre et des tags Etsy sans inventer d'informations produit, et planifier des épingles Pinterest. Chaque compétence impose des garde-fous : respecter les conditions des sites et `robots.txt`, ne jamais contourner un paywall ou une connexion, ne pas collecter de données personnelles, et toujours montrer le brouillon exact au vendeur pour approbation avant de publier, envoyer ou modifier quoi que ce soit. Version de test privée, pas encore publiée.

## بالعربية (ملخص)

**Seller Agent Skills** هي مجموعة صغيرة من المهارات لوكلاء الذكاء الاصطناعي (مثل Claude Code وCodex)، مصممة للبائعين الصغار على الإنترنت. أربع مهارات: تحويل الصفحات العامة إلى ملف Excel منظم، تحليل التقييمات السلبية للمنافسين وتحويلها إلى قائمة تحسينات، تحسين عنوان ووسوم منتج على Etsy دون اختراع أي معلومة عن المنتج، وتخطيط منشورات Pinterest. كل مهارة تفرض قواعد أمان: احترام شروط المواقع وملف `robots.txt`، وعدم تجاوز جدران الدفع أو تسجيل الدخول، وعدم جمع البيانات الشخصية، وعرض المسودة الدقيقة على البائع للموافقة قبل نشر أو إرسال أو تغيير أي شيء. هذه نسخة تجريبية خاصة، غير منشورة بعد.

## License

MIT — see [LICENSE](LICENSE). You may use, copy, and adapt these skills, including commercially, as long as the copyright notice is kept.

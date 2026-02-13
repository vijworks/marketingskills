# Marketing Skills → JarvisOS GTM Engine: AEO-Autonomous Analysis

*Review Date: 2026-02-13*

This document maps the 25 marketing skills in this repository to what can be emulated and run autonomously inside the **JarvisOS GTM Engine**, with specific focus on **AEO (Answer Engine Optimization)** capabilities.

---

## Executive Summary

Of the 25 skills in this repo, **18 have direct GTM Engine applicability** and **12 can run fully autonomously** without human-in-the-loop for every step. The AEO Engine specifically benefits from 8 skills that can generate, structure, and optimize content for AI citation at scale.

The biggest wins for JarvisOS come from combining three layers:
1. **Foundation layer** — product-marketing-context auto-generates the positioning DNA
2. **Content factory layer** — copywriting, content-strategy, email-sequence, social-content produce assets
3. **Optimization layer** — schema-markup, programmatic-seo, AEO/GEO patterns, page-cro refine for discoverability

---

## Tier 1: Fully Autonomous — Build These First

These skills require minimal human input once configured and can run on schedules or triggers.

### 1. Product Marketing Context (Foundation)

**Skill**: `product-marketing-context`
**GTM Engine Role**: The "DNA" file that every other autonomous skill reads from.
**Autonomy**: Auto-draft from codebase (README, landing pages, package.json). Refreshes when product changes are detected.
**AEO Relevance**: HIGH — Consistent brand positioning across all generated content is critical for AI systems to build a coherent entity profile.

**Implementation in JarvisOS:**
- On repo change → re-scan codebase → regenerate `.claude/product-marketing-context.md`
- Serves as the shared state object for all downstream GTM tasks
- Versioned so drift can be tracked

---

### 2. AEO/GEO Content Patterns (Core AEO Engine)

**Skill**: `seo-audit` → `references/aeo-geo-patterns.md`
**GTM Engine Role**: The formatting engine that structures all content for AI citation.
**Autonomy**: FULL — These are deterministic content templates.
**AEO Relevance**: CRITICAL — This is the AEO Engine itself.

**Patterns to emulate as autonomous formatters:**

| Pattern | Trigger | Auto-Apply To |
|---------|---------|---------------|
| Definition Block | "What is X?" queries detected | Glossary pages, feature pages |
| Step-by-Step Block | "How to X" queries detected | Tutorial content, docs |
| Comparison Table | "X vs Y" queries detected | Competitor pages, alternative pages |
| Pros/Cons Block | "Is X worth it?" queries | Review content, evaluation pages |
| FAQ Block | Multiple questions on topic | All content pages (appended) |
| Listicle Block | "Best X", "Top X" queries | Roundup content |
| Statistic Citation Block | Any claim needing proof | All content (GEO enrichment) |
| Expert Quote Block | Authority signal needed | Thought leadership, reports |
| Evidence Sandwich Block | Complex claims | Data-driven content |
| Self-Contained Answer Block | Quotable statements needed | All content (GEO enrichment) |

**Implementation in JarvisOS:**
- Content passes through an AEO formatter pipeline before publish
- Each content block is tagged with its pattern type
- Automated validation: Does every page have at least 1 FAQ block, 1 definition block, and 1 self-contained answer block?
- Voice search optimization: auto-generate 30-word answer variants

---

### 3. Schema Markup Generator

**Skill**: `schema-markup`
**GTM Engine Role**: Auto-generates JSON-LD structured data for every page.
**Autonomy**: FULL — page type → schema template → output.
**AEO Relevance**: HIGH — Structured data is how search engines and AI systems identify entity types, relationships, and facts.

**Implementation in JarvisOS:**
- Page type detection → auto-select schema (Article, Product, FAQPage, HowTo, SoftwareApplication, Organization)
- Auto-populate from product-marketing-context
- Combine via `@graph` for multi-type pages
- Validation against Google Rich Results Test API
- Auto-inject FAQ schema for every page with Q&A content

---

### 4. Programmatic SEO at Scale

**Skill**: `programmatic-seo`
**GTM Engine Role**: Template-based page generation at scale.
**Autonomy**: HIGH — once templates and data sources are configured.
**AEO Relevance**: HIGH — Comparison, integration, and glossary pages are prime AEO targets.

**Playbooks most relevant for autonomous AEO:**

| Playbook | AEO Value | Why |
|----------|-----------|-----|
| Comparisons ("X vs Y") | Very High | AI systems frequently answer comparison queries |
| Glossary ("What is X") | Very High | Definition queries are the #1 AEO opportunity |
| Integrations ("X + Y") | High | Technical queries with structured answers |
| Personas ("X for Y") | High | Long-tail queries AI systems surface |
| Templates | Medium | Utility content with high engagement signals |

**Implementation in JarvisOS:**
- Data pipeline: keyword patterns → template selection → content generation → AEO formatting → schema injection → publish
- Hub-and-spoke architecture auto-generated
- Internal linking graph maintained automatically
- Quality gate: reject pages below uniqueness threshold

---

### 5. Email Sequence Engine

**Skill**: `email-sequence`
**GTM Engine Role**: Lifecycle email generation and optimization.
**Autonomy**: FULL — sequence type → copy generation → scheduling.
**AEO Relevance**: INDIRECT — Emails drive engagement signals that boost domain authority, which improves AEO citation rates.

**Autonomous sequences to emulate:**
- Welcome (5-7 emails)
- Onboarding (activation-focused)
- Nurture (value-first content)
- Re-engagement (churning users)
- Launch announcements

**Implementation in JarvisOS:**
- Trigger-based: signup → welcome sequence, stalled user → re-engagement
- Copy generated from product-marketing-context + email templates
- Subject line variants auto-generated for A/B testing
- Integration: Resend (MCP), Customer.io, or Mailchimp (MCP)

---

### 6. Social Content Factory

**Skill**: `social-content`
**GTM Engine Role**: Multi-platform content calendar and post generation.
**Autonomy**: FULL — content pillars → post generation → scheduling.
**AEO Relevance**: MEDIUM — Social signals and brand mentions across platforms build entity recognition for AI systems.

**Implementation in JarvisOS:**
- Content pillars from product-marketing-context
- Repurposing engine: blog post → Twitter thread → LinkedIn post → short-form video script
- Hook formula library (auto-selected per platform)
- Calendar generation with posting cadence per platform
- Engagement tracking via analytics integrations

---

### 7. Copywriting Engine

**Skill**: `copywriting` + `copy-editing`
**GTM Engine Role**: Page copy generation and quality assurance.
**Autonomy**: FULL — page type → framework selection → copy generation → 7-sweep editing.
**AEO Relevance**: HIGH — Clear, structured, well-edited copy is what AI systems prefer to cite.

**Implementation in JarvisOS:**
- Page type detection → appropriate framework (PAS, AIDA, Before/After/Bridge)
- Auto-generate: headline, subhead, body sections, CTAs, meta tags
- 7-sweep editing pipeline: Clarity → Voice → So What → Prove It → Specificity → Emotion → Zero Risk
- AEO overlay: ensure every page section has a self-contained answer block

---

### 8. Competitor Alternative Pages

**Skill**: `competitor-alternatives`
**GTM Engine Role**: Automated competitor comparison content.
**Autonomy**: HIGH — competitor list → page generation.
**AEO Relevance**: VERY HIGH — "Alternative to X" and "X vs Y" are among the highest-value AEO queries.

**Page types to auto-generate:**
1. "[You] vs [Competitor]" pages
2. "[Competitor] alternatives" pages
3. "Best [category] tools" roundup pages

**Implementation in JarvisOS:**
- Competitor list from product-marketing-context
- Auto-research competitor features, pricing, reviews
- Comparison table generation (AEO comparison pattern)
- Schema markup: auto-inject Product + FAQ schema
- Refresh cycle: re-check competitor data monthly

---

## Tier 2: Semi-Autonomous — Human Reviews Output

These skills can generate drafts and recommendations autonomously but benefit from human review before execution.

### 9. Content Strategy Planner

**Skill**: `content-strategy`
**GTM Engine Role**: Topic cluster identification and content calendar generation.
**Autonomy**: MEDIUM — Can auto-identify pillars and topics; human selects priorities.
**AEO Relevance**: HIGH — Topic cluster architecture is how AI systems understand your domain expertise.

**What runs autonomously:**
- Content pillar identification from product-marketing-context
- Keyword research by buyer stage (awareness → decision)
- Forum/Reddit mining for content gaps
- Scoring matrix (Customer Impact × Content-Market Fit × Search Potential)

---

### 10. Page CRO Analyzer

**Skill**: `page-cro`
**GTM Engine Role**: Automated conversion audit for any marketing page.
**Autonomy**: MEDIUM — Can analyze and recommend; implementation needs dev work.
**AEO Relevance**: MEDIUM — Higher conversion = more engagement signals = better AEO authority.

**What runs autonomously:**
- Value prop clarity scoring
- CTA analysis (placement, copy, contrast)
- Trust signal audit
- Objection coverage check against product-marketing-context
- A/B test hypothesis generation

---

### 11. Launch Strategy Orchestrator

**Skill**: `launch-strategy`
**GTM Engine Role**: Phased launch plan generation.
**Autonomy**: MEDIUM — Generates full plan, but execution requires team coordination.
**AEO Relevance**: MEDIUM — Launch events create citation-worthy content (press, reviews, comparisons).

**What runs autonomously:**
- ORB channel strategy (Owned/Rented/Borrowed) recommendations
- 5-phase plan generation with checklist
- Email sequence generation for each phase
- Product Hunt listing draft
- Post-launch content plan

---

### 12. Paid Ads Campaign Designer

**Skill**: `paid-ads`
**GTM Engine Role**: Campaign structure and ad copy generation.
**Autonomy**: MEDIUM — Generates campaigns; requires account access for execution.
**AEO Relevance**: LOW direct, but paid traffic drives engagement signals.

**What runs autonomously:**
- Campaign structure recommendation
- Ad copy variants (headline, description, CTA)
- Audience targeting strategy
- Platform selection based on ICP

---

### 13. Referral Program Designer

**Skill**: `referral-program`
**GTM Engine Role**: Referral/affiliate program design and copy.
**Autonomy**: HIGH for design, MEDIUM for implementation.
**AEO Relevance**: MEDIUM — Referral programs generate mentions and brand signals across the web.

---

### 14. Pricing Strategy Advisor

**Skill**: `pricing-strategy`
**GTM Engine Role**: Pricing page optimization and tier design.
**Autonomy**: MEDIUM — Can recommend structures; needs market validation.
**AEO Relevance**: HIGH — Pricing pages are among the most queried by AI systems ("How much does X cost?").

---

### 15. A/B Test Planner

**Skill**: `ab-test-setup`
**GTM Engine Role**: Hypothesis generation and test design.
**Autonomy**: HIGH for design, requires implementation for execution.
**AEO Relevance**: LOW direct, but optimized pages perform better in AI citation.

---

## Tier 3: Supporting Skills — Enhance the Engine

### 16. Marketing Psychology Library
**Skill**: `marketing-psychology` — 70+ mental models for copy and strategy. Embedded as a reference library for the copywriting and CRO engines.

### 17. Marketing Ideas Generator
**Skill**: `marketing-ideas` — 139 ideas across 14 categories. Acts as a brainstorming module when the GTM Engine needs new tactics.

### 18. Free Tool Strategy
**Skill**: `free-tool-strategy` — Designs marketing tools (calculators, analyzers). High AEO value because free tools generate backlinks and citations.

---

## AEO Engine: Autonomous Pipeline Architecture

Based on the skills above, here's how the AEO Engine should work as an autonomous pipeline:

```
┌─────────────────────────────────────────────────────────┐
│                   AEO ENGINE PIPELINE                    │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. FOUNDATION (runs once, refreshes on change)          │
│     product-marketing-context → brand DNA file           │
│                                                          │
│  2. OPPORTUNITY DETECTION (runs on schedule)             │
│     content-strategy + seo-audit →                       │
│       - Identify "What is X?" gaps                       │
│       - Identify "X vs Y" gaps                           │
│       - Identify "How to X" gaps                         │
│       - Identify "Best X" gaps                           │
│       - Monitor competitor content changes                │
│                                                          │
│  3. CONTENT GENERATION (triggered by opportunities)      │
│     copywriting + programmatic-seo →                     │
│       - Draft page content per template                  │
│       - Apply copy frameworks (PAS, AIDA)                │
│       - Generate comparison tables                       │
│       - Create FAQ sections                              │
│                                                          │
│  4. AEO FORMATTING (automatic post-processing)           │
│     aeo-geo-patterns →                                   │
│       - Apply Definition Blocks                          │
│       - Apply Step-by-Step Blocks                        │
│       - Apply Comparison Table Blocks                    │
│       - Inject Statistic Citations (GEO)                 │
│       - Inject Expert Quotes (GEO)                       │
│       - Add Self-Contained Answer Blocks                 │
│       - Optimize for voice search (30-word answers)      │
│                                                          │
│  5. STRUCTURED DATA (automatic)                          │
│     schema-markup →                                      │
│       - Generate JSON-LD per page type                   │
│       - FAQPage schema for all FAQ content               │
│       - Article/BlogPosting for blog content             │
│       - SoftwareApplication for product pages            │
│       - BreadcrumbList for navigation                    │
│       - Validate before publish                          │
│                                                          │
│  6. QUALITY GATE (automatic validation)                  │
│     copy-editing 7-sweep →                               │
│       - Clarity check                                    │
│       - Voice consistency check                          │
│       - "So what?" test                                  │
│       - Proof point verification                         │
│       - Specificity score                                │
│       - Uniqueness threshold                             │
│                                                          │
│  7. DISTRIBUTION (triggered by publish)                  │
│     email-sequence + social-content →                    │
│       - Repurpose to social posts                        │
│       - Add to email nurture sequences                   │
│       - Generate newsletter inclusion                    │
│                                                          │
│  8. MEASUREMENT (continuous)                             │
│     analytics-tracking + ab-test-setup →                 │
│       - Track AI citation rates                          │
│       - Monitor featured snippet capture                 │
│       - Measure AI Overview appearances                  │
│       - Feed performance data back to Step 2             │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## Tool Integrations for Autonomous Operation

The tools registry provides 29 integrations. These are the ones required for autonomous AEO/GTM operation:

### Must-Have (MCP-enabled = agent-native)

| Tool | Purpose | Integration |
|------|---------|-------------|
| GA4 | Track AEO performance metrics | MCP |
| Google Search Console | Monitor featured snippets, AI Overviews | API |
| Resend | Transactional email for sequences | MCP |
| Stripe | Revenue attribution from AEO content | MCP |
| Zapier | Orchestration between tools | MCP |

### Should-Have

| Tool | Purpose | Integration |
|------|---------|-------------|
| Semrush/Ahrefs | Keyword opportunity detection | API |
| Customer.io | Behavior-based email automation | API |
| Webflow/WordPress | Content publishing | CLI |
| PostHog | Content engagement analytics | API |

---

## Domain-Specific GEO Tactics to Embed

The AEO reference file identifies domain-specific tactics that should be auto-selected based on industry:

| Domain | Auto-Apply |
|--------|------------|
| Technology | Version numbers, official doc references, code examples |
| Health/Medical | Peer-reviewed citations, expert credentials, review dates |
| Financial | Regulatory body references, specific numbers + timeframes |
| Legal | Statute citations, jurisdiction, disclaimers |
| Business/Marketing | Case studies with results, industry research, % changes |

JarvisOS should detect the product domain from product-marketing-context and auto-select the appropriate GEO tactics.

---

## What's Missing (Gaps to Fill in JarvisOS)

The marketing skills repo doesn't cover these, which the GTM Engine would need:

1. **AI Citation Monitoring** — No skill tracks where/when AI systems cite your content (need Perplexity, ChatGPT, Gemini monitoring)
2. **Entity Graph Building** — No skill focused on building a knowledge graph entity profile (Wikipedia, Wikidata, Crunchbase presence)
3. **Brand SERP Management** — No dedicated skill for managing what appears when someone searches your brand name
4. **Content Freshness Automation** — No skill for detecting and auto-updating stale content (date references, statistics, screenshots)
5. **Multi-language AEO** — The programmatic SEO "Translations" playbook exists but isn't built out for AEO patterns
6. **Video/Audio AEO** — YouTube descriptions, podcast show notes optimized for AI citation
7. **Technical Documentation AEO** — Developer docs structured for AI code assistant citation

---

## Priority Implementation Order for JarvisOS

| Priority | Component | Estimated Complexity | Autonomous? |
|----------|-----------|---------------------|-------------|
| P0 | Product Marketing Context (foundation) | Low | Yes |
| P0 | AEO Content Patterns (formatter) | Medium | Yes |
| P0 | Schema Markup Generator | Low | Yes |
| P1 | Programmatic SEO (glossary + comparisons) | Medium | Yes |
| P1 | Competitor Alternative Pages | Medium | Yes |
| P1 | Copywriting + Copy-Editing Pipeline | Medium | Yes |
| P2 | Email Sequence Engine | Medium | Yes |
| P2 | Social Content Repurposer | Medium | Yes |
| P2 | Content Strategy Planner | High | Semi |
| P3 | Page CRO Analyzer | High | Semi |
| P3 | Launch Strategy Orchestrator | High | Semi |
| P3 | Paid Ads Campaign Designer | High | Semi |

---

## Summary

The marketing skills repo is a well-structured playbook that maps cleanly to an autonomous GTM engine. The AEO-specific patterns in `seo-audit/references/aeo-geo-patterns.md` are the single most valuable artifact — they define exactly how content should be formatted for AI citation.

**Key architectural insight**: The `product-marketing-context` skill as a shared state object is the right pattern. Every autonomous GTM task reads from one source of truth. JarvisOS should treat this as the "brand config" that all engines reference.

**Biggest autonomous wins**:
- AEO formatting pipeline (deterministic, no human needed)
- Schema markup generation (rule-based, auto-validated)
- Programmatic SEO for glossary/comparison pages (template + data = pages)
- Email sequence generation (trigger-based, copy from templates)
- Social content repurposing (input content → multi-platform output)

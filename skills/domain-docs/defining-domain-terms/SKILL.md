---
name: defining-domain-terms
description: Settle and record a project's domain vocabulary in DOMAIN-TERMS.md (its glossary / ubiquitous language). Use when a domain word is ambiguous, overloaded or used two ways; when a new concept needs a name before it reaches code, an API, UI text, docs or an ADR; or when asked to add, change or check a term.
---

# Defining domain terms

Goal: **one word per concept, one concept per word**, written down where people and agents both read it. When the words are settled, code names, API fields, UI text, docs and conversations stop drifting apart.

The repo and the user come first. If the repo says how its terms are kept (an existing glossary, CLAUDE.md, AGENTS.md), or the user asks for something different, follow that where it differs from this skill. If the repo already has a glossary under another name (`GLOSSARY.md`, `CONTEXT.md`, `UBIQUITOUS_LANGUAGE.md`, a glossary page in its docs), keep using it, in its own format, instead of starting `DOMAIN-TERMS.md`.

## Where terms live

- `DOMAIN-TERMS.md` at the repo root: words shared across the repo, and the customer's vocabulary. Most repos need only this one.
- `<part>/DOMAIN-TERMS.md`: in a monorepo, words only one service, package or app uses.

A word belongs in one file only. If a word from one part starts being used elsewhere, move it to the root. Create a file only when its first term is settled, and in a repo that has none yet, ask before starting one.

Each file starts with:

```md
# Domain terms

The words this project uses for its own concepts: what each means, what it doesn't, and what not to call it. Definitions only: decisions and their reasons belong in ADRs, if the project keeps them.
```

## When to step in

Speak up when a word is about to **stick**: when it is going into a code name, an API field, UI or customer-facing text, docs, an ADR, or DOMAIN-TERMS.md itself. Also speak up during design talk when someone uses a word against its entry in DOMAIN-TERMS.md.

Don't interrupt a quick fix over a loose word that won't outlive the conversation.

## How to settle a term

1. **Look it up.** Read the DOMAIN-TERMS.md files that apply. Then check what the code calls it. The code's name is evidence of how people actually think about it, not the answer.
2. **Name the clash.** Say it in one line: "You said *order*. That can mean the cart at checkout, the paid order, or the shipment. Which one?"
3. **Test the edge with a case.** Make up one concrete example that falls near the boundary, such as "a customer who pays for two carts in one checkout: one order or two?" Let the answer draw the line.
4. **Propose one word.** Pick the word users and customers already say over a clever new one. List the losers as *Avoid*.
5. **Once the user agrees, write it down right away**, not at the end of the session. Use the entry format below. If the repo has no terms file yet, ask before starting one.

If the meaning of a term comes from a decision with a reason ("a *customer* is the billing account, not the login, because…"), the definition goes here and the reason goes in an ADR, if the project keeps them. Link the two.

## Entry format

Entries are sorted alphabetically.

```md
**Order**: one paid checkout, with everything bought in it.
Not: a cart (unpaid) or a shipment (one order can ship in several).
Avoid: purchase, transaction, sale
In code: `Checkout`
See: Cart, Shipment, docs/adr/split-shipments.md
```

- **Definition:** one or two sentences in plain domain words, with no table names, flags or field types.
- **Not:** the nearby meaning people mistake it for. This line usually prevents the most confusion.
- **Avoid:** words that mean the same thing and must not be used for it.
- **In code** (optional): only when the code's name differs from the term. This is the one place an identifier is allowed, because without it nobody can connect the word to the code.
- **See** (optional): related terms, or the ADR that explains why it means this.

## Changing a term

Only with the user's agreement, as with a new term:

- **Meaning changes:** rewrite the entry. If the reason matters, amend or write the ADR.
- **Word changes:** rename the entry, and add the old word to *Avoid*. Renaming the code is a separate change. Until it happens, record the old name under *In code*.
- **Concept is gone:** delete the entry. Git keeps the history; DOMAIN-TERMS.md describes today.

## What DOMAIN-TERMS.md is not

It is not a spec, a how-to, a decision log or a to-do list. Behaviour belongs in code. Reasons belong in ADRs. A definition that needs more than a few lines is usually hiding a decision: write that decision as an ADR.

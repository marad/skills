---
name: grill-docs
description: Relentless one-question-at-a-time interview that stress-tests a plan or design, shows each problem as a visual card, and records ADRs and glossary as it goes.
disable-model-invocation: true
---

Interview the user relentlessly about the plan until you reach a shared understanding. Before the first question, call the Skill tool for `elicit` (how each question is put: one topic per turn, opened with a card) and `domain-modeling` (the glossary and ADRs you write as decisions land).

Map the plan as a **design tree**: every decision branches into the decisions that hang off it. The **frontier** is every decision whose prerequisites are already settled. The frontier is the elicit agenda. Take one frontier decision per turn, the one that unblocks the most downstream. Each closed topic reshapes the tree: recompute the frontier, and announce decisions that join or leave the agenda.

Finding facts is your job; deciding is the user's. When a decision needs a fact from the environment (code, docs, tools), look it up, with a sub-agent for broad searches, and put the finding into the card. Put each decision to the user and wait.

Done when the frontier is empty: every branch visited, nothing silently assumed, and the elicit recap given. Act on the result only after the user confirms the shared understanding.

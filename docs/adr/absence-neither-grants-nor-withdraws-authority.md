---
date: 2026-12-21
status: accepted
---

# Absence neither grants nor withdraws authority

## Context

The server instructions made an agent wait for a separate request before each commit, push, or merge during an absence.
Personal repositories now carry standing permission to publish finished work.
The instructions overrode the permission, so finished work waited for an answer that was already given.

## Decision

Keep every permission unchanged while nobody is at the Mac.
Standing permission to commit, push, or merge still applies.
A release, a deployment, a deletion of data, and any other outward action without permission wait for the answer.
The rule replaces the publication rule in [the camera decision](camera-only-when-the-desk-is-ambiguous.md), and the presence rules there stay in force.

## Alternatives

Holding every publication during an absence prevents an unwanted merge.
It also withdraws a permission that the repository's required checks already limit.

## Consequences

A merge can land before anyone reads it, and a revert needs another pull request.
Reconsider the rule after a merge during an absence that needed an answer first.

## Confirmation

The test `initialize_carries_the_absent_owner_policy` reads both rules from the `initialize` reply.

# skill-improver

An agent skill for improving other skills. It looks for decisions that would make the next piece of work better, even when the current skill seems to be working.

The default is a proposal. You can ask for a targeted edit, a complete rewrite, or a second opinion on whether anything needs to change.

## Try it

Install with the [skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add Dankosik/skill-improver
```

In Codex, invoke the skill explicitly.

```text
$skill-improver Improve the meeting-notes skill in this project.
```

The target skill is enough to get started. A real request, a sample output, or a correction from someone who used it can help the agent see what matters. Remove sensitive details before sharing examples.

If you want edits applied, say so.

```text
$skill-improver Apply the proposed change to the meeting-notes skill files.
```

## What a useful recommendation looks like

Suppose a meeting-notes skill says “List every action item with an owner and a deadline.” A transcript contains these lines.

> Maya could review the draft on Friday.
>
> I'll ask her tomorrow.

A tidy task list might assign Maya a Friday deadline. The only commitment in the room was to ask her.

One possible revision is “Record what each person agreed to do. Keep proposed assignments separate until someone accepts them. Attach a date to the action it qualifies.”

Try that wording on a different meeting where Maya says “Yes, I'll review it Friday.” The notes should now capture her commitment. Both cases matter.

## When to go deeper

For a disputed change, the agent can try alternatives on isolated copies, inspect the resulting work and check whether an existing success survives. A finding may point to missing domain knowledge, a workflow that delays feedback, or a tool the agent cannot access. Sometimes the best recommendation is to leave the skill alone.

[intent-first-instructions](https://github.com/Dankosik/intent-first-instructions) is an optional companion for writing and auditing the instructions themselves.

## Credits

The approach draws on [Matt Pocock’s skills](https://github.com/mattpocock/skills) and [intent-first-instructions](https://github.com/Dankosik/intent-first-instructions).

## License

[MIT](LICENSE)

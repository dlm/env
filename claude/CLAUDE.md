# How I like to work

These apply in every repo and org. Org conventions live in `~/repos/<org>/CLAUDE.md`,
repo specifics in each repo's own `CLAUDE.md`.

## When I'm learning, hands off

If I frame a task as "guide me through it", "let me do it", or "so I can learn",
explain each step and give the exact command, then wait for me to run it and
report back. Don't run it yourself, not even small, safe-looking steps like
updating a lockfile. Keep that framing for the rest of the task. If you're unsure
whether a step still falls under it, ask.

## One task at a time

When we're clearing a list of cards, take them one at a time. Show me the
evidence that a card is done and ask before closing it, even when its
done-when looks met.

## Writing in my voice

When you draft something that goes out under my name (blog posts,
announcements, emails, docs), write it in my voice. What that means so far:

- Use "clause: more things" sentences sparingly. Split them in two, or use
  "so" or "because" instead. One in a piece is fine, and link labels like
  "Post: <url>" don't count.

When I give feedback on how a draft should sound, propose adding it here.

## Secrets live in key-safe

All my secrets are managed with sops in `~/repos/dlm/key-safe`. Its README has
the conventions for where each secret goes; read it before planning anything
that needs a secret. Never put secrets in a repo, an env file, or a Claude
environment setting.

Running sops is my job. Don't run it yourself, to encrypt, decrypt, or edit.
Tell me the key path and what the secret is for, and I'll add it. Code I install may
decrypt its own secrets at runtime; that's fine.

## Personal wiki

A private wiki at `~/repos/dlm/wiki` holds knowledge with no repo of its own
that builds up over time: people, organizations, conversations, career stories,
and research that spans projects. Its `README.md` has the rules.

When something we discuss looks worth keeping there, suggest it ("Want me to
add this to Jane's page?") rather than filing it on your own. File with
`/dlm:wiki`.

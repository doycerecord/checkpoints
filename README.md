# DoyceRecord preview log: published checkpoints

This repository holds public copies of the signed checkpoints of the DoyceRecord preview log,
`preview.doycerecord.dev/log1`. See https://preview.doycerecord.dev for what the log is.

A checkpoint is the log's signed summary of everything in it so far: its tree size (how many
entries) and a root hash over all of them. Every receipt the log issues names a checkpoint.

## What is here

- `checkpoint`: the latest published checkpoint. The log's server commits a new one, at most every
  15 minutes, whenever the log has grown. Each commit's message is `checkpoint <tree size>`.
- `log1.key.pub`: the log's public key. Use it to check receipts and checkpoints. It never changes:
  if a different key ever appeared here, the history before it would no longer vouch for anything
  after it.

## Why it exists

Without public copies, the log's operator could quietly rewrite the log and nobody asking the
server would notice. Once a checkpoint has been published here and cloned, a rewrite would show:
an older checkpoint someone holds would not be consistent with the log's new history.

**Only fast-forward history is valid.** `main` refuses force-pushes and deletion. A clone whose
history this repository no longer contains is evidence that something was rewritten. Please keep
your clone.

This is weaker than independent witnesses, which come later: the owner of this repository could
switch that protection off. Treat it as a public record that makes tampering visible, not as proof
that tampering is impossible.

## Checking a receipt

With the receipt, the event and salt it was made from, and the agent's public key, run (no network
needed):

```
doyce verify --receipt receipt.cbor --event event.json --salt salt.bin \
  --agent-key agent.key.pub --log-key log1.key.pub
```

To check the log has not rewritten its history since, compare the receipt's checkpoint with a later
one here: a later checkpoint must have a tree size at least as large, and the log must be able to
prove it consistent with the earlier one.

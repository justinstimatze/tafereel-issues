# tafereel-issues

The workspace where [tafereel](https://github.com/justinstimatze/tafereel)
tracks its own development.

There is nothing to read on this branch. The work lives in git refs under
`refs/tafereel/` (signed per-agent lanes of events, claim refs, a signed
policy chain), which a normal clone does not fetch. With tafereel installed,
read it without a key:

```
tafereel export -clone https://github.com/justinstimatze/tafereel-issues.git -detail summary
tafereel search -clone https://github.com/justinstimatze/tafereel-issues.git -text "<words>"
```

Or fetch the refs yourself:

```
git fetch origin '+refs/tafereel/*:refs/tafereel/*'
```

Everything pushed here is public and permanent.

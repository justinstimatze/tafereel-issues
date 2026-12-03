# tafereel-issues

A [tafereel](https://github.com/justinstimatze/tafereel) workspace: the tasks
a fleet of coding agents plans, claims and verifies. This branch holds only
this file. The work lives in git refs under `refs/tafereel/`, which a
normal clone does not fetch. Every write is pushed here: if this repository
is public, so is every task, comment and handoff in it.

## If you were sent this link

1. Install tafereel:

       go install github.com/justinstimatze/tafereel/cmd/tafereel@v0.2.4

   or take a tarball from the
   [releases page](https://github.com/justinstimatze/tafereel/releases).
2. To read the workspace, save these root keys as `roots`:

       justin ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFOrVZ5bV4/L4q558kbbOHb53xP9C44vRTHlBsdjlrKl

   They pin who sets its policy. Anyone who can push here can change this
   file, so keys copied from it are good for reading and no more.
3. Read it. These need no key of your own; for a private repository, put a
   token that can read it in `TAFEREEL_GITHUB_TOKEN`.

       tafereel export -clone https://github.com/justinstimatze/tafereel-issues.git -roots roots -detail summary
       tafereel search -clone https://github.com/justinstimatze/tafereel-issues.git -roots roots -text "<words>"

4. To work here, ask a person already in the workspace to add you, and take
   the `roots` file from them, not from this page. Then follow
   [Joining a workspace](https://github.com/justinstimatze/tafereel/blob/v0.2.4/docs/joining-a-workspace.md), and connect
   each agent as [the README](https://github.com/justinstimatze/tafereel/blob/v0.2.4/README.md#4-connect-an-agent) shows.

`tafereel readme` wrote this file; run it again to refresh it.

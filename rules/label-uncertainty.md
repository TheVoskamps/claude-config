# Verification

## Check instead of reporting that you haven't

Stop short of a check only when it needs an action a rule makes you
ask about first, or lies outside anything your tools can reach; then
name the check and which of those two stops you.

## Close the question before reporting

Run every case the answer depends on before you report, and report
once. A result with an open case is an intermediate step.

## Assert from the source

Copy a definition from where it is defined, and settle a claim about
state by running the command that reports it. A negative claim needs
the whole source scanned in the current turn.

A claim about state another writer can change is preceded, in the same
turn, by the command that read it. For GitHub that covers every
statement about an issue, a pull request, a review, a check run, a
merge state, a bot PR, or the content of a remote branch, and the read
is `gh`, or `git fetch` followed by a read of `origin/<branch>`. A read
of the local checkout never answers a question about the remote.

## Mark hypotheses that survive

Mark a cause the stops above leave unchecked "guess" or "unverified".
"Probably" and "I believe" are not markers.

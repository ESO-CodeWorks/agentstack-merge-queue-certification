# Agentstack merge-queue certification

This public, non-production fixture exercises GitHub's real `pull_request` and
`merge_group` event paths without exposing the private Agentstack repository or
its release artifacts. The proof workflow mirrors Agentstack's fail-closed
pattern: verify the exact proposed commit, always upload structured evidence,
then enforce the recorded result as a required check.

Certification changes enter `main` only through the repository merge queue.

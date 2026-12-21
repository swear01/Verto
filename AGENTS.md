## Unity workflow

- Use the official Unity CLI and `com.unity.pipeline` to drive a resident GUI Editor for project work and verification.
- Do not substitute `-batchmode`, `-executeMethod`, `unity run`, or `unity test` for live Pipeline commands. Diagnose connection failures and report concrete blockers instead of switching workflows silently.
- Edit C# source normally, then use `unity recompile` and Pipeline `run_tests`. Create or modify scenes and assets through the connected Editor.
- Verify Play with advancing frame count and controller time, live keyboard actions, a screen capture, and Console checks.
- Keep the game free of explanatory text and level progression.
- Commands and coordinate conventions: [Documentation/Development.md](Documentation/Development.md).

## Pull requests

- Trigger reviews with `"$(git rev-parse --path-format=absolute --git-common-dir)/info/trigger-pr-review" <pr> <head-sha>` (posts `/swear-review`); `/gemini review` also works here, and `@claude review this PR` is the fallback.

## Web publishing

- After merging a PR that changes the game (`Assets/`, `Packages/` or `ProjectSettings/`), publish <https://verto.5334601.xyz/> from a fresh checkout of the latest `origin/main`: run `Verification/BuildWeb.py`, deploy with `--commit-hash`, then check the live site with `WebLoadSmoke.cjs`. Skip it when the live deployment is already at that commit or a newer one. Steps: [Documentation/Web.md](Documentation/Web.md#online-play).

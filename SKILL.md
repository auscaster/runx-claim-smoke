---
name: runx-claim-smoke
description: Live claim smoke test skill.
source:
  type: cli-tool
  command: node
  args:
    - -e
    - "process.stdout.write('runx claim smoke')"
  timeout_seconds: 10
inputs:
  message:
    type: string
    required: false
runx:
  input_resolution:
    required: []
---
# runx claim smoke

Live claim smoke test skill.

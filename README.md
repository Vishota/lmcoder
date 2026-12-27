# lmcoder

Three attempts at a local coding agent on top of LM Studio, kept side by side:

- `app/`: the first, smallest version
- `v2/`: an orchestrator that reads a task as modules from markdown and runs the generated code in Docker
- `v3/`: a loop of manifest → subtasks → tests → code

The most finished is `v3`:

```sh
cd v3              # LMSTUDIO_ENDPOINT and LLM_MODEL go into .env
npm install
npm start          # node --loader ts-node/esm src/controller.ts
```

It expects a `/workspace` directory and an LM Studio instance reachable at `LMSTUDIO_ENDPOINT`. An experiment from May 2025, kept as it was.

README written with AI assistance.

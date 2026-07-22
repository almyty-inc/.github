<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/almyty-inc/.github/main/profile/assets/almyty-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/almyty-inc/.github/main/profile/assets/almyty-logo-light.svg" alt="almyty" width="360">
  </picture>
</p>

<h3 align="center">The full-stack platform for AI agents, agnostic by design.</h3>

<p align="center">
  <a href="https://almyty.com"><img src="https://img.shields.io/badge/almyty.com-website-8b5cf6" alt="Website"></a>
  <a href="https://docs.almyty.com"><img src="https://img.shields.io/badge/docs-docs.almyty.com-22d3ee" alt="Docs"></a>
  <a href="https://www.npmjs.com/package/@almyty/cli"><img src="https://img.shields.io/npm/v/%40almyty%2Fcli?label=%40almyty%2Fcli&color=8b5cf6" alt="npm"></a>
  <img src="https://img.shields.io/badge/license-Apache--2.0-22d3ee" alt="Apache-2.0">
  <a href="https://github.com/almyty-inc/almyty"><img src="https://img.shields.io/github/stars/almyty-inc/almyty?style=flat&color=8b5cf6" alt="GitHub stars"></a>
</p>

Build, serve, and run AI agents end-to-end — and swap out any layer whenever you want:

- **Any model.** OpenAI, Anthropic, Gemini, Mistral, Ollama, and friends behind one interface. Mix vendors inside a single agent — one model drafts, another verifies.
- **Any API becomes tools.** Import an OpenAPI spec, a GraphQL schema, or point at an MCP server; every operation materializes as a tool your agents can call.
- **Any protocol out.** Every gateway you build speaks MCP, A2A, UTCP, and Agent Skills — plus an OpenAI-compatible endpoint, so almost anything can talk to it.
- **Your machines, in the loop.** A small runner daemon connects your laptop, VM, or cluster and publishes its capabilities as tools. Code and credentials stay local.
- **Yours to run.** Hosted at [app.almyty.com](https://app.almyty.com), or self-host the open-source core with no usage limits.

## Try it

```sh
npm install -g @almyty/cli
almyty login

npx @almyty/agents run research-bot        # run an agent from your terminal
npx @almyty/chat research-bot              # or talk to it

# plug a gateway straight into Claude Code — almyty itself speaks MCP
claude mcp add petstore -- npx -y @almyty/mcp-server acme/petstore
```

## Models checking models

A single-model agent will confidently ship a wrong answer. In almyty, a cross-vendor verifier panel checks every output before it leaves: here GPT-4o drafts while GPT-4o and Gemini reviewers gate the result — any failed check blocks the answer and forces a revision.

<p align="center">
  <img src="https://raw.githubusercontent.com/almyty-inc/.github/main/profile/assets/agent-detail-overview.png" alt="An almyty agent: GPT-4o primary model with a cross-vendor verifier panel (GPT-4o + Gemini) gating every output" width="800">
</p>

<p align="center">
  <a href="https://github.com/almyty-inc/almyty">Source</a> ·
  <a href="https://almyty.com/quickstart">Quickstart</a> ·
  <a href="https://almyty.com/use-cases">Use cases</a> ·
  <a href="https://docs.almyty.com">Documentation</a> ·
  <a href="https://almyty.com/pricing">Pricing</a>
</p>

<p align="center">© 2026 Almyty Inc.</p>

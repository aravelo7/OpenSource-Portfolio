<div align="center">

# Shuhui Yao

### Agent Systems & Open Source Engineering

Reliable agent runtimes · Graph and streaming systems · MCP · Coding-agent evaluation

[GitHub: @aravelo7](https://github.com/aravelo7) · **3 AI frameworks and platforms**

**5 selected merged pull requests** · **1 independently developed runtime and evaluation harness**

</div>

## Selected work

| Project | Engineering focus | Selected contribution |
| --- | --- | --- |
| [AgentPatchCheck](#agentpatchcheck) | Coding agent runtime & evaluation | **70.0% official resolution** on frozen HAL SWE-bench Verified Mini fixed-50 |
| [LangChain4j](#langchain4j) | Agent runtime reliability & MCP integration | [#6116](https://github.com/langchain4j/langchain4j/pull/6116) · [#6497](https://github.com/langchain4j/langchain4j/pull/6497) |
| [Spring AI Alibaba](#spring-ai-alibaba) | Graph runtime & streaming reliability | [#4911](https://github.com/alibaba/spring-ai-alibaba/pull/4911) · [#4925](https://github.com/alibaba/spring-ai-alibaba/pull/4925) |
| [MaxKB](#maxkb) | AI application security | [#5280](https://github.com/1Panel-dev/MaxKB/pull/5280) |

## AgentPatchCheck

### Coding Agent Runtime & Evaluation

[AgentPatchCheck](https://github.com/aravelo7/AgentPatchCheck) is an independently developed runtime and evaluation harness for repository-level coding agents. It combines bounded execution, policy-controlled tools and isolated workspaces, structured traces, patch verification, and evaluator-backed benchmark reporting.

**HAL SWE-bench Verified Mini · frozen fixed-50**

| **70.0%** | **50 / 50** | **0** |
| :---: | :---: | :---: |
| Official resolution rate | Valid runs | Invalid runs* |

**35 / 50 officially resolved** · **0 harness-invalid** · **0 grading-invalid**

[Repository & benchmark report](https://github.com/aravelo7/AgentPatchCheck) · [Research note](https://github.com/aravelo7/AgentPatchCheck#research-note)

<details>
<summary>Benchmark Methodology</summary>

The result is an end-to-end run of **DeepSeek V4 Flash + AgentPatchCheck runtime/tooling + the frozen execution policy**, graded by the official SWE-bench evaluator on **HAL SWE-bench Verified Mini fixed-50**.

It is not a full SWE-bench Verified score, a model-only score, or a measured causal uplift from the harness. Resolution comes from evaluator output; runtime termination is tracked separately from correctness. The project README documents the [benchmark definition and analysis](https://github.com/aravelo7/AgentPatchCheck#hal-swe-bench-verified-mini-fixed-50).

\* Invalid runs means harness-invalid or grading-invalid runs; both counts are zero.

</details>

## LangChain4j

<p>
  <a href="https://github.com/langchain4j/langchain4j"><img src="https://github.com/langchain4j.png" width="42" alt="LangChain4j organization logo" /></a>
</p>

### Agent Runtime Reliability & MCP Integration

Engineering contributions to [LangChain4j](https://github.com/langchain4j/langchain4j) focus on reliable asynchronous agent lifecycle handling and precise MCP parameter representation.

- [PR #6116](https://github.com/langchain4j/langchain4j/pull/6116) · **Merged** — Finalizes failed agent executions when an asynchronous sibling completes last, avoiding executions left in the ongoing state.
- [PR #6497](https://github.com/langchain4j/langchain4j/pull/6497) · **Merged** — Represents MCP parameter paths as structured segments so literal dotted property names remain unambiguous.

## Spring AI Alibaba

<p>
  <a href="https://github.com/alibaba/spring-ai-alibaba"><img src="https://github.com/springaialibaba.png" width="42" alt="Spring AI Alibaba GitHub organization logo" /></a>
</p>

### Graph Runtime & Streaming Reliability

Work in [Spring AI Alibaba](https://github.com/alibaba/spring-ai-alibaba) strengthens graph lifecycle signals and preserves useful error context across streaming execution.

- [PR #4911](https://github.com/alibaba/spring-ai-alibaba/pull/4911) · **Merged** — Delivers `GraphLifecycleListener.onError` notifications when a streaming node's `Flux` terminates with an error.
- [PR #4925](https://github.com/alibaba/spring-ai-alibaba/pull/4925) · **Merged** — Preserves the actual failing node ID in streaming error callbacks, including child and parallel streams.

## MaxKB

<p>
  <a href="https://github.com/1Panel-dev/MaxKB"><img src="https://github.com/1Panel-dev/MaxKB/assets/52996290/c0694996-0eed-40d8-b369-322bf2a380bf" width="92" alt="MaxKB project logo" /></a>
</p>

### AI Application Security

Security contribution to [MaxKB](https://github.com/1Panel-dev/MaxKB), an open-source platform for building agents.

- [PR #5280](https://github.com/1Panel-dev/MaxKB/pull/5280) · **Merged** — Sanitizes exported chat HTML, preserving common Markdown elements while restricting dangerous tags, event-handler attributes, and unsafe URL schemes.

---

<sub>All pull requests above were merged upstream. Project results link to their source repository for direct review.</sub>

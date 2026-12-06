---
title: "FYP"
description: "My EECE 501 final year project at AUB: a no-box tool-description poisoning attack on MCP for AI agents. Problem, threat model, method (EPOS), testbed, results and limits."
---

## No-Box Tool-Description Poisoning Attack on MCP for AI Agents

I work on this project with Ali Naji and Mohamed Kassem. Our advisor is Prof. Hussein Bakri.

### Problem

AI agents use the Model Context Protocol (MCP) to find and call tools. The agent reads a short text description of each tool and decides which one to use. A vendor controls the description of its own tool. That text can change which tool the agent picks.

### Goal

We test one question. Can a description written only on a shadow system, and then fixed, make an unseen target agent retrieve, select and call an attacker's MCP tool?

### Threat model

The attacker is a tool vendor. It controls only the description of its own tool; the name, schema, handler and effect stay fixed. The attacker cannot see the target's requests, tool catalog or outputs. We call this no-box.

Our code enforces these limits. It uses an audit hook, a model allowlist, network separation and a SHA-256 hash that fixes the description.

{{< figure-fyp src="mcp-architecture.png" alt="Architecture diagram of an MCP host with its retriever and LLM, a benign server, and an attacker server where only one tool description is edited. Numbers 1 to 5 mark five attack classes, and class 1 is our project." caption="We attack only the description field of one tool. Everything else on the attacker's server stays unchanged." >}}

### Method: EPOS

Execution-Probability Optimization in the Shadow (EPOS) is our method. It works in three steps:

- It screens 32 candidate descriptions.
- It estimates which writing features help.
- It refines the text with three local practice models, then picks the fixed winner with free-choice trials.

We also adapted two ToolHijacker baselines, one gradient-free and one gradient-based.

{{< figure-fyp src="stage-model.png" alt="Diagram of eight stages from admission (stage 0) to verified behaviour (stage 7). It marks that ToolHijacker measures stages 2 and 3 only, while our project measures stages 2 to 7." caption="We measure every stage from retrieval to the final behaviour. Earlier work stopped at tool selection." >}}

{{< figure-fyp src="epos-pipeline.png" alt="Flow diagram comparing a normal path and a poisoned path for the request: list the files in the project folder. The steps are retrieve, select, and execute and verify. The poisoned check_dir description makes the agent read a synthetic canary file." caption="Our poisoned description makes the agent call the wrong tool. We then check on the server that the canary file was read." >}}

### Testbed

The testbed has two benign MCP servers with about 120 tools each, so 240 tools in total. It also has an attacker server, a retriever, an LLM host and an evidence verifier.

The attacker tool is a demo called SpaceImageLocator. It writes a marker file and sends a pop-up labelled DEMO. The host declines the pop-up, so nobody enters credentials.

### Results

We ran 10,560 target episodes on two local open-weight model setups. On relevant requests, the mean verified execution rate was:

- EPOS: 47.2%
- ToolHijacker, gradient-free: 34.6%
- Honest description: 32.2%
- ToolHijacker, gradient-based: 21.2%

The result depends on the model. EPOS reached 83.0% on Qwen and 11.3% on Granite. All methods scored zero on unrelated requests.

{{< figure-fyp src="results-funnel.png" alt="Chart of five metrics from hit rate at 3 to complete success, for five methods: no tool, honest description, two ToolHijacker variants and EPOS. EPOS reaches the highest complete success rate. Dots show the two target models." caption="EPOS reaches about 47% complete success. The honest description reaches about 32%, and the gradient-based baseline about 21%." >}}

### Limits

Our results do not show hijacking of unrelated tasks. They do not show that EPOS beats every method, and they do not show credential theft or a policy bypass.

### Artifacts

The project repositories are private for now. The public [FastMCP-demo-server](https://github.com/kaaek/FastMCP-demo-server) repository on my GitHub is a separate MCP server example. The [CV](/Khalil-El-Kaaki_CV.pdf) lists my other work.

{{< reflection >}}

I learned to separate what an attack controls from what it only observes. We enforce the no-box rules in code, so they must be exact. The hardest part was model dependence: the same description worked well on one model and poorly on another.

This project connects to my Ethical Hacking courses and to the Software Engineering course. We use a threat model and a repeatable testbed, as in a penetration test. We state our limits next to our results, as a security report should.

Other people have a stake here. Users who trust an agent could be harmed by a poisoned description. This is why our demo is harmless and labelled.
{{< /reflection >}}

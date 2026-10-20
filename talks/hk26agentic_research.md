# Talk: AgentScope and InfinityScope

## Title

**From Agent Harness to Agentic Discovery: Building LLM Agents with AgentScope and Scaling Scientific Reasoning with InfinityScope**

Alternative titles:

- AgentScope and InfinityScope: From Building Reliable Agents to Agent-Driven Scientific Research
- Agents That Reason at Scale: From the AgentScope Harness to InfinityScope for Science
- Building a Scientific Research Agent with AgentScope: The Story of InfinityScope

## Abstract

Large language models have evolved from generating text to using tools, executing code, and carrying out long-horizon tasks as agents. Turning a model into a reliable agent, however, takes more than a loop of reasoning and acting: it requires a harness that manages tools, context, memory, and execution, and a way to check results that cannot be verified simply by running tests. In this talk, I will present our work on building such agents and applying them to open-ended problems.

I will begin with an overview of our research on agents, from LLM-powered data operations (Data-Juicer, BridgeScope) to data agents that ground, plan, execute, and verify analyses, and to our view that verified discovery trajectories can become experience for lifting the capability ceiling of LLMs.

I will then introduce AgentScope, our open-source framework for building, deploying, and tuning LLM agents. AgentScope pairs an extensible agent loop with a harness: mediated access to tools, MCP servers, and skills with progressive exposure; context compression and offloading; persistent, pluggable memory; and sandboxed workspaces with permissions and multi-tenancy for production deployment.

I will also present InfinityScope, an agentic workspace for scientific research built with the Go version of AgentScope. A scientist works with a main agent to pin down a research question, then grows a reasoning graph of precisely stated claims. Each claim is attacked by a node agent that dispatches subagents and checks every result with an independent verifier; child claims are linked to their parent by explicit logical relations (OR, AND, special case, refutation), so verdicts propagate up the graph, and a revised conclusion triggers re-checks of everything that rests on it. Agents share lemmas and dead ends through a consensus pool while their contexts stay isolated, and all state is stored append-only in a database, so runs of thousands of concurrent agents survive restarts and remain fully traceable. I will conclude with lessons learned and open challenges in making agentic discovery reliable and learnable.

## Short abstract

LLM agents are moving from short tool-using tasks to long-horizon, open-ended work such as scientific research. This talk presents three parts of our work along this path. First, I will give an overview of our research on agents, from LLM-powered data operations to data agents and learning from verified discovery. Second, I will introduce AgentScope, our open-source framework for building, deploying, and tuning agents, built around an agent loop and a harness for tools, context, memory, and sandboxed execution. Third, I will present InfinityScope, an agentic workspace for scientists built with AgentScope. In InfinityScope, a scientist works with a team of agents to grow a reasoning graph of claims via reasoning (with LLMs) and experiments (with tools), each attempted by agents and checked by verifier agents, so the scientist can explore many lines of attack in parallel, steer the agents through conversation, and receive a verified report of what has been established and what remains open.

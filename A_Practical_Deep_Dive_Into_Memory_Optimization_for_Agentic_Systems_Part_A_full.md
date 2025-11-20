# A Practical Deep Dive Into Memory Optimization for Agentic Systems (Part A) {#a-practical-deep-dive-into-memory-optimization-for-agentic-systems-part-a .post-hero__title}

AI Agents Crash Course---Part 15 (with implementation).

::: post-authors
-   ![Avi
    Chawla](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/avi-google.jpg){.lazyautosizes
    .lazyloaded sizes="61px" data-sizes="auto"
    data-srcset="/content/images/size/w30/2024/12/avi-google.jpg 30w, /content/images/size/w100/2024/12/avi-google.jpg 100w"
    srcset="/content/images/size/w30/2024/12/avi-google.jpg 30w, /content/images/size/w100/2024/12/avi-google.jpg 100w"
    data-src="/content/images/size/w100/2024/12/avi-google.jpg"}
-   ![Akshay
    Pachaar](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/38653995.png){.lazyautosizes
    .lazyloaded sizes="61px" data-sizes="auto"
    data-srcset="/content/images/size/w30/2024/11/38653995.png 30w, /content/images/size/w100/2024/11/38653995.png 100w"
    srcset="/content/images/size/w30/2024/11/38653995.png 30w, /content/images/size/w100/2024/11/38653995.png 100w"
    data-src="/content/images/size/w100/2024/11/38653995.png"}

[[Avi Chawla](https://www.dailydoseofds.com/author/avi/), [Akshay
Pachaar](https://www.dailydoseofds.com/author/akshay/)]{.post-authors-names}
:::
:::
:::

::: {.post-toc .js-post-toc .is-visible .is-rendered}
Table of Contents
*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWNoZXZyb24tZG93biIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiB2aWV3Ym94PSIwIDAgMjQgMjQiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+CiAgIDxwYXRoIHN0cm9rZT0ibm9uZSIgZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSI+PC9wYXRoPgogICA8cG9seWxpbmUgcG9pbnRzPSI2IDkgMTIgMTUgMTggOSI+PC9wb2x5bGluZT4KPC9zdmc+){.icon
.icon-tabler .icon-tabler-chevron-down}*

::: {.post-toc__content .js-toc}
1.  [Introduction](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#introduction){.toc-link
    .node-name--H2 .is-active-link}
2.  [Need for memory
    optimization](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#need-for-memory-optimization){.toc-link
    .node-name--H2}
    1.  [The context problem in
        production](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#the-context-problem-in-production){.toc-link
        .node-name--H3}
3.  [LangGraph
    ecosystem](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#langgraph-ecosystem){.toc-link
    .node-name--H2}
    1.  [Setup](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#setup){.toc-link
        .node-name--H3}
    2.  [State](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#state){.toc-link
        .node-name--H3}
    3.  [Nodes](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#nodes){.toc-link
        .node-name--H3}
    4.  [Edges](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#edges){.toc-link
        .node-name--H3}
    5.  [Running the
        graph](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#running-the-graph){.toc-link
        .node-name--H3}
    6.  [Conditional
        edges](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#conditional-edges){.toc-link
        .node-name--H3}
    7.  [Baseline Agent (No
        memory)](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#baseline-agent-no-memory){.toc-link
        .node-name--H3}
        1.  [Step 1: Define the
            State](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#step-1-define-the-state){.toc-link
            .node-name--H4}
        2.  [Step 2: Define the LLM
            node](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#step-2-define-the-llm-node){.toc-link
            .node-name--H4}
        3.  [Step 3: Create the
            graph](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#step-3-create-the-graph){.toc-link
            .node-name--H4}
        4.  [Step 4: Invoke the
            graph](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#step-4-invoke-the-graph){.toc-link
            .node-name--H4}
4.  [Agent with
    memory](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#agent-with-memory){.toc-link
    .node-name--H2}
    1.  [Thread-level memory
        (short-term)](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#thread-level-memory-short-term){.toc-link
        .node-name--H3}
    2.  [Cross-thread memory
        (long-term)](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#cross-thread-memory-long-term){.toc-link
        .node-name--H3}
        1.  [Threads](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#threads){.toc-link
            .node-name--H4}
        2.  [Checkpoints](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#checkpoints){.toc-link
            .node-name--H4}
    3.  [Short-term memory
        layer](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#short-term-memory-layer){.toc-link
        .node-name--H3}
    4.  [Inspecting
        memory](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#inspecting-memory){.toc-link
        .node-name--H3}
    5.  [Long-term
        memory](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#long-term-memory){.toc-link
        .node-name--H3}
    6.  [Bringing it all
        together](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#bringing-it-all-together){.toc-link
        .node-name--H3}
5.  [Conclusion](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#conclusion){.toc-link
    .node-name--H2}
:::
:::

## Introduction

When you speak with AI assistants such as ChatGPT or Claude, it often
appears that they remember what you said before.

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-84.png){.kg-image
loading="lazy" width="1267" height="783"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-84.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-84.png 1000w, https://www.dailydoseofds.com/content/images/2025/11/image-84.png 1267w"
sizes="(min-width: 720px) 720px"}

In reality, they do not.

Every request to a large language model is stateless, meaning the model
only knows what is contained in the prompt you send at that moment.

To simulate memory, the system has to manage context explicitly:
choosing what to keep, what to discard, and what to retrieve before each
new model call.

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-85.png){.kg-image
loading="lazy" width="2000" height="778"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-85.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-85.png 1000w, https://www.dailydoseofds.com/content/images/size/w1600/2025/11/image-85.png 1600w, https://www.dailydoseofds.com/content/images/size/w2400/2025/11/image-85.png 2400w"
sizes="(min-width: 720px) 720px"}

This is why memory is not a property of the model itself. It is a system
design problem.

Before we go deeper, it helps to separate memory from two closely
related concepts: knowledge and tools, which we have already discussed
in previous parts:

-   Knowledge refers to information that is static or global. This can
    be a knowledge base, documentation, or facts that the model learned
    during training. None of this changes based on user interactions. It
    is background information that the agent can access at any time.
-   Tools fill yet another role. They let an agent fetch, calculate, or
    derive information on demand. A web browser, a database query, or a
    calculator is a tool. Tools can help the agent access information,
    but they do not remember anything by default. Memory fills that gap
    by retaining relevant details for future use.

Memory is different from both.

It is dynamic and contextual. It consists of data that an agent stores
during its operations, such as conversation history, user preferences,
previous outputs, or the state of an ongoing task.

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-87.png){.kg-image
loading="lazy" width="2000" height="726"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-87.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-87.png 1000w, https://www.dailydoseofds.com/content/images/size/w1600/2025/11/image-87.png 1600w, https://www.dailydoseofds.com/content/images/2025/11/image-87.png 2327w"
sizes="(min-width: 720px) 720px"}

Memory tells the agent what has been happening over time, not just what
is true about the world.

This distinction becomes clear when you consider a real production agent
system.

If a system is running without memory, every interaction is a blank
slate. It doesn't matter if the user told the agent their name five
seconds ago because it's already forgotten.

If the agent helped troubleshoot an issue in the last session, it won't
remember any of it now.

This leads to several problems:

-   Users have to repeat themselves constantly.
-   Agents lose context between steps of a multi-turn task.
-   Personalization becomes impossible.
-   Agents can\'t \"learn\" from their past experiences, even within the
    same session.

With memory, however, your agent becomes context-aware.

It can remember facts like:

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-84.png){.kg-image
loading="lazy" width="1267" height="783"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-84.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-84.png 1000w, https://www.dailydoseofds.com/content/images/2025/11/image-84.png 1267w"
sizes="(min-width: 720px) 720px"}

-   "You like to eat Pizza without capsicum."
-   "This ticket is about login errors in the mobile app."
-   "We've already generated a draft for this topic."
-   "The user rejected the last suggestion. Don't propose it again."

In other words, an agent with memory can recall what you asked or told
it earlier, or remember your name and preferences in a subsequent
session.

These are several key benefits of integrating a robust memory system
into Agents:

-   Context retention: The agent can carry on a coherent dialogue or
    workflow, referring back to earlier parts of the conversation
    without providing all details again and again. This makes multi-turn
    interactions more natural and consistent.
-   Personalization: The agent can store user-specific information (like
    a user's name, past queries, or preferences) and use it to tailor
    future responses for that particular user.
-   Continuous learning: By remembering outcomes and facts from previous
    runs, the agent accumulates experience. Over time, it can improve
    decision-making or avoid repeating mistakes by referencing what it
    learned earlier.

## Need for memory optimization

While the above discussion highlights the importance of memory, let\'s
understand it more from a context perspective.

Memory management is a crucial aspect when working with AI agents. An AI
agent\'s ability to retain and utilize information from previous
interactions is essential for generating coherent and contextually
appropriate responses.

### The context problem in production

Many developers assume that the ever-increasing context windows (e.g.,
models supporting 100K, 200K, or even 1 million tokens) will eliminate
the need for memory management.

They think that with a large enough window, you can simply
throw everything into a prompt you might need, be it tools, documents,
instructions, and let the model take care of the rest.

Unfortunately, this assumption breaks down the moment you move from a
playground script to a production-grade system.

1.  Every token you send to the LLM costs money. Sending a massive,
    unmanaged 200,000-token conversation history on every single turn is
    financially unsustainable. Cutting down these unnecessary token
    costs is how you move towards effective memory management.
2.  Injecting enormous contexts into every prompt leads to high
    inference latency. If your user is waiting 10 or 15 seconds for a
    response, your system is failing in production. Agents must be fast.
3.  Simply including everything in the prompt doesn\'t mean the agent
    will use it. This is the most subtle, and arguably most important,
    failure mode.
    1.  Pioneering research, famously known as the \"Needle in a
        Haystack\" findings, proved that information buried deep in a
        massive context is often ignored or retrieved unreliably. The
        context window is wide, but the focus is narrow.
    2.  Further research in Context Engineering shows that LLMs often
        suffer from recency decay. If a crucial, recently added
        instruction is surrounded by long-standing (but less important)
        system instructions or verbose chat history, the model might
        just forget the new rule.

This was discovered by the Google DeepMind team in the Gemini 2.5
technical report. Here is the snippet from the paper.

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-54.png){.kg-image
loading="lazy" width="1011" height="181"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-54.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-54.png 1000w, https://www.dailydoseofds.com/content/images/2025/11/image-54.png 1011w"
sizes="(min-width: 720px) 720px"}

Instead of using its training to develop new strategies, the agent
became fixated on repeating past actions from its extensive context
history.

This teaches us that memory is not a passive storage mechanism rather
it\'s an active process of strategic placement. We have to carefully
engineer the context to ensure the agent uses the right information at
the right time.

These points clearly show that it's not just about what the LLM
remembers, but how you present it to the LLM is also a crucial aspect of
building effective agents for production.

An agent must actively manage its memory to ensure the most relevant
facts are prioritized, which necessitates a system more nuanced than a
simple history dump.

However, developers may encounter challenges maintaining consistent
memory over prolonged interactions or tasks.

Just as humans selectively remember important details and let trivial
ones fade, AI agents need clever strategies to remember what matters and
forget what doesn't.

We hope this clarifies the importance of memory in Agents.

Next, let\'s move to practical implementations.

## LangGraph ecosystem

In earlier parts of the Agents\' crash course, we primarily used CrewAI.
But in this one, we are going to utilize LangGraph.

LangGraph is designed to help developers create stateful, multi-actor
applications that leverage the capabilities of LLMs. Unlike traditional
linear workflows, LangGraph introduces a graph-based execution model
where an AI-driven workflow is represented as a graph of nodes and edges
with the additional persistent state management and multi-agent
coordination, making it better suited for advanced applications.

This structure allows for more dynamic and flexible interactions,
enabling the development of sophisticated multi-agent setups.

Before building your own agentic applications, it's crucial to grasp the
foundational building blocks of LangGraph. These components,
State, Nodes, and Edges, each play unique roles, enabling you to
orchestrate complex AI workflows seamlessly.

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-55.png){.kg-image
loading="lazy" width="856" height="386"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-55.png 600w, https://www.dailydoseofds.com/content/images/2025/11/image-55.png 856w"
sizes="(min-width: 720px) 720px"}

Before we start layering memory systems, we need to understand the basic
building blocks that LangGraph provides. These concepts are small and
simple on their own, but together they form the execution model that
every agent runs on.

The goal here is not to teach you every LangGraph feature. It's to give
you just enough of the mental model so that when we begin adding memory,
you know exactly where it fits and why certain patterns work the way
they do.

Firstly, LangGraph is built around a few core ideas:

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-55.png){.kg-image
loading="lazy" width="856" height="386"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-55.png 600w, https://www.dailydoseofds.com/content/images/2025/11/image-55.png 856w"
sizes="(min-width: 720px) 720px"}

-   state - the data that flows through your graph.
-   nodes - small functions that read and update the state.
-   edges - how control moves from one node to another.

In this section, we will use a simple example to demonstrate how
LangGraph updates a number in the state. After understanding this, it
will be much easier to reason about how it updates messages, summaries,
and long-term memory later.

### Setup

Before moving on to the code, let\'s first complete our setup and
install the required dependencies.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:578px;position:relative"}
::: {style="width:100%;padding-bottom:29.238754325259514%"}
:::
:::

We will use OpenRouter as our main LLM provider for this tutorial. It
provides a single API to connect to all the LLM providers out there.

Go to OpenRouter, create an account and get your API key, and store it
in a `.env` file:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:338px;position:relative"}
::: {style="width:100%;padding-bottom:50%"}
:::
:::

Next, we load this key into our environment as follows:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:382px;position:relative"}
::: {style="width:100%;padding-bottom:57.59162303664922%"}
:::
:::

OpenRouter is compatible with the OpenAI chat completions API, so we can
use `ChatOpenAI` with a custom `base_url` to define our LLM.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:534px;position:relative"}
::: {style="width:100%;padding-bottom:51.68539325842697%"}
:::
:::

`model` is the model identifier from OpenRouter. You can swap this out
for Claude, Gemini, or any other open source model if you like.

Now we are all set to get on with understanding the LangGraph concepts.

### State

Every LangGraph workflow revolves around a single shared state object,
which is like an Agent\'s workspace that it keeps adding to, reading
from, and modifying as it thinks, invokes tools, and responds to the
user.

It holds everything the Agent knows at any point in time.

For instance, below, we define a state that only tracks a single integer
called `count`:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:452px;position:relative"}
::: {style="width:100%;padding-bottom:47.34513274336283%"}
:::
:::

In the code above:

-   `CounterState` defines the structure of the state.
-   This state has a field called `count` that can be read/updated.
-   And every node in our graph will receive this `CounterState` object,
    and it can return any updates to it as needed.

As we progress through the article, we will gradually add more fields to
our state: summaries, retrieved memory, metadata, and long-term memory
pointers. But for now, this minimal structure is all we need to explain
the LangGraph ecosystem.

### Nodes

A node in LangGraph is a Python function that implements any executable
logic for our Agent.

For instance:

-   It can receive the current state
-   Perform some computation (invoke the LLM, invoke a tool, evaluate
    some deterministic logic, etc.)
-   Return an updated state

For instance, here\'s a node that increments the `count` variable in the
`CounterState` we defined above by 1:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:462px;position:relative"}
::: {style="width:100%;padding-bottom:41.55844155844156%"}
:::
:::

-   The function accepts the current `state`.
-   It increments the `state["count"]` value by 1
-   It returns the state.

### Edges

Edges control the execution flow and define how different nodes
communicate with each other.

With edges, you can express:

-   start → do one thing → end
-   start → node A → node B → end
-   loops (keep calling a node until a condition is met)
-   branches (choose which node is next)

Let's build a simple graph below, which starts, invokes the increment
function defined above, and then ends.

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-93.png){.kg-image
loading="lazy" width="2000" height="390"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-93.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-93.png 1000w, https://www.dailydoseofds.com/content/images/size/w1600/2025/11/image-93.png 1600w, https://www.dailydoseofds.com/content/images/2025/11/image-93.png 2172w"
sizes="(min-width: 720px) 720px"}

This is implemented below:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:590px;position:relative"}
::: {style="width:100%;padding-bottom:61.35593220338983%"}
:::
:::

In the above code:

-   `StateGraph(CounterState)` creates a new graph whose state conforms
    to `CounterState` we defined earlier. This tells LangGraph what the
    state looks like.
-   `add_node("increment", increment)` registers the `increment`
    function as a node in our workflow.
-   `add_edge(START, "increment")` tells LangGraph that when the graph
    starts, the first node to run is the `"increment"` node.
-   `add_edge("increment", END)` says that after the `"increment"`
    finishes, the graph execution should stop.
-   Finally, the `compile()` call turns this into a runnable `graph`
    that we can invoke.

### Running the graph

Now, let's invoke the above graph while setting some initial value for
the state:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:454px;position:relative"}
::: {style="width:100%;padding-bottom:64.75770925110133%"}
:::
:::

Let\'s break down the execution flow step by step:

1.  LangGraph defines the initial state: `{"count": 0}`.
2.  It starts at `START`, follows the edge to `"increment"`.
3.  It invokes the `increment` node with the current state.
4.  The node returns the updated state
5.  LangGraph applies that update to the state.
6.  It follows the edge from `"increment"` to `END`.
7.  Execution stops and the final state is returned: `{"count": 1}`.

So after a single run, the counter is now 1.

This simple example shows how:

-   state flows through the graph
-   each node returns updates
-   edges decide what runs next

This was a simple linear workflow that always goes from the start node
to the increment step and then to the end node.

But agentic workflows can be quite complex, where the agent would need
to decide which node to go to based on the state.

That\'s where conditional edges come in, and let\'s discuss it next:

### Conditional edges

Conditional edges can be used to route to one or more nodes based on a
condition. Let\'s understand below with code.

We will use the earlier example, but instead of incrementing once and
stopping, we want to:

-   start at `count = 0`
-   keep incrementing
-   stop when `count` reaches 3

For this, we need a routing function that will decide the next node
based on the vale of `count` in the `state` object.

The function is implemented below:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:704px;position:relative"}
::: {style="width:100%;padding-bottom:41.76136363636363%"}
:::
:::

In the above code:

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-94.png){.kg-image
loading="lazy" width="2000" height="444"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-94.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-94.png 1000w, https://www.dailydoseofds.com/content/images/size/w1600/2025/11/image-94.png 1600w, https://www.dailydoseofds.com/content/images/size/w2400/2025/11/image-94.png 2400w"
sizes="(min-width: 720px) 720px"}

-   If the value of the count variable in the state is less than three,
    the workflow moves to `increment` function.
-   Else, the workflow ends.

Next, just like earlier, we wire this into the graph:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:702px;position:relative"}
::: {style="width:100%;padding-bottom:76.63817663817663%"}
:::
:::

In the above code:

-   `StateGraph(CounterState)` creates a new graph whose state conforms
    to `CounterState` we defined earlier. This tells LangGraph what the
    state looks like.
-   `add_node("increment", increment)` registers
    the `increment` function as a node in our workflow.
-   `add_edge(START, "increment")` tells LangGraph that when the graph
    starts, the first node to run is the `"increment"` node.
-   Next, we have the `add_conditional_edges` method.
    -   Syntactically, `add_conditional_edges` method accepts the name
        of a node and a "routing function" to invoke after that node is
        executed.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:724px;position:relative"}
::: {style="width:100%;padding-bottom:36.187845303867405%"}
:::
:::

-   In our case, after `"increment"` finishes, we invoke the
    `should_continue(state)` method.
-   It uses the return value to pick the next step: either go back to
    `"increment"` (loop) or go to `END` (stop).

Finally, the `compile()` method call turns this into a
runnable `graph` that we can invoke.

The workflow will be executed as follows:

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-94.png){.kg-image
loading="lazy" width="2000" height="444"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-94.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-94.png 1000w, https://www.dailydoseofds.com/content/images/size/w1600/2025/11/image-94.png 1600w, https://www.dailydoseofds.com/content/images/size/w2400/2025/11/image-94.png 2400w"
sizes="(min-width: 720px) 720px"}

-   Step 1: count = 0 → increment → count = 1 → route → back to
    increment
-   Step 2: count = 1 → increment → count = 2 → route → back to
    increment
-   Step 3: count = 2 → increment → count = 3 → route → go to END

So the graph stops with `count = 3`.

At this point, you have already seen:

-   a state definition
-   a node that updates state
-   simple edges
-   conditional edges and loops

This is enough to understand most of how LangGraph functions.

That was a quick introduction to the fundamental building blocks of
LangGraph, and now that we are familiar with these concepts, it would be
easy to make sense of the more sophisticated setup we would build later
on.

### Baseline Agent (No memory)

Now that we understand the basic building blocks of LangGraph, we can
assemble our first working agent.

This agent won't have any memory optimizations. It won't summarize,
retrieve, compress, or manage context. It simply takes the user's
message, passes it to the LLM, and returns the output.

This "no-memory" baseline is important for two reasons:

1.  It gives us a reference implementation that we will improve step by
    step.
2.  It makes the impact of each memory technique obvious as we add them
    later.

Let's build it.

#### Step 1: Define the State

For this baseline, our state will just contain the current user input
and the model's response.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:420px;position:relative"}
::: {style="width:100%;padding-bottom:55.714285714285715%"}
:::
:::

-   `AgentState` describes the shape of the state object that flows
    through the graph.
-   `user_input` holds the user query or instruction.
-   `response` will be the response generated from our LLM node.

#### Step 2: Define the LLM node

Next, we use OpenRouter, which is compatible with the OpenAI chat
completions API, to define an LLM object using `ChatOpenAI` class:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:534px;position:relative"}
::: {style="width:100%;padding-bottom:51.68539325842697%"}
:::
:::

Moving on, we define a node that:

-   accepts the `AgentState` defined above.
-   forms a list of messages with a system prompt, and the `user_input`
    from the state
-   invokes the LLM with the list of messages.
-   writes the raw text of the answer into the `response` field of the
    state.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:664px;position:relative"}
::: {style="width:100%;padding-bottom:54.21686746987952%"}
:::
:::

Here:

-   Our prompt consists of one system message to define the agent\'s
    behaviour and one user message from the state.
-   We call `llm.invoke(messages)`, which returns an `AIMessage`
    response corresponding to the LLM response.
-   We return the reply as the `response` key, which is stored in the
    state of the Agent we defined earlier.

#### Step 3: Create the graph

Now we create a straightforward graph like we did earlier:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:534px;position:relative"}
::: {style="width:100%;padding-bottom:67.79026217228466%"}
:::
:::

-   START → `llm_node` → END
-   Here we start building our graph with the `AgentState` schema.
-   Next, we add an LLM node to it.
-   Next, we build the edges of our graph by defining a straight-line
    flow.
-   Finally, we have our graph object, which we can now invoke.

#### Step 4: Invoke the graph

Now, let\'s fire up a query to our agent and see how it responds.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:504px;position:relative"}
::: {style="width:100%;padding-bottom:64.68253968253968%"}
:::
:::

This produces the following output:

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/Screenshot-2025-11-15-001816.png){.kg-image
loading="lazy" width="1006" height="331"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/Screenshot-2025-11-15-001816.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/Screenshot-2025-11-15-001816.png 1000w, https://www.dailydoseofds.com/content/images/2025/11/Screenshot-2025-11-15-001816.png 1006w"
sizes="(min-width: 720px) 720px"}

Here\'s what happened in this workflow:

-   We created an initial state with a `user_input` string and an empty
    `response`.
-   `graph.invoke(initial_state)` started at `START`, then went to the
    LLM node.
-   The `llm_node` built a fresh prompt from `user_input`, invoked the
    LLM, and returned the response.
-   LangGraph merged this into the state, so `response` now it had the
    answer.
-   Execution moved to `END` and stopped.

We now have a functional agent with us that can take in a user query and
return a response.

Let\'s now ask a follow-up question and see if it can actually recall
our current interaction.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:622px;position:relative"}
::: {style="width:100%;padding-bottom:48.55305466237942%"}
:::
:::

This is the output we receive this time:

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-56.png){.kg-image
loading="lazy" width="847" height="112"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-56.png 600w, https://www.dailydoseofds.com/content/images/2025/11/image-56.png 847w"
sizes="(min-width: 720px) 720px"}

As expected, the Agent doesn\'t have any idea about our previous
conversation.

This mimics the behaviour of a stateless agent, which can not hold long
conversations or handle even a single follow-up question.

In this setup:

-   Every request is independent.
-   There is no conversation history.
-   There is no concept of memory.

The moment you want the agent to handle follow-up questions reliably,
you need some notion of stateful context across turns.

We actually want:

-   An agent that can remember things across turns
-   An agent that can remember things across sessions
-   an agent that can act, reflect, and observe across conversations

Since we have already looked at the fundamental building blocks of
LangGraph, we will now shift our focus to the LangGraph memory
ecosystem.

For this first article, we'll stay at the conceptual + infrastructure
layer:

-   What do short-term vs long-term memory mean in practice
-   How LangGraph models them with threads, checkpoints, and stores
-   How do you wire this into your graph so that we can easily plug in
    specific memory optimization techniques

## Agent with memory

The baseline agent implemented above had a very simple functionality:

-   The state only contained the user query and the generated response.
-   Each call built a fresh prompt from scratch using only the current
    input.
-   Nothing from the previous turn was carried over.

But for a decent enough agent, we need to have a sophisticated memory
layer that has:

-   memory within a single conversation
-   memory across conversations (user profile, preferences, past tasks)
-   tools to inspect and modify that memory

LangGraph's persistence layer is built exactly for this.

Before diving into the specifics, let\'s first understand a bit about
short-term and long-term memory and how LangGraph handles each one.

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-53.png){.kg-image
loading="lazy" width="2000" height="646"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-53.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-53.png 1000w, https://www.dailydoseofds.com/content/images/size/w1600/2025/11/image-53.png 1600w, https://www.dailydoseofds.com/content/images/2025/11/image-53.png 2316w"
sizes="(min-width: 720px) 720px"}

### Thread-level memory (short-term)

Short-term memory is what helps an agent stay coherent inside a single
session. If a user asks a question, follows up, clarifies something, and
then asks the agent to take an action, all of that context should stay
alive inside the agent.

LangGraph represents this with threads.

A thread groups multiple interactions of the same conversation, similar
to how an email app shows all replies in one place. Inside a thread,
LangGraph stores things like:

-   Previous messages
-   Tool results and observations
-   Summaries or intermediate reasoning
-   Partial state that should carry through the session

This is the agent's working memory. It makes multi-turn interaction
possible.

A key detail is that LangGraph persists this working memory using
checkpoints, which are automatic snapshots of the graph state we saw
earlier.

As long as the thread is active, these checkpoints allow the agent to
resume the conversation with full context. When the thread ends,
short-term memory naturally expires, and it will not be reused for a
different session unless you use the same `thread_id`.

### Cross-thread memory (long-term)

Some information must survive the end of the session. An agent may need
to remember user preferences across days, store facts learned earlier,
or carry forward project information that spans many tasks.

This is long-term memory.

LangGraph stores long-term memory as JSON documents inside a memory
store. Each piece of memory is organized using:

-   Namespaces, which act like folders.
-   Keys, which act like filenames inside those folders.

Since this memory does not disappear when a conversation ends, an agent
can accumulate knowledge across runs, personalize responses, and behave
more consistently over time.

------------------------------------------------------------------------

Short-term and long-term memory work together. Short-term memory
provides continuity within a session. Long-term memory provides
continuity across sessions.

To really understand how LangGraph enables this, we need to look at the
three foundational components: threads, checkpoints, and stores.

#### Threads

A thread is the container that holds the history of a conversation. It
is the central unit of continuity in LangGraph.

Key points:

-   A thread is identified by a `thread_id`.
-   It represents all runs that belong to the same logical session.
-   Each time you invoke a graph with that `thread_id`, LangGraph
    records new state updates inside the same thread.

You pass the thread ID like this:

    config = {"configurable": {"thread_id": "user-123"}}

In practice, this means:

-   All calls with `thread_id="user-123"` belong to the same timeline.
-   The short-term memory for that session lives inside this thread.
-   If you enable a checkpointer, the state for that thread persists
    across calls and can be restored at any time.

Once you understand threads, checkpoints make more sense.

#### Checkpoints

Inside every thread, LangGraph creates checkpoints. A checkpoint is a
snapshot of the graph's state at a specific moment. It captures
everything necessary to understand what has happened so far and what
should happen next.

Each checkpoint stores:

-   `Values`: the current state channels.
-   `Config`: the thread ID, checkpoint ID, and other config details.
-   `Next`: which nodes should run next in the workflow.
-   `Metadata`: information about which node wrote what state.
-   `Tasks`: pending tasks or interruptions to resume later.

Checkpoints serve two important purposes:

1.  They give agents short-term memory by recording a running timeline
    of the session.
2.  They allow the system to restore or replay state at any point, which
    is critical for debugging, resuming workflows, or handling
    interruptions.

You do not manually create checkpoints. LangGraph does it automatically
whenever you compile the graph with a checkpointer.

Let\'s understand checkpoints with a small example. We will build a
graph with a state and two nodes and then observe how LangGraph records
the evolution of that state at each step.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:634px;position:relative"}
::: {style="width:100%;padding-bottom:71.92429022082018%"}
:::
:::

In this snippet, we define a simple `State` with two fields:

-   `foo` which stores a string.
-   `bar` which stores a list of strings and uses the `add` operator to
    append values rather than overwrite them.

We then define two nodes:

-   `node_a` updates `foo` to `"a"` and appends `"a"` to the `bar` list.
-   `node_b` updates `foo` to `"b"` and appends `"b"` to the `bar` list.

These nodes mimic the kind of incremental updates that happen in a real
agent workflow.

Now we connect the nodes into a graph and compile it with a
checkpointer.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:516px;position:relative"}
::: {style="width:100%;padding-bottom:65.11627906976743%"}
:::
:::

Here we build a simple graph:

1.  We create a `StateGraph` that uses our `State` structure.
2.  We add our two nodes to the graph.
3.  We define the flow: the graph starts at `START`, runs `node_a`, then
    `node_b`, and finally reaches `END`.

The important part is the `InMemorySaver`. This is the checkpointer. It
tells LangGraph to save a snapshot of the entire state after each step
of the graph. These snapshots become the checkpoints that represent the
short-term memory timeline for this run.

Now we run the graph.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:651px;position:relative"}
::: {style="width:100%;padding-bottom:41.78187403993856%"}
:::
:::

Here we invoke the graph with:

-   An empty initial state.
-   A thread ID of `"1"`, which groups all checkpoints for this run
    under the same thread.

The graph runs `node_a` and then `node_b`.

Each node returns updates that are merged into the running state.

The final state becomes:

-   `foo` is `"b"` because it gets overwritten by each node.
-   `bar` contains `["a", "b"]` because values are appended through the
    `Annotated[..., add]` field.

The final print shows the merged result after all nodes have completed.

But the useful part is not only the final output. Checkpoints also
record how the state evolved step by step.

We can pull the entire history of a thread by using the
`get_state_history` method on the `graph` object as follows:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:576px;position:relative"}
::: {style="width:100%;padding-bottom:50.69444444444444%"}
:::
:::

This code fetches all checkpoints for the thread and prints them from
earliest to latest. Each checkpoint contains:

-   `created_at`: when the checkpoint was recorded.
-   `metadata`: information about which node executed.
-   `values`: the state snapshot at that moment.

These snapshots represent the agent\'s working memory timeline.

This will return a `StateSnapshot` object that corresponds to the entire
history of the thread ID provided in the config, and in our case, we get
the following output:

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-88.png){.kg-image
loading="lazy" width="806" height="480"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-88.png 600w, https://www.dailydoseofds.com/content/images/2025/11/image-88.png 806w"
sizes="(min-width: 720px) 720px"}

Here is what the checkpoints represent:

-   Checkpoint 0 and 1: the initial state of the graph before any nodes
    run.
-   Checkpoint 2: the state after `node_a` completes.
-   Checkpoint 3: the state after `node_b` completes, which is also the
    final state.

Each checkpoint contains:

-   The short-term memory at that step.
-   The node that produced the update.
-   A timestamp for debugging and replay.
-   Any task or interrupt metadata if those features were used.

Since checkpoints capture the state at each step, they are incredibly
helpful for building intelligent agents. They allow you to:

-   View the conversation or workflow at each stage.
-   Inspect when messages, tool outputs, or summaries were added.
-   Debug memory-related issues.
-   Replay or restore partial agent runs.

This is the backbone of short-term memory in LangGraph, which we shall
discuss next.

### Short-term memory layer

Now that we understand how checkpoints work, let us build a short-term
memory layer for our agent. This is the part of the system that
remembers everything that happened within a single conversation thread.

In most LangGraph chat setups, short-term memory lives directly inside
the graph state. A common pattern is to store all messages in a list
that grows with each turn.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:622px;position:relative"}
::: {style="width:100%;padding-bottom:41.80064308681672%"}
:::
:::

Here we are defining a state object that holds the entire conversation
history. The important pieces are:

-   `messages` contains a list of user messages, AI messages, tool
    calls, and tool results.
-   The `Annotated[..., operator.add]` configuration tells LangGraph how
    updates should be merged. By using `operator.add`, new messages are
    appended to the existing list instead of replacing it.

This is what allows the conversation to grow over time and what gives us
short-term memory.

Next, we define a node that reads the full conversation, calls the LLM,
and appends the model's reply.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:682px;position:relative"}
::: {style="width:100%;padding-bottom:53.958944281524936%"}
:::
:::

This node behaves like a conversational language model:

-   It constructs the full prompt by combining a system message with
    everything stored in `state["messages"]`.
-   It sends this complete history to the LLM. The model can now see the
    entire conversation so far.
-   It returns a dictionary containing the new message. Because
    `messages` uses `operator.add`, the reply will be appended to the
    list instead of replacing it.

This is the key difference from a stateless agent. The model sees the
entire history every time because the state holds it, and the
checkpointer persists it.

Now we compile the graph that uses this `MessagesState` and enable
checkpointing to persist state between calls:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:682px;position:relative"}
::: {style="width:100%;padding-bottom:57.18475073313783%"}
:::
:::

Here we are creating a simple graph:

-   It has a single node, `chat_llm`, which handles one turn of
    conversation.
-   The graph starts at `START`, runs `chat_llm`, and then reaches
    `END`.
-   We compile it with an `InMemorySaver` checkpoint. This is what
    allows LangGraph to save and restore the conversation state across
    multiple calls.

Without the checkpointer, each invocation would be stateless again. With
it, we get persistent short-term memory inside a thread.

Now we run two turns of conversation using the same `thread_id`.

For that, we first declare the config:

::: code-toolbar
``` {.language-python tabindex="0"}
config = {"configurable": {"thread_id": "user_123"}}
```

::: toolbar
::: toolbar-item
Copy
:::
:::
:::

Now we run two turns of conversation using the same `thread_id`:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:740px;position:relative"}
::: {style="width:100%;padding-bottom:58.78378378378378%"}
:::
:::

This produces the following output:

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-57.png){.kg-image
loading="lazy" width="1002" height="549"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-57.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-57.png 1000w, https://www.dailydoseofds.com/content/images/2025/11/image-57.png 1002w"
sizes="(min-width: 720px) 720px"}

Turn 1:

-   We pass the first user message.
-   The graph runs.
-   The LLM produces an answer.
-   LangGraph saves a checkpoint containing both the user message and
    the AI reply.

Turn 2:

-   We send a new user message, but we keep the same `thread_id`.
-   LangGraph automatically loads the latest checkpoint for this thread.
-   That checkpoint contains the entire conversation from Turn 1.
-   It merges our new message into the existing list.
-   The node runs again, and now the LLM sees the full conversation from
    both turns.

This explains why the model can correctly interpret the second question.
It has access to everything that happened in Turn 1 because the
checkpointer restored it.

Here\'s what happens behind the scenes:

-   During the first call, LangGraph stores a checkpoint at every step
    of the graph for `thread_id = "user_123"`.
-   During the second call, LangGraph:
    -   loads the latest checkpoint
    -   merges the new input messages into the stored list
    -   runs the node again with the combined history
    -   saves another checkpoint that contains the updated conversation

We do not need to manually keep track of history or pass old messages
around.\
The checkpointer handles everything.

Short-term memory now lives in two places:

1.  The latest checkpoint for the thread.
2.  The `messages` channel inside that checkpoint.

This is how LangGraph enables conversational continuity for agents.

### Inspecting memory

One of the best parts of LangGraph's persistence layer is that you can
inspect memory, not just use it.

Two key helpers:

1.  `graph.get_state(config)` returns the latest snapshot for a given
    thread.
2.  `graph.get_state_history(config)` returns a chronological list of
    all checkpoints for a thread.

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:616px;position:relative"}
::: {style="width:100%;padding-bottom:55.1948051948052%"}
:::
:::

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-58.png){.kg-image
loading="lazy" width="1004" height="129"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-58.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-58.png 1000w, https://www.dailydoseofds.com/content/images/2025/11/image-58.png 1004w"
sizes="(min-width: 720px) 720px"}

This gives us a `StateSnapshot` object with some important information
about the thread and other metadata that includes input and output token
details.

This gives us full transparency into LLM costs, latency, and gives us a
better idea of what to optimize for a production-grade setup.

Why this matters for memory:

-   You can debug memory behaviour and see exactly what messages and
    summaries existed at each step.
-   You can build tools that visualise how memory evolves over time.
-   You can validate memory optimization (this will come in handy when
    we start to build memory optimization techniques).

### Long-term memory

Short-term memory is handled by checkpointers and threads. It lets an
agent remember everything that happened inside a single conversation.
But once the thread ends, that memory disappears.

What if you want your agent to remember something across conversations?
For example:

-   a user's preferences
-   project context that spans sessions
-   facts learned last week that must remain available today

To handle this, LangGraph exposes a Store interface with implementations
like `InMemoryStore`. Unlike short-term memory, which resets when the
thread ends, anything written to a store survives across sessions.

Long-term memories are stored inside namespaces. A namespace acts like a
folder or label that groups related memory items together.

A namespace is defined as a tuple, and it can contain one or more parts
depending on how you want to organize your data:

::: code-toolbar
``` {.language-python tabindex="0"}
namespace_for_memory = (<user_id>, "memories")
```

::: toolbar
::: toolbar-item
Copy
:::
:::
:::

The namespace can represent anything, it does not always have to be
based on a user ID. You can use it to group memories however you want,
depending on the structure of your application.

Let\'s look at how this is implemented in LangGraph:

::: {style="overflow:hidden;margin-left:auto;margin-right:auto;border-radius:10px;width:100%;max-width:646px;position:relative"}
::: {style="width:100%;padding-bottom:77.70897832817337%"}
:::
:::

In the code above:

-   We create an `InMemoryStore`, which is the simplest Store
    implementation.\
    In production, you would use a persistent store such as Redis,
    Postgres, or a vector store.
-   We define a `namespace` tuple. In this example, the namespace groups
    memories by user.
-   We write a memory item using `store.put`. Each memory item has:
    -   a namespace
    -   an ID
    -   a value
-   We retrieve all memories in the namespace using `store.search`. The
    search returns memory entries ordered with the newest first. We then
    print the value of the latest memory.

This is how long-term memory is stored and retrieved across sessions.

The store can also perform vector-based search. You can attach an
embedding model and specify which fields in your memory objects should
be embedded.

This lets your agent search long-term memory semantically, such as:

-   find all tasks that mention onboarding
-   retrieve memories related to databases
-   find past plans similar to this one

This is very useful in larger systems where memories accumulate over
time and a simple exact key lookup is not enough.

### Bringing it all together

Short-term and long-term memory solve two different problems for an
agent. Short-term memory gives continuity inside a single conversation.
Long-term memory preserves important information across many
conversations.

A real agent usually needs both.

LangGraph lets you combine these layers in a clean and modular way. The
pattern looks like this:

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/image-83.png){.kg-image
loading="lazy" width="2000" height="1030"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2025/11/image-83.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2025/11/image-83.png 1000w, https://www.dailydoseofds.com/content/images/size/w1600/2025/11/image-83.png 1600w, https://www.dailydoseofds.com/content/images/size/w2400/2025/11/image-83.png 2400w"
sizes="(min-width: 720px) 720px"}

-   Use `InMemorySaver` (or any other Checkpointer) to maintain
    short-term memory through checkpoints inside a thread.
-   Use `InMemoryStore` (or another Store implementation) to keep
    durable memories that survive even after the thread ends.

This gives you a full memory stack, which involves short-term memory for
conversation flow, and long-term memory for persistent user or domain
knowledge.

Here is how you set this up at a high level:

1.  The conversation runs through a graph that keeps messages and state
    in checkpoints.\
    This is your short-term memory layer.
2.  Whenever the agent discovers something worth remembering long-term,
    such as a preference or a fact, you write it into a Store under a
    namespace.
3.  On future turns or even future sessions, a retrieval node can query
    the Store, fetch relevant memories, and inject them into the prompt
    before the LLM runs.
4.  The new information is merged with the existing checkpoint state,
    allowing the agent to use both context layers when generating
    responses.

This pattern gives you a memory-layered agent. It can:

-   continue a conversation smoothly without losing context
-   recall user-level information across sessions
-   build up knowledge over time
-   adapt its behavior for each user or task

All of this works without manually managing history across calls.
Short-term memory lives inside threads and checkpoints. Long-term memory
lives inside a Store indexed by namespaces.

You now have both pieces. In practice, your agent would look something
like:

-   a chat node that handles the short-term conversation using the state
-   a retrieval or pre-processing node that loads long-term memories
    from the Store
-   a writing node that stores new information learned during the
    conversation

This is the core architecture for combining both memory layers into one
cohesive system. It gives you a foundation on which more advanced agent
behaviors can be built.

Given everything we have discussed here in this issue, consider this
task as an exercise. Let us know if you are stuck.

## Conclusion

This is a good spot to end Part 1 of our memory optimization deep dive.

So far, we've deliberately started from the ground up:

-   We saw what a truly stateless agent looks like, one that can answer
    a single question well, but completely falls apart the moment you
    ask a follow-up question.
-   We built up the core LangGraph mental model: state, nodes, edges,
    and how data flows through a graph in a transparent, step-by-step
    way.
-   We wired a baseline stateless agent that only knows about the user
    query and response, with no notion of conversation history.
-   From there, we introduced the memory side of the LangGraph
    ecosystem:
    -   threads as "one ongoing conversation"
    -   checkpoints as snapshots of state over time
    -   short-term memory as state living inside a thread (for example,
        a `messages` list)
    -   long-term memory as data living in a store, namespaced by things
        like `user_id`
    -   the config layer (`thread_id`, `checkpoint_id`, `user_id`) as
        the routing mechanism that ties it all together

At this point, you should have a clear picture of what is actually
happening when we say "the agent has memory":

-   Short-term memory in LangGraph is just the state being carried
    forward across steps and across invocations, keyed by a `thread_id`.
-   Long-term memory in LangGraph is information we choose to persist in
    a store and retrieve later, even from new threads.
-   Checkpoints give us a full timeline of how that memory evolves, and
    let us inspect the behaviour from any point in that timeline.

We haven't optimized anything yet. But we now know exactly where memory
lives and how LangGraph manages it.

That's the whole point of this introductory article.

In the next article, we'll move from "where memory lives" to "how to use
it well".

We'll walk through the full ladder of memory optimization strategies and
implement them concretely in LangGraph.

For each technique, we will:

-   explain the core idea in simple terms
-   show how it maps to short-term and/or long-term memory
-   implement it as a LangGraph pattern (state design + nodes + edges +
    store usage)
-   discuss pros, cons, and when you should actually use it

At a high level, here's the roadmap for Part 2 and the optimization
techniques we will look at:

-   Sequential memory: send the full conversation history to the model
    every time and see why this naive baseline breaks first.
-   Sliding window memory: keep only the most recent slice of the
    conversation in context and drop older turns once you hit a limit.
-   Summarization: compress older parts of the conversation into a
    concise summary.
-   Retrieval-based memory: store past interactions externally and pull
    back only the most relevant pieces for the current query.
-   Hierarchical memory: organise memory into layers (recent context,
    session summaries, global knowledge) and decide which layers to
    surface for each turn.
-   OS-like memory management: treat memory like an operating system
    treats RAM, paging chunks of history in and out of context as
    needed.

And other techniques such as:

-   Token compression: rewrite or restructure information to say the
    same thing in fewer tokens.
-   Smart filtering: score and select only the most relevant memories
    for the current request.
-   Memory consolidation: periodically reorganise and summarise
    accumulated memory into more stable, compact representations that
    stay useful over long time spans.

As always, thanks for reading.

Any questions?

Feel free to post them in the comments.

Or

If you wish to connect privately, feel free to initiate a chat here:

![[Connect via
chat]{style="white-space: pre-wrap;"}](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/Screenshot-2023-07-28-at-3.36.00-PM.png){.kg-image
loading="lazy" width="1475" height="337"
srcset="https://www.dailydoseofds.com/content/images/size/w600/2023/07/Screenshot-2023-07-28-at-3.36.00-PM.png 600w, https://www.dailydoseofds.com/content/images/size/w1000/2023/07/Screenshot-2023-07-28-at-3.36.00-PM.png 1000w, https://www.dailydoseofds.com/content/images/2023/07/Screenshot-2023-07-28-at-3.36.00-PM.png 1475w"
sizes="(min-width: 720px) 720px"}

::: {.post-tags .content-width .mb-lg}
[Agents](https://www.dailydoseofds.com/tag/agents/){.post-tag
.tag-agents aria-label="Agents"} [AI Agent Crash
Course](https://www.dailydoseofds.com/tag/ai-agent-crash-course/){.post-tag
.tag-ai-agent-crash-course aria-label="AI Agent Crash Course"}
[LLMs](https://www.dailydoseofds.com/tag/llms/){.post-tag .tag-llms
aria-label="LLMs"}
:::

------------------------------------------------------------------------

::: {.social-share .content-width}
[Share this article]{.social-share-title}
[*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWJyYW5kLXR3aXR0ZXIiIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld2JveD0iMCAwIDI0IDI0IiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZT0iY3VycmVudENvbG9yIiBmaWxsPSJub25lIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPgogIDxwYXRoIHN0cm9rZT0ibm9uZSIgZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSI+PC9wYXRoPgogIDxwYXRoIGQ9Ik0yMiA0LjAxYy0xIC40OSAtMS45OCAuNjg5IC0zIC45OWMtMS4xMjEgLTEuMjY1IC0yLjc4MyAtMS4zMzUgLTQuMzggLS43MzdzLTIuNjQzIDIuMDYgLTIuNjIgMy43Mzd2MWMtMy4yNDUgLjA4MyAtNi4xMzUgLTEuMzk1IC04IC00YzAgMCAtNC4xODIgNy40MzMgNCAxMWMtMS44NzIgMS4yNDcgLTMuNzM5IDIuMDg4IC02IDJjMy4zMDggMS44MDMgNi45MTMgMi40MjMgMTAuMDM0IDEuNTE3YzMuNTggLTEuMDQgNi41MjIgLTMuNzIzIDcuNjUxIC03Ljc0MmExMy44NCAxMy44NCAwIDAgMCAuNDk3IC0zLjc1M2MtLjAwMiAtLjI0OSAxLjUxIC0yLjc3MiAxLjgxOCAtNC4wMTN6Ij48L3BhdGg+Cjwvc3ZnPg==){.icon
.icon-tabler .icon-tabler-brand-twitter}*
Tweet](https://twitter.com/share?text=A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)&url=https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/ "Share on Twitter"){.social-share__item
.twitter .js-share target="_blank" aria-label="Share on Twitter"}
[*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWJyYW5kLWZhY2Vib29rIiB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdib3g9IjAgMCAyNCAyNCIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj4KICA8cGF0aCBzdHJva2U9Im5vbmUiIGQ9Ik0wIDBoMjR2MjRIMHoiIGZpbGw9Im5vbmUiPjwvcGF0aD4KICA8cGF0aCBkPSJNNyAxMHY0aDN2N2g0di03aDNsMSAtNGgtNHYtMmExIDEgMCAwIDEgMSAtMWgzdi00aC0zYTUgNSAwIDAgMCAtNSA1djJoLTMiPjwvcGF0aD4KPC9zdmc+){.icon
.icon-tabler .icon-tabler-brand-facebook}*
Share](https://www.facebook.com/sharer.php?u=https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/ "Share on Facebook"){.social-share__item
.facebook .js-share target="_blank" aria-label="Share on Facebook"}
[*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld2JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiIGNsYXNzPSJmZWF0aGVyIGZlYXRoZXItbGlua2VkaW4iPgogIDxwYXRoIGQ9Ik0xNiA4YTYgNiAwIDAgMSA2IDZ2N2gtNHYtN2EyIDIgMCAwIDAtMi0yIDIgMiAwIDAgMC0yIDJ2N2gtNHYtN2E2IDYgMCAwIDEgNi02eiI+PC9wYXRoPgogIDxyZWN0IHg9IjIiIHk9IjkiIHdpZHRoPSI0IiBoZWlnaHQ9IjEyIj48L3JlY3Q+CiAgPGNpcmNsZSBjeD0iNCIgY3k9IjQiIHI9IjIiPjwvY2lyY2xlPgo8L3N2Zz4=){.feather
.feather-linkedin}*
Share](https://www.linkedin.com/shareArticle?mini=true&url=https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/&title=A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)&summary=A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A) "Share on Linkedin"){.social-share__item
.linkedin .js-share target="_blank" aria-label="Share on Linkedin"}
[*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLW1haWwiIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld2JveD0iMCAwIDI0IDI0IiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+CiAgPHBhdGggc3Ryb2tlPSJub25lIiBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIj48L3BhdGg+CiAgPHJlY3QgeD0iMyIgeT0iNSIgd2lkdGg9IjE4IiBoZWlnaHQ9IjE0IiByeD0iMiI+PC9yZWN0PgogIDxwb2x5bGluZSBwb2ludHM9IjMgNyAxMiAxMyAyMSA3Ij48L3BvbHlsaW5lPgo8L3N2Zz4=){.icon
.icon-tabler .icon-tabler-mail}*
Email](mailto:?subject=A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)&body=https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/%C2%A0A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A) "Share by email"){.social-share__item
.mail aria-label="Share by email"}

*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWxpbmsiIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld2JveD0iMCAwIDI0IDI0IiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZT0iY3VycmVudENvbG9yIiBmaWxsPSJub25lIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPgogICA8cGF0aCBzdHJva2U9Im5vbmUiIGQ9Ik0wIDBoMjR2MjRIMHoiIGZpbGw9Im5vbmUiPjwvcGF0aD4KICAgPHBhdGggZD0iTTkgMTVsNiAtNiI+PC9wYXRoPgogICA8cGF0aCBkPSJNMTEgNmwuNDYzIC0uNTM2YTUgNSAwIDAgMSA3LjA3MSA3LjA3MmwtLjUzNCAuNDY0Ij48L3BhdGg+CiAgIDxwYXRoIGQ9Ik0xMyAxOGwtLjM5NyAuNTM0YTUuMDY4IDUuMDY4IDAgMCAxIC03LjEyNyAwYTQuOTcyIDQuOTcyIDAgMCAxIDAgLTcuMDcxbC41MjQgLS40NjMiPjwvcGF0aD4KPC9zdmc+){.icon
.icon-tabler .icon-tabler-link}* Copy
:::
:::

::: {.bg-acc .mb-xl .comment-section}
::: {.container .wrapper}
::: {#comments .post-comments .radius-double .p-lg .pb-0 .flex-1 .self-align-start}
::: content-width
::: {#ghost-comments-root}
:::
:::
:::
:::
:::

::: {.section .read-next .pt-xl .pb-lg}
::: {.container .wrapper}
## Read next {#read-next .section-title}

::: {.post-feed .mb-lg feed="list"}
[](https://www.dailydoseofds.com/mlops-crash-course-part-16/){.post-card__media}

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/Sanyog-MLOps_-_I-4.png){.lazyload
sizes="280px" data-sizes="auto"
data-srcset="/content/images/size/w300/2025/10/Sanyog-MLOps_-_I-4.png 300w, /content/images/size/w600/2025/10/Sanyog-MLOps_-_I-4.png 600w, /content/images/size/w1000/2025/10/Sanyog-MLOps_-_I-4.png 1000w"
srcset="/content/images/size/w30/2025/10/Sanyog-MLOps_-_I-4.png 30w"
data-src="/content/images/size/w100/2025/10/Sanyog-MLOps_-_I-4.png"}

::: {.post-card__content .flex .flex-col}
::: post-card__info
[MLOps Crash
Course](https://www.dailydoseofds.com/tag/mlops-crash-course-2/){.post-tag
.tag-mlops-crash-course-2 aria-label="MLOps Crash Course"} Nov 9, 2025
[•]{.m-l-sm .m-r-sm} [26 min read]{.post-card__date} []{.flex-1} [
*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWxvY2stb3BlbiIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiB2aWV3Ym94PSIwIDAgMjQgMjQiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+CiAgPHBhdGggc3Ryb2tlPSJub25lIiBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIj48L3BhdGg+CiAgPHJlY3QgeD0iNSIgeT0iMTEiIHdpZHRoPSIxNCIgaGVpZ2h0PSIxMCIgcng9IjIiPjwvcmVjdD4KICA8Y2lyY2xlIGN4PSIxMiIgY3k9IjE2IiByPSIxIj48L2NpcmNsZT4KICA8cGF0aCBkPSJNOCAxMXYtNWE0IDQgMCAwIDEgOCAwIj48L3BhdGg+Cjwvc3ZnPg==){.icon
.icon-tabler .icon-tabler-lock-open}* ]{.post-card__visibility
.has-access tooltip="paid" tabindex="0"}
:::

## [The Full MLOps Blueprint: Monitoring and Observability---Part A](https://www.dailydoseofds.com/mlops-crash-course-part-16/) {#the-full-mlops-blueprint-monitoring-and-observabilitypart-a .post-card__title}

MLOps and LLMOps Crash Course---Part 16.

::: post-authors
-   ![Avi
    Chawla](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/avi-google(1).jpg){.lazyload
    sizes="60px" data-sizes="auto"
    data-srcset="/content/images/size/w30/2024/12/avi-google.jpg 30w, /content/images/size/w100/2024/12/avi-google.jpg 100w"
    srcset="/content/images/size/w30/2024/12/avi-google.jpg 30w"
    data-src="/content/images/size/w100/2024/12/avi-google.jpg"}
-   ![Akshay
    Pachaar](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/38653995(1).png){.lazyload
    sizes="60px" data-sizes="auto"
    data-srcset="/content/images/size/w30/2024/11/38653995.png 30w, /content/images/size/w100/2024/11/38653995.png 100w"
    srcset="/content/images/size/w30/2024/11/38653995.png 30w"
    data-src="/content/images/size/w100/2024/11/38653995.png"}

[[Avi Chawla](https://www.dailydoseofds.com/author/avi/), [Akshay
Pachaar](https://www.dailydoseofds.com/author/akshay/)]{.post-authors-names}
:::
:::

[](https://www.dailydoseofds.com/mlops-crash-course-part-15/){.post-card__media}

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/Sanyog-MLOps_-_I-3.png){.lazyload
sizes="280px" data-sizes="auto"
data-srcset="/content/images/size/w300/2025/10/Sanyog-MLOps_-_I-3.png 300w, /content/images/size/w600/2025/10/Sanyog-MLOps_-_I-3.png 600w, /content/images/size/w1000/2025/10/Sanyog-MLOps_-_I-3.png 1000w"
srcset="/content/images/size/w30/2025/10/Sanyog-MLOps_-_I-3.png 30w"
data-src="/content/images/size/w100/2025/10/Sanyog-MLOps_-_I-3.png"}

::: {.post-card__content .flex .flex-col}
::: post-card__info
[MLOps Crash
Course](https://www.dailydoseofds.com/tag/mlops-crash-course-2/){.post-tag
.tag-mlops-crash-course-2 aria-label="MLOps Crash Course"} Nov 2, 2025
[•]{.m-l-sm .m-r-sm} [35 min read]{.post-card__date} []{.flex-1} [
*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWxvY2stb3BlbiIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiB2aWV3Ym94PSIwIDAgMjQgMjQiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+CiAgPHBhdGggc3Ryb2tlPSJub25lIiBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIj48L3BhdGg+CiAgPHJlY3QgeD0iNSIgeT0iMTEiIHdpZHRoPSIxNCIgaGVpZ2h0PSIxMCIgcng9IjIiPjwvcmVjdD4KICA8Y2lyY2xlIGN4PSIxMiIgY3k9IjE2IiByPSIxIj48L2NpcmNsZT4KICA8cGF0aCBkPSJNOCAxMXYtNWE0IDQgMCAwIDEgOCAwIj48L3BhdGg+Cjwvc3ZnPg==){.icon
.icon-tabler .icon-tabler-lock-open}* ]{.post-card__visibility
.has-access tooltip="paid" tabindex="0"}
:::

## [The Full MLOps Blueprint: Model Deployment---Part E](https://www.dailydoseofds.com/mlops-crash-course-part-15/) {#the-full-mlops-blueprint-model-deploymentpart-e .post-card__title}

MLOps and LLMOps Crash Course---Part 15.

::: post-authors
-   ![Avi
    Chawla](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/avi-google(1).jpg){.lazyload
    sizes="60px" data-sizes="auto"
    data-srcset="/content/images/size/w30/2024/12/avi-google.jpg 30w, /content/images/size/w100/2024/12/avi-google.jpg 100w"
    srcset="/content/images/size/w30/2024/12/avi-google.jpg 30w"
    data-src="/content/images/size/w100/2024/12/avi-google.jpg"}
-   ![Akshay
    Pachaar](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/38653995(1).png){.lazyload
    sizes="60px" data-sizes="auto"
    data-srcset="/content/images/size/w30/2024/11/38653995.png 30w, /content/images/size/w100/2024/11/38653995.png 100w"
    srcset="/content/images/size/w30/2024/11/38653995.png 30w"
    data-src="/content/images/size/w100/2024/11/38653995.png"}

[[Avi Chawla](https://www.dailydoseofds.com/author/avi/), [Akshay
Pachaar](https://www.dailydoseofds.com/author/akshay/)]{.post-authors-names}
:::
:::

[](https://www.dailydoseofds.com/mlops-crash-course-part-14/){.post-card__media}

![](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/Sanyog-MLOps_-_I-2.png){.lazyload
sizes="280px" data-sizes="auto"
data-srcset="/content/images/size/w300/2025/10/Sanyog-MLOps_-_I-2.png 300w, /content/images/size/w600/2025/10/Sanyog-MLOps_-_I-2.png 600w, /content/images/size/w1000/2025/10/Sanyog-MLOps_-_I-2.png 1000w"
srcset="/content/images/size/w30/2025/10/Sanyog-MLOps_-_I-2.png 30w"
data-src="/content/images/size/w100/2025/10/Sanyog-MLOps_-_I-2.png"}

::: {.post-card__content .flex .flex-col}
::: post-card__info
[MLOps Crash
Course](https://www.dailydoseofds.com/tag/mlops-crash-course-2/){.post-tag
.tag-mlops-crash-course-2 aria-label="MLOps Crash Course"} Oct 26, 2025
[•]{.m-l-sm .m-r-sm} [21 min read]{.post-card__date} []{.flex-1} [
*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWxvY2stb3BlbiIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiB2aWV3Ym94PSIwIDAgMjQgMjQiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+CiAgPHBhdGggc3Ryb2tlPSJub25lIiBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIj48L3BhdGg+CiAgPHJlY3QgeD0iNSIgeT0iMTEiIHdpZHRoPSIxNCIgaGVpZ2h0PSIxMCIgcng9IjIiPjwvcmVjdD4KICA8Y2lyY2xlIGN4PSIxMiIgY3k9IjE2IiByPSIxIj48L2NpcmNsZT4KICA8cGF0aCBkPSJNOCAxMXYtNWE0IDQgMCAwIDEgOCAwIj48L3BhdGg+Cjwvc3ZnPg==){.icon
.icon-tabler .icon-tabler-lock-open}* ]{.post-card__visibility
.has-access tooltip="paid" tabindex="0"}
:::

## [The Full MLOps Blueprint: Model Deployment---Part D](https://www.dailydoseofds.com/mlops-crash-course-part-14/) {#the-full-mlops-blueprint-model-deploymentpart-d .post-card__title}

MLOps and LLMOps Crash Course---Part 14.

::: post-authors
-   ![Avi
    Chawla](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/avi-google(1).jpg){.lazyload
    sizes="60px" data-sizes="auto"
    data-srcset="/content/images/size/w30/2024/12/avi-google.jpg 30w, /content/images/size/w100/2024/12/avi-google.jpg 100w"
    srcset="/content/images/size/w30/2024/12/avi-google.jpg 30w"
    data-src="/content/images/size/w100/2024/12/avi-google.jpg"}
-   ![Akshay
    Pachaar](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/38653995(1).png){.lazyload
    sizes="60px" data-sizes="auto"
    data-srcset="/content/images/size/w30/2024/11/38653995.png 30w, /content/images/size/w100/2024/11/38653995.png 100w"
    srcset="/content/images/size/w30/2024/11/38653995.png 30w"
    data-src="/content/images/size/w100/2024/11/38653995.png"}

[[Avi Chawla](https://www.dailydoseofds.com/author/avi/), [Akshay
Pachaar](https://www.dailydoseofds.com/author/akshay/)]{.post-authors-names}
:::
:::
:::
:::
:::
:::

::: {.container .wrapper}
[]{.footer-top}

::: row
::: {.col-xs-12 .col-md-5}
::: {.footer__brand .flex .items-center}
![Daily Dose of Data
Science](./A%20Practical%20Deep%20Dive%20Into%20Memory%20Optimization%20for%20Agentic%20Systems%20(Part%20A)_files/logo-subsatck2.svg){.footer__logo
.mr .lazyload sizes="200px" data-sizes="auto"
data-srcset="/content/images/size/w300/2023/06/logo-subsatck2.svg 300w, /content/images/size/w600/2023/06/logo-subsatck2.svg 600w"
srcset="/content/images/size/w30/2023/06/logo-subsatck2.svg 30w"
data-src="/content/images/size/w100/2023/06/logo-subsatck2.svg"}
:::

::: {#footer-input-label .footer__description}
A daily column with insights, observations, tutorials and best practices
on python and data science. Read by industry professionals at big tech,
startups, and engineering students, across:
:::

::: social-links
[*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWJyYW5kLXR3aXR0ZXIiIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld2JveD0iMCAwIDI0IDI0IiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZT0iY3VycmVudENvbG9yIiBmaWxsPSJub25lIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPgogIDxwYXRoIHN0cm9rZT0ibm9uZSIgZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSI+PC9wYXRoPgogIDxwYXRoIGQ9Ik0yMiA0LjAxYy0xIC40OSAtMS45OCAuNjg5IC0zIC45OWMtMS4xMjEgLTEuMjY1IC0yLjc4MyAtMS4zMzUgLTQuMzggLS43MzdzLTIuNjQzIDIuMDYgLTIuNjIgMy43Mzd2MWMtMy4yNDUgLjA4MyAtNi4xMzUgLTEuMzk1IC04IC00YzAgMCAtNC4xODIgNy40MzMgNCAxMWMtMS44NzIgMS4yNDcgLTMuNzM5IDIuMDg4IC02IDJjMy4zMDggMS44MDMgNi45MTMgMi40MjMgMTAuMDM0IDEuNTE3YzMuNTggLTEuMDQgNi41MjIgLTMuNzIzIDcuNjUxIC03Ljc0MmExMy44NCAxMy44NCAwIDAgMCAuNDk3IC0zLjc1M2MtLjAwMiAtLjI0OSAxLjUxIC0yLjc3MiAxLjgxOCAtNC4wMTN6Ij48L3BhdGg+Cjwvc3ZnPg==){.icon
.icon-tabler .icon-tabler-brand-twitter}*
Twitter](https://x.com/_avichawla){.twitter aria-label="Twitter"}
[*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld2JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiIGNsYXNzPSJmZWF0aGVyIGZlYXRoZXItbGlua2VkaW4iPgogIDxwYXRoIGQ9Ik0xNiA4YTYgNiAwIDAgMSA2IDZ2N2gtNHYtN2EyIDIgMCAwIDAtMi0yIDIgMiAwIDAgMC0yIDJ2N2gtNHYtN2E2IDYgMCAwIDEgNi02eiI+PC9wYXRoPgogIDxyZWN0IHg9IjIiIHk9IjkiIHdpZHRoPSI0IiBoZWlnaHQ9IjEyIj48L3JlY3Q+CiAgPGNpcmNsZSBjeD0iNCIgY3k9IjQiIHI9IjIiPjwvY2lyY2xlPgo8L3N2Zz4=){.feather
.feather-linkedin}*
LinkedIn](https://www.linkedin.com/in/avi-chawla/){.Linkedin
aria-label="LinkedIn"}
[*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWJyYW5kLWdpdGh1YiIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiB2aWV3Ym94PSIwIDAgMjQgMjQiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+CiAgPGRlc2M+RG93bmxvYWQgbW9yZSBpY29uIHZhcmlhbnRzIGZyb20gaHR0cHM6Ly90YWJsZXItaWNvbnMuaW8vaS9icmFuZC1naXRodWI8L2Rlc2M+CiAgPHBhdGggc3Ryb2tlPSJub25lIiBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIj48L3BhdGg+CiAgPHBhdGggZD0iTTkgMTljLTQuMyAxLjQgLTQuMyAtMi41IC02IC0zbTEyIDV2LTMuNWMwIC0xIC4xIC0xLjQgLS41IC0yYzIuOCAtLjMgNS41IC0xLjQgNS41IC02YTQuNiA0LjYgMCAwIDAgLTEuMyAtMy4yYTQuMiA0LjIgMCAwIDAgLS4xIC0zLjJzLTEuMSAtLjMgLTMuNSAxLjNhMTIuMyAxMi4zIDAgMCAwIC02LjIgMGMtMi40IC0xLjYgLTMuNSAtMS4zIC0zLjUgLTEuM2E0LjIgNC4yIDAgMCAwIC0uMSAzLjJhNC42IDQuNiAwIDAgMCAtMS4zIDMuMmMwIDQuNiAyLjcgNS43IDUuNSA2Yy0uNiAuNiAtLjYgMS4yIC0uNSAydjMuNSI+PC9wYXRoPgo8L3N2Zz4=){.icon
.icon-tabler .icon-tabler-brand-github}*
Github](https://github.com/ChawlaAvi/Daily-Dose-of-Data-Science){.github
aria-label="Github"}
[*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLXJzcyIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiB2aWV3Ym94PSIwIDAgMjQgMjQiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+CiAgPHBhdGggc3Ryb2tlPSJub25lIiBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIj48L3BhdGg+CiAgPGNpcmNsZSBjeD0iNSIgY3k9IjE5IiByPSIxIj48L2NpcmNsZT4KICA8cGF0aCBkPSJNNCA0YTE2IDE2IDAgMCAxIDE2IDE2Ij48L3BhdGg+CiAgPHBhdGggZD0iTTQgMTFhOSA5IDAgMCAxIDkgOSI+PC9wYXRoPgo8L3N2Zz4=){.icon
.icon-tabler .icon-tabler-rss}*
RSS](https://www.dailydoseofds.com/rss){.rss aria-label="RSS"}
:::
:::

::: {.col-xs-12 .col-md-7}
[Navigation]{.fw-700 .mb-sm .display-block .text-12}

-   [Newsletter](https://join.dailydoseofds.com/)
-   [More](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#)
-   [ Contact](https://www.dailydoseofds.com/contact/)
-   [ FAQs](https://www.dailydoseofds.com/faq/)
-   [ About](https://www.dailydoseofds.com/about/)
-   [Search
    🔎](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/#/search/)
:::
:::

::: footer__bottom
::: footer__copy
©2025 [Daily Dose of Data Science](https://www.dailydoseofds.com/). All
rights reserved.
:::
:::
:::

*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWNpcmNsZS1jaGVjayIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiB2aWV3Ym94PSIwIDAgMjQgMjQiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+CiAgPHBhdGggc3Ryb2tlPSJub25lIiBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIj48L3BhdGg+CiAgPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iOSI+PC9jaXJjbGU+CiAgPHBhdGggZD0iTTkgMTJsMiAybDQgLTQiPjwvcGF0aD4KPC9zdmc+){.icon
.icon-tabler .icon-tabler-circle-check}*
*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWFsZXJ0LW9jdGFnb24iIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld2JveD0iMCAwIDI0IDI0IiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZT0iY3VycmVudENvbG9yIiBmaWxsPSJub25lIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPgogIDxwYXRoIHN0cm9rZT0ibm9uZSIgZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSI+PC9wYXRoPgogIDxwYXRoIGQ9Ik04LjcgM2g2LjZjLjMgMCAuNSAuMSAuNyAuM2w0LjcgNC43Yy4yIC4yIC4zIC40IC4zIC43djYuNmMwIC4zIC0uMSAuNSAtLjMgLjdsLTQuNyA0LjdjLS4yIC4yIC0uNCAuMyAtLjcgLjNoLTYuNmMtLjMgMCAtLjUgLS4xIC0uNyAtLjNsLTQuNyAtNC43Yy0uMiAtLjIgLS4zIC0uNCAtLjMgLS43di02LjZjMCAtLjMgLjEgLS41IC4zIC0uN2w0LjcgLTQuN2MuMiAtLjIgLjQgLS4zIC43IC0uM3oiPjwvcGF0aD4KICA8bGluZSB4MT0iMTIiIHkxPSI4IiB4Mj0iMTIiIHkyPSIxMiI+PC9saW5lPgogIDxsaW5lIHgxPSIxMiIgeTE9IjE2IiB4Mj0iMTIuMDEiIHkyPSIxNiI+PC9saW5lPgo8L3N2Zz4=){.icon
.icon-tabler .icon-tabler-alert-octagon}*
*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLWFsZXJ0LXRyaWFuZ2xlIiB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdib3g9IjAgMCAyNCAyNCIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj4KICA8cGF0aCBzdHJva2U9Im5vbmUiIGQ9Ik0wIDBoMjR2MjRIMHoiIGZpbGw9Im5vbmUiPjwvcGF0aD4KICA8cGF0aCBkPSJNMTIgOXYybTAgNHYuMDEiPjwvcGF0aD4KICA8cGF0aCBkPSJNNSAxOWgxNGEyIDIgMCAwIDAgMS44NCAtMi43NWwtNy4xIC0xMi4yNWEyIDIgMCAwIDAgLTMuNSAwbC03LjEgMTIuMjVhMiAyIDAgMCAwIDEuNzUgMi43NSI+PC9wYXRoPgo8L3N2Zz4=){.icon
.icon-tabler .icon-tabler-alert-triangle}*

Great! You've successfully signed up. Please check your email.

Welcome back! You\'ve successfully signed in.

You\'ve successfully subscribed to Daily Dose of Data Science.

Your link has expired.

Success! Check your email for magic link to sign-in.

Success! Your billing info has been updated.

Your billing was not updated.

*![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGNsYXNzPSJpY29uIGljb24tdGFibGVyIGljb24tdGFibGVyLXgiIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld2JveD0iMCAwIDI0IDI0IiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlPSJjdXJyZW50Q29sb3IiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+CiAgPHBhdGggc3Ryb2tlPSJub25lIiBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIj48L3BhdGg+CiAgPGxpbmUgeDE9IjE4IiB5MT0iNiIgeDI9IjYiIHkyPSIxOCI+PC9saW5lPgogIDxsaW5lIHgxPSI2IiB5MT0iNiIgeDI9IjE4IiB5Mj0iMTgiPjwvbGluZT4KPC9zdmc+){.icon
.icon-tabler .icon-tabler-x}*

::: {#ghost-portal-root testid="portal-root"}
:::

::: {#sodo-search-root}
:::

::: overlay
:::

::: {.crisp-client aria-live="polite" translate="no" tabindex="-1" lang="en" dir="ltr" style="--crisp-color-theme-10: 240, 242, 245; --crisp-color-theme-20: 242, 247, 248; --crisp-color-theme-100: 220, 237, 246; --crisp-color-theme-200: 102, 120, 138; --crisp-color-theme-500: 68, 121, 145; --crisp-color-theme-600: 60, 113, 137; --crisp-color-theme-700: 50, 101, 124; --crisp-color-theme-800: 42, 90, 112; --crisp-color-theme-900: 39, 85, 106; --crisp-color-theme-reverse: 255, 255, 255;"}
::: cc-1lkve
:::

::: {#crisp-chatbox .cc-yv368 data-hidden="false" force-show="false" color-mode="light" availability="online" lock-maximized="false" website-logo="false" last-operator-face="false" ongoing-operator-face="false" availability-tooltip="false" hide-vacation="false" blocked="false" mobile-view="false" full-view="false" small-view="false" large-view="true" has-local-messages="false" was-availability-online="true" is-activity-ongoing="false" hide-on-away="false" hide-on-mobile="false" position-reverse="true"}
::: {.cc-1kr6o .cc-cxjxh .cc-jx6a3}
::: {.cc-18ov6 maximized="false" is-failure="false" role="button" tabindex="0" aria-label="Open chat" pane-animate-entrance="false" pop="minimized:open"}
[]{.cc-1442g}[[[]{.cc-11f3x .cc-16kzz
partial-pending="false"}]{.cc-otlyh data-id="chat_closed"
is-ongoing="false"}]{.cc-1qbp0 .cc-1o31k}
:::
:::
:::

::: {.cc-yv368 .cc-vx6i0}
:::

::: {.cc-yv368 .cc-1tx1r}
:::

::: {.cc-yv368 .cc-jcxto color-mode="light"}
:::
:::

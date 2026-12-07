<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/thegubernaut/gubernaut/main/.github/assets/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/thegubernaut/gubernaut/main/.github/assets/logo-light.svg" alt="" width="72" height="72">
  </picture>
</p>

<h1 align="center">Gubernaut</h1>

<p align="center"><b>A governor for agentic systems.</b></p>
<p align="center">Today, when an AI agent sends the same request again word for word, it stops it at the fourth try. Tries 1 to 3 are still sent and billed.</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/thegubernaut/gubernaut/main/.github/assets/stop-demo.gif" width="760" alt="A terminal runs the no-key demo against a stand-in model. With nothing watching, all 25 tries of the same request reach the model. Through Tiller, 3 reach it and the 4th is stopped; tries 4 to 25 never reach the model.">
</p>

[![Apache-2.0](https://img.shields.io/badge/code-Apache--2.0-000000)](https://www.apache.org/licenses/LICENSE-2.0)
[![arXiv 2607.24339](https://img.shields.io/badge/arXiv-2607.24339-000000)](https://arxiv.org/abs/2607.24339)
[![DOI 10.5281/zenodo.21303518](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21303518-000000)](https://doi.org/10.5281/zenodo.21303518)
[![gubernaut.com](https://img.shields.io/badge/site-gubernaut.com-000000)](https://gubernaut.com)

An agent stuck in a loop keeps paying for turns that make no progress. The steam engine got
a governor in 1788, and AI agents need one too. Gubernaut is that governor, built by one
engineer. Before each call its deterministic controller decides: send it on, add an instruction
to break the loop, or stop it. It reads three numbers about each turn (**intensity, valence, repetition**), never
the words. Tiller, the proxy, works those numbers out locally from the messages the agent
sends. Same input, same decision, every run.

From software, to money, to machines. Only software is released; money and machines are a
direction, not products.

---

## One controller, two ways to run it

```mermaid
flowchart LR
  A["Your agent<br/>(OpenAI SDK, LangChain,<br/>LlamaIndex, AutoGen, ElizaOS)"] -->|"chat request"| T["Gubernaut Tiller<br/>local proxy, :8000"]
  T -->|"governed call"| U["The model you already use"]
  T -. "the 4th word-for-word repeat<br/>is stopped here, never sent" .-> A
  subgraph Keel["Gubernaut Keel: the same decision, in-process"]
    K["@gubernaut/core · gubernaut-core"] --> P["posture: DEFAULT · INHIBIT · REGROUND"]
  end
```

| | What it is | Install | Code |
|---|---|---|---|
| **Gubernaut Tiller** | A local proxy for the OpenAI chat completions route only; the Responses API gets a 403. It stops a request repeated word for word at its fourth try, itself. | `pip install gubernaut-sdk` | [thegubernaut/tiller](https://github.com/thegubernaut/tiller) |
| **Gubernaut Keel** | A library inside the program. It decides; the program does the stopping. | `npm install @gubernaut/core` · `cargo add gubernaut-core` | [thegubernaut/keel](https://github.com/thegubernaut/keel) |
| ElizaOS plugin | A client of Tiller. It does nothing without the proxy running. | `npm install @gubernaut/plugin-gcc` | [thegubernaut/gubernaut](https://github.com/thegubernaut/gubernaut) |

**See the stop first**, no API key: `git clone https://github.com/thegubernaut/gubernaut && cd gubernaut && pip install gubernaut-sdk && python examples/hard_stop_demo.py`.

**Start Tiller, then point the client at it.** Both lines are needed: nothing listens on port 8000
until the proxy is running.

```bash
pip install gubernaut-sdk
gubernaut-proxy --upstream https://api.openai.com
```

```python
client = OpenAI(base_url="http://localhost:8000/v1")
```

---

## What it measured

**Spend.** On the verbatim-loop battery of the pre-registered receipts benchmark, a runaway loop
governed by Tiller used **4.1% to 20.2%** of the ungoverned spend. In other words it saved
**79.8% to 95.9%**, across seven measured configurations in four model families, with both arms
making the same number of attempts. Gemini-native Gemma is free-tier only, so those rows are
token deltas and carry no dollar claim. The hard stop lands at turn 4, and turns 1 to 3 are sent
and billed.

**Behaviour.** Across four frontier model families, each one's replies judged by all four, the
governed arm was calmer in **15/16** generator×judge cells by sign and **13/16 at p<.05**.
**One cell is a null: −0.04, GPT×Gemini.** It sits on the calmest host and is reported beside the
headline everywhere the headline appears.

**Scope.** Injection resistance is claimed for the controller only, the part that reads numbers
and no text. That boundary is architectural and not yet adversarially tested. The part that writes
the reply reads text by necessity, and its compliance is measured, not assumed.

---

## The repositories

| Repository | What is in it |
|---|---|
| [**gubernaut**](https://github.com/thegubernaut/gubernaut) | The main copy of the code: the Python proxy, the JavaScript and Rust controllers, the ElizaOS plugin, the engineering receipts and the bench |
| [**tiller**](https://github.com/thegubernaut/tiller) | The same code, with a front page that explains Tiller in plain language |
| [**keel**](https://github.com/thegubernaut/keel) | The same code, with a front page that explains Keel in plain language |
| [**Gubernaut_Validation**](https://github.com/thegubernaut/Gubernaut_Validation) | The paper's evidence: transcripts, judge panels, the sealed matrices, and the scripts that recompute the headline. The data is sealed by SHA-256 and timestamped |

**The paper:** *Gubernaut: A Deterministic Homeostatic Controller for Affect-Regulated LLM
Agents, Validated Across Independent Model Families.* A preprint, not peer reviewed. [arXiv 2607.24339](https://arxiv.org/abs/2607.24339) ·
[DOI 10.5281/zenodo.21303518](https://doi.org/10.5281/zenodo.21303518) (the concept DOI, which
always resolves to the latest version) · [PDF](https://gubernaut.com/paper/gubernaut_whitepaper.pdf)

**See the runs:** [gubernaut.com/research](https://gubernaut.com/research) has the paper, the
results and a recorded dashboard of every sealed run. It is a recorded run replay with no live API.

---

Code under Apache-2.0, research data under CC-BY-4.0. Free and self-hosted, with no account, and
nothing is sent back to the lab. Questions: [contact@gubernaut.com](mailto:contact@gubernaut.com)
or [GitHub issues](https://github.com/thegubernaut/gubernaut/issues).

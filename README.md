# What should software know about itself?

**The System Information Ontology (SIO) · A proposal from Rob Mennell, kn0wthyself**

We're proposing a **System Information Ontology**. When we consider what an LLM needs to know to make a good decision, we can design the system information accordingly. 

We’d like your feedback: how can we make this ontology durable, so it works today and tomorrow? What have we missed, what don't we need?

[View the one-page graphic](./sio-self-knowledge.png)

## Two ways to describe the same system

Let's use an example. You ask your AI assistant to email Sam. “Sent,” it replies. Then you open your outbox. Next to the message to Sam, the app says **Waiting to send**. Your laptop is offline. The mail app can show you what happened. Could the assistant see that same information when it answered?

Start with the **system as designed**. The developers decided what should happen when someone presses Send without an internet connection. In this app, the message goes into the outbox so the app can try again after the connection returns. That decision explains why the outbox exists and what pressing Send does.

The mail app on your laptop is a **running instance** of that system. Is the message to Sam still waiting? Has the app already tried again? Someone else running the same version can have a working connection and an empty outbox. To answer your question, the assistant needs the status of *your message*.

The working paper borrows the terms *genotype* for the design and *phenotype* for the instance. Each perspective also has a history, a present, and a future. Crossing the two gives us six places to look for an answer.

| Time | The app’s design | Your mail app |
| --- | --- | --- |
| **Past** | Why did the devs add an outbox? A design note records their reason for keeping messages when the connection drops. | When did my last email go out? The app’s send history records the time the outgoing mail server accepted it. |
| **Present** | What should Send do when I’m offline? The app’s rules say to keep the email in the outbox. | Is my email to Sam still in the outbox? Its current status says **Waiting to send**. |
| **Future** | Do the developers plan to add “Undo Send”? The product roadmap is where to look for that decision. | When will the app try sending it again? In this example, the next attempt waits for the laptop to reconnect. |

Both future questions matter, but they call for different evidence. The roadmap tells you what the developers intend to build. The retry rule and the current outbox entry tell you what to expect for Sam’s email. If the app retries on reconnection, the assistant can name that condition even when it cannot give you an exact time.

## What would count as an answer?

With access to that status, the assistant could give you this answer.

> Your email to Sam is still in the outbox. Your laptop is offline, and the app will try again when it reconnects.

Three kinds of information support that answer. **Behavioral contracts** (`G-PRES-04`) describe what the app promises when you press Send. **Queue and buffer state** (`P-PRES-04`) tells you what is waiting in this outbox. **Capability state** (`P-PRES-12`) tells you what the app can do now. It can keep your email for later. It needs a connection to hand the message to the outgoing mail server.

The evidence also has limits. **Self-model completeness** asks how much of the process the app can see. A record that the outgoing server accepted Sam’s email supports saying it was sent. Knowing whether it reached Sam’s inbox would require further evidence. **Self-model currency** asks whether the information is still fresh. If the laptop has reconnected since the assistant last looked, it should check the message again before telling you it is still waiting.

## Whose question are we answering?

You want to know whether your email to Sam went out. An operator investigating a mail problem may need to know how many messages are waiting across many accounts and when the failures began. A peer agent deciding whether to retry Sam’s email needs to know whether the app will retry on its own. Otherwise it might send a duplicate.

SIO proposes six audience profiles for the **end user, developer, operator, autonomous system itself, peer agent and compliance auditor**. The autonomous system has the broadest proposed scope, covering all 63 core types. For any use case, identify the audience, the facts relevant to its decision, how much detail it needs and how fresh the evidence must be. What an audience may access is a separate decision.

## The proposed inventory

SIO v1.0 proposes **63 core information types**. Each has a stable identifier within this version, a description, a typical way to obtain it and an indication of how quickly it changes. The identifiers start with `G` for design (genotype) or `P` for instance (phenotype). Each entry below pairs the paper’s term with a question you can try on your own system.

<details>
<summary><strong>Explore all 63 types across the six domains</strong></summary>

### Design history (10 types)

| ID | Information type | A question it helps answer |
| --- | --- | --- |
| `G-PAST-01` | Version history | What changed between versions? |
| `G-PAST-02` | Authorship record | Who or what last changed this component? |
| `G-PAST-03` | Architectural decision record | Why did we choose this design, and which alternatives did we consider? |
| `G-PAST-04` | Dependency evolution | When did we introduce or replace this dependency? |
| `G-PAST-05` | Contract evolution | When did the developers change what the app promises after someone presses Send? |
| `G-PAST-06` | Deprecation record | Which interfaces have we already marked for retirement? |
| `G-PAST-07` | Refactoring history | When did we reorganise the code while preserving its external behaviour? |
| `G-PAST-08` | Test evolution | How have the tests for sending mail while offline changed? |
| `G-PAST-09` | Security audit trail | Which security reviews and fixes does this version incorporate? |
| `G-PAST-10` | AI interaction history | Which changes did an AI propose, and which did a reviewer accept? |

### Current design (15 types)

| ID | Information type | A question it helps answer |
| --- | --- | --- |
| `G-PRES-01` | Component inventory | Which components make up the mail app? |
| `G-PRES-02` | Structural relationships | Which component depends on the email sender? |
| `G-PRES-03` | Interface surface | What calls does the sender accept, and what does it return? |
| `G-PRES-04` | Behavioral contracts | What does the app confirm when it accepts a request to send an email? |
| `G-PRES-05` | Architectural intent | Why does the app have a separate process for retrying outgoing mail? |
| `G-PRES-06` | Architectural boundaries | Which components may call the provider directly? |
| `G-PRES-07` | Criticality weighting | Which components would have the largest impact if they failed? |
| `G-PRES-08` | Evaluation topology | Which checks cover each part of the delivery path? |
| `G-PRES-09` | Language and framework identity | Which languages, frameworks and runtimes does the build use? |
| `G-PRES-10` | Data models and schemas | What fields does an outbox entry contain? |
| `G-PRES-11` | Configuration surface | Which retry limits can an operator configure? |
| `G-PRES-12` | Security model | Which roles may read or change the routing rules? |
| `G-PRES-13` | Error taxonomy | Which failure modes does the sender recognise? |
| `G-PRES-14` | Cross-cutting concerns | How is retry behaviour coordinated across components? |
| `G-PRES-15` | Self-model completeness | Which components or delivery steps are missing from our account of the system? |

### Planned design (7 types)

| ID | Information type | A question it helps answer |
| --- | --- | --- |
| `G-FUT-01` | Planned modifications | Do the devs plan to add “Undo Send”? |
| `G-FUT-02` | Deprecation schedule | When do we plan to retire the old interface? |
| `G-FUT-03` | Migration targets | Which provider or framework do we plan to migrate to? |
| `G-FUT-04` | Scalability projections | Which design change will we need at the next capacity threshold? |
| `G-FUT-05` | Evolution constraints | Which guarantees must survive the migration? |
| `G-FUT-06` | Declared extension points | Where could a developer add support for another mail provider? |
| `G-FUT-07` | Dependency trajectory | Which library will we need to upgrade or replace? |

### Operating history (10 types)

| ID | Information type | A question it helps answer |
| --- | --- | --- |
| `P-PAST-01` | Deployment history | Which release ran here during the incident? |
| `P-PAST-02` | Incident record | What caused the last outage, and how did we recover? |
| `P-PAST-03` | Performance baselines | How long do emails usually wait in the outbox at this time of day? |
| `P-PAST-04` | Usage patterns | When does this account usually send the most email? |
| `P-PAST-05` | Configuration change log | When was the retry limit changed on this instance? |
| `P-PAST-06` | Anomaly history | Which unusual delivery patterns have we investigated? |
| `P-PAST-07` | Scaling event history | What happened the last time we added workers? |
| `P-PAST-08` | Security event history | When did this instance last rotate its credentials? |
| `P-PAST-09` | Evaluator signal history | What did the delivery checker report leading up to the incident? |
| `P-PAST-10` | Self-modification record | Which change did this instance apply to itself, and what followed? |

### Current operation (14 types)

| ID | Information type | A question it helps answer |
| --- | --- | --- |
| `P-PRES-01` | Process state | Is the retry worker running? |
| `P-PRES-02` | Resource consumption | How much memory is it using? |
| `P-PRES-03` | Active connections | Which provider connections are open? |
| `P-PRES-04` | Queue and buffer state | Which emails are waiting in this outbox? |
| `P-PRES-05` | Current error state | Which failures are active now? |
| `P-PRES-06` | Behavioral observations | How long are emails spending in the outbox today? |
| `P-PRES-07` | Anomaly state | What looks unusual relative to expected behaviour? |
| `P-PRES-08` | Environment context | Which region and runtime is this instance using? |
| `P-PRES-09` | Configuration state | Which retry limit is active here? |
| `P-PRES-10` | Dependency health | Is the provider responding to our latest health checks? |
| `P-PRES-11` | Security posture | Are any credentials used by this instance close to expiry? |
| `P-PRES-12` | Capability state | Can this app send email now, or can it only save messages to send later? |
| `P-PRES-13` | Active evaluator state | Is the delivery checker running, and what is it tracking? |
| `P-PRES-14` | Self-model currency | Has anything relevant changed since our last observation? |

### Expected operation (7 types)

| ID | Information type | A question it helps answer |
| --- | --- | --- |
| `P-FUT-01` | Scheduled deployments | When is this instance scheduled to receive the new release? |
| `P-FUT-02` | Maintenance windows | When is the next maintenance window? |
| `P-FUT-03` | Anticipated load changes | How much traffic do we expect during tomorrow’s event? |
| `P-FUT-04` | Scaling plan | Under what conditions will additional workers start? |
| `P-FUT-05` | Predicted resource needs | At the present rate, when might the queue run out of space? |
| `P-FUT-06` | Pending modifications | Which change has this instance queued to apply to itself? |
| `P-FUT-07` | Risk forecast | Which operating limit are we at risk of breaching? |

</details>

Some systems raise specialised questions. A robot may need to know when its sensors were last calibrated. A group of agents may need to know which peers are available. An assistant that can take actions may need an explicit account of which actions require approval. The paper proposes extensions for cyber-physical systems, multi-agent networks and agentic AI. These sit outside the 63-type core. A question that only arises in your domain is still worth submitting.

## Try it on one decision

1. **Choose a decision your system faces.** For the mail app, use “What can the assistant tell me about my email to Sam right now?” Identify who makes the decision and which running instance it concerns.
2. **Write the answer you would trust.** Include what evidence would support it, how old that evidence can be and which part could remain unknown. Then check what the decision-maker can actually retrieve.
3. **Find the information types involved.** A question can use several types. Record any fact you have to squeeze into a category, any two categories you cannot distinguish, or any distinction the decision depends on that the vocabulary loses.

If the app shows that Sam’s email is waiting but the assistant can see only that it requested a send, you have found a gap in the information the assistant can access. If you have the evidence but the inventory has no adequate way to describe what it means, you may have found a gap in SIO. We’d like to hear about either, especially where you disagree about which it is.

## What remains open

The six domains and 63 types are a proposed starting point. We have yet to establish whether they cover what real systems need or whether the audience profiles fit the people and agents using them. SIO currently takes the form of a structured taxonomy. Formal relationships between types and a machine-readable ontology are future work. A team can try the vocabulary today with source files, logs, and a spreadsheet.

An accurate inventory also leaves a behavioral question open. Two assistants might both correctly tell you that Sam’s email is waiting. One keeps the status it saw when you first asked. The other checks the mail app each time you ask. What will each tell you after the laptop reconnects and the email goes out? Our pending **Self-Knowledge Benchmark (SKB)** proposes ways to check a system’s answers against independent evidence and, separately, to test whether better self-knowledge changes outcomes. We will review, update, and release that following our work on this ontology.

**Bring us one question from your system.** Open a GitHub issue with the decision, who needs the answer, the evidence you would trust, and the closest SIO type if one fits. If you would split a type, merge two, rename one or add an extension, show us the case that made the distinction matter. A few sentences about one real decision are enough.

*Adapted from Rob Mennell, “What There Is to Know: A System Information Ontology for Machine Self-Knowledge in AI-Enabled Software,” working paper, version 8.0, August 2026. SIO v1.0 is the version of the proposed inventory.*

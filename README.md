# Ovia Inc — AX, Agent Executor (fork of google/ax)

![Ovia Inc — the AX axolotl, mascot of Google's Agent Executor, from the upstream repository's own assets](assets/axolotl.svg)

We maintain this fork of [google/ax](https://github.com/google/ax), AX (Agent Executor): Google's open agentic orchestrator, a declarative runtime that sandboxes agentic tasks and runs them at scale. Upstream credit: Google. Licence: Apache-2.0 (see LICENSE).

**Our main site:** https://oviainc.github.io/ai-services/

**Upstream repository:** https://github.com/google/ax

## OVIA Inc Studio Lab

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end.

## What this is

The declarative orchestration seat of the agent operations shelf in our collection:

- The complete upstream project at the fork point: a high-throughput, declarative orchestrator for autonomous agent workloads in a cluster, built on Agent Substrate for sandboxed execution and designed, in the upstream text's own terms, to run billions of tasks per cluster.
- A Kubernetes-shaped declaration model: a task is declared with workspaces and gateway specifications, and AX sandboxes it, wires up its workspace, fences its network, and helps run it at scale.
- The runtime surface the upstream documents: workspaces, tasks, and gateways over a gRPC control plane, written in Go.
- A stated maturity warning, carried in the upstream README itself: core concepts, protocols, and specifications are still being refined, with major breaking changes likely before a stable release.
- Upstream carries about 15,000 stars at the time of this pass.

## Story

Agent frameworks answer how an agent decides; AX answers the layer underneath, how declared agent work gets sandboxed, networked, and run when the count of tasks stops being small. Google published the project as its open agentic orchestrator, and we forked it on September 21, 2026, at the snapshot recorded by merge base d8ed0fe, into the agent operations shelf. The seat it fills is the cluster-scale runtime reference: the declaration shape (workspaces, gateways, tasks) against which the collection's smaller harnesses and single-machine runtimes get compared.

What we evaluate here:

- **The declaration model**: workspaces and gateway specifications as the unit of agent work, against the harness patterns used elsewhere in the collection.
- **Sandbox and fencing behaviour**: what a running task can and cannot reach, verified against the gateway specification the task declares.
- **Throughput shape**: task startup and scheduling behaviour at rising concurrency, read against the upstream scale claims rather than taken from them.
- **Drift and maturity**: the fork stands 186 commits behind upstream, and upstream warns of breaking change; evaluation reads this snapshot as a pattern reference, not a deployment base.

Where the project fits our work:

- **AI agents**, direct fit: the runtime layer for declared, sandboxed agent work at cluster scale.
- **Context engineering**: the workspace declaration is context made explicit: repositories, branches, and network reach stated before a task runs.
- **Business intelligence and data**: task and run records are the raw material of operations reporting; the evaluation covers what the runtime exposes.
- **Virtual production**: batch agent workloads, such as frame or asset processing declared as tasks, are the shape AX targets; the evaluation covers that fit.

## Languages

Upstream ships no translated README editions in this repository, so the French and Spanish editions of the Ovia section follow here; the upstream body below stands in its original English.

### OVIA en français

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des technologies qui répondent, apprennent, créent, immergent, protègent et durent, le tout géré de bout en bout. AX, l'Agent Executor de Google, figure sur l'étagère des opérations d'agents de notre collection comme la référence d'orchestration déclarative : une tâche est déclarée avec ses espaces de travail et ses passerelles, puis AX l'isole dans un bac à sable, branche son espace de travail, encadre son réseau et l'exécute à grande échelle. Nous évaluons le modèle de déclaration, le comportement du bac à sable et la forme du débit, à la lumière des avertissements de maturité que le projet publie lui-même.

### OVIA en español

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio: tecnología que responde, aprende, crea, sumerge, protege y perdura, todo gestionado de principio a fin. AX, el Agent Executor de Google, está en el estante de operaciones de agentes de nuestra colección como la referencia de orquestación declarativa: una tarea se declara con sus espacios de trabajo y sus puertas de enlace, y AX la aísla en un entorno controlado, conecta su espacio de trabajo, delimita su red y la ejecuta a gran escala. Evaluamos el modelo de declaración, el comportamiento del aislamiento y la forma del rendimiento, a la luz de las advertencias de madurez que el propio proyecto publica.

## Modifications by Ovia Inc

Documentation only. Upstream code and content are unchanged from the fork point, except for documentation notes added before this pass: a short fork reference note, replaced by this expanded treatment (Ovia section, story, language editions, and repository details) on November 30, 2026. Where a later commit in this repository says otherwise, that commit governs.

<h1>
  <img src="assets/axolotl.svg" width="70" align="absmiddle" alt="AX axolotl">
  AX
</h1>

> [!WARNING]
> We are still actively refining our core concepts, protocols,
> and specifications. We will likely to introduce major breaking
> changes prior to a stable release.

**Declare an agentic task with workspaces and gateway specifications. AX sandboxes it, wires up its workspace, fences its network, and helps running it at scale.**

AX is a high-throughput, declarative orchestrator to run billions of autonomous agent workloads in a cluster. It runs on top of [Agent Substrate](https://github.com/agent-substrate/substrate) for sandboxed execution and is built to run billions of tasks per cluster. If you have used Kubernetes, `ax` will feel similar.

```yaml
# task.yaml
apiVersion: ax.io/v1alpha1
kind: Workspace
metadata:
  name: golang
spec:
  git:
    - repo: https://github.com/golang/go.git
      branch: "my-fix"
---
apiVersion: ax.io/v1alpha1
kind: Task
metadata:
  name: test
spec:
  workspaces:
    - name: golang
      goal: "Ensure that Go tool chain is available and is built from source"
  debug: true   # lets you `ax ssh` into the sandbox
```

Then apply it, watch it come up, and look over the agent's shoulder:

```bash
ax apply -f task.yaml
ax watch task test
ax ssh test -- ls -al /workspace
```

## Why?

Agents are a new kind of workload. They are neither stateless microservices nor run-to-completion batch jobs. They accumulate state, need strict isolation, call out to model APIs and tool servers, and can burn money in a loop if nobody is watching. AX gives you four small primitives that handle all of that declaratively:

| You want to... | AX gives you |
|---|---|
| Run untrusted agent code in an isolated sandbox with CPU/memory limits | **`Task`** |
| Pre-wire Git repos, MCP servers, and skill packages so every agent starts warm | **`Workspace`** |
| Lock outbound traffic down to an explicit host allowlist | **`Gateway`** |
| Configure which LLM the platform itself uses, with credentials from a Kubernetes secret | **`Model`** |
| Pause an idle agent and pick up exactly where it left off | `ax suspend` / `ax resume` |
| Shell into a running agent to see what it is doing | `ax ssh` |

Everything is expressed as `ax.io/v1alpha1` manifests and applied with a single command.

## Quick start

### 1. Install the CLI

```bash
go install github.com/google/ax/cmd/ax@latest
```

This puts the `ax` binary in `$(go env GOPATH)/bin`. Make sure that directory is on your `PATH`.

### 2. Deploy the control plane

You need a Kubernetes cluster, [`ko`](https://ko.build/) (`brew install ko`), a container registry your cluster can pull from, and a reachable Agent Substrate Control API (in-cluster default: `api.ate-system.svc.cluster.local:443`).

```bash
make deploy AX_IMAGE_REPO=<your-registry>
```

This deploys Redis, then builds and deploys the control plane images with `ko`. Everything lands in the `ax-system` namespace.

### 3. Run your first task

```bash
ax apply -f examples/task.yaml       # Task + Workspace + Gateway + Model in one file
ax get tasks
# NAME      ATESPACE   PHASE     ACTOR           WORKER-IP    AGE
# task123   default    Running   task123         10.20.3.67   1m

ax watch task task123                # stream phase and condition changes live
ax ssh task123 -- ls -la /workspace  # poke around inside the sandbox
ax suspend task task123              # checkpoint and pause
ax resume task task123               # pick up where it left off
```

Want to see the whole lifecycle end to end? Run [`./demo.sh`](demo.sh). It applies a custom workspace, waits for readiness, runs commands over `ax ssh`, and suspends the task.

## Documentation

| Guide | Read it to... |
|---|---|
| [Concepts](docs/concepts.md) | Learn what a `Task`, `Workspace`, `Gateway`, and `Model` each do, and how a task moves through phases and conditions. |
| [Manifests](docs/manifests.md) | Write your own YAML, with an annotated example of every kind. |
| [Sandbox](docs/sandbox.md) | See what the runner does on boot and what your command can rely on: metadata server, guest services, environment. |
| [Runners](docs/runner.md) | Understand the contract between the control plane and the task container, and build your own runner image to replace the default. |
| [Networking](docs/networking.md) | Reach a running task through the atenet router from the cluster, your laptop, or a gRPC client. |
| [Architecture](DESIGN.md) | Understand how the control plane fits together, plus the [API reference](DESIGN.md#api-reference). |
| [Development](docs/development.md) | Build, test, and ship changes to AX itself. |

## CLI usage

`ax` talks to the control plane over gRPC. It is deliberately `kubectl`-shaped: `apply`, `get`, `describe`, `watch`, `delete`, plus a few agent-specific verbs.

### Everyday commands

```bash
# Apply anything (multi-document YAML, file or stdin)
ax apply -f examples/task.yaml

# Tasks
ax get tasks                          # list
ax get tasks -a my-atespace           # list in another atespace
ax get task task123                   # full spec + live status as YAML
ax describe task task123              # human-readable detail
ax watch task task123                 # stream status and condition transitions
ax suspend task task123               # checkpoint actor state and pause
ax resume task task123                # resume a suspended task
ax delete task task123

# Shell into the running sandbox
ax ssh task123                        # interactive shell (task needs spec.debug: true)
ax ssh task123 -- ls -la /workspace   # one-off command
ax ssh task123 -- python3 main.py

# Gateways, workspaces, models follow the same pattern
ax get gateways
# NAME              ATESPACE   LISTENERS             EGRESS-HOSTS
# default-gateway   default    8494/gRPC,8080/HTTP   *
ax describe gateway default-gateway
ax delete gateway default-gateway

ax get workspaces
# NAME                ATESPACE   GIT-REPOS   MCP-SERVERS
# default-workspace   default    1           1
ax describe workspace default-workspace
ax delete workspace default-workspace

ax get models
# NAME            ATESPACE   PROVIDER   MODEL
# default-model   default    google     gemini-3.8-flash
ax describe model default-model
ax delete model default-model

# Connection plumbing
ax ctx                                # active kube context and how ax is reaching the control plane
ax tunnel list                        # background tunnels (state lives in ~/.ax/tunnels)
ax tunnel stop
ax version
```

### Works with `kubectx`

`ax` follows your active Kubernetes context. Switch clusters and `ax` resolves and tunnels to that cluster's control plane in the background.

```bash
kubectx staging-cluster
ax get tasks

kubectx prod-cluster
ax get tasks

# Or target a context without switching
ax --context=dev-cluster get tasks
```

### Global flags

| Flag | Description | Default |
|---|---|---|
| `-a`, `--atespace` | Atespace scope for the command | `default` |
| `-n`, `--namespace` | Kubernetes namespace where AX is installed | `ax-system` |
| `--context` | Kubernetes context to target | active `kubectx` / `current-context` |
| `--server` | Control plane address, bypassing auto-detection | derived from kube context, or `$AX_SERVER` |

## License

Apache License 2.0. See [LICENSE](LICENSE) for details.

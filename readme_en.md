# zIPC: inter-process communication so fast you cannot feel it

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net/platform.html](https://zpascal.net/platform.html) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/zIPC/issues)

> Chinese version: [readme.md](readme.md) | English version: [readme_en.md](readme_en.md)

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

> **One-line definition**: zIPC is a cross-platform process communication library based on **shared memory + message queues**; through a **pure C ABI** interface, processes on the same machine — whether written in C++, Python, Go or any other language — exchange data with **< 1 ms latency**.
>
> **Key milestone**: **LingoFuse** already relies on zIPC for large-scale same-machine communication in production, peaking above 50 million calls per day. **Rock solid.**

---

## Still losing sleep over inter-process communication?

In distributed systems, inter-process communication looks simple but is full of pitfalls:

- **Sockets?** Fine across machines; on the same machine it is using a sledgehammer to crack a nut — the TCP stack overhead alone is enough to run IPC ten times.
- **Pipes?** Only parent-child processes, one-way; for two-way you need two.
- **Shared memory?** Fast, yes, but synchronization, locking and lifetime management — get it wrong and you get a segfault and debug until you doubt your life.
- **gRPC?** Using gRPC on the same machine is like driving a truck to pick up a parcel — the protocol stack is too heavy.

Worse still: your service is written in C++, the neighbouring team uses Python and the team downstairs uses Go. Want them to talk efficiently? First you write a pile of serialization, codec and protocol-adaptation glue code.

**Then zIPC says: stop grinding — leave it to me.**

---

## Why is it fast? — the hard-core technical breakdown

### 1. Shared memory + message queue = the killer combination

- **Bulk data goes through shared memory**: zero copy, zero serialization overhead. You write it, the other side reads it directly — no "copy and paste" in between.
- **Control signalling goes through message queues**: lightweight, reliable, ordered, ultra-low latency.

**Like parcel sorting:** small parcels go on the conveyor belt, big ones sit on the shelf for pickup.

### 2. Zero copy — data "teleports"

Traditional communication copies data several times: user space → kernel space → the peer's kernel space → the peer's user space. Every copy adds latency.

zIPC's approach: **data is written once, and the other side reads the same memory block directly**.

**Measured data**: shared-memory synchronous operations have **150x lower latency** than Unix domain sockets. Not a little faster — two orders of magnitude faster.

### 3. Data integrity checking — no loss, no corruption

Every shared-memory block starts with a `ShmHeader`:
- Magic number `0xDEC0DEAD` verifies identity
- CRC32 checksum guarantees data integrity
- Data-length field prevents out-of-bounds access

**Anyone who tampers with the data gets rejected by zIPC with an error code.**

### 4. Lease mechanism — no more getting up at midnight to delete zombie memory

What is the most annoying thing about shared memory? **Manual cleanup.** A process crashes and its shared memory keeps squatting there.

zIPC introduces a **lease mechanism**:
- When a shared-memory block is created, a `.lease` file is created under `/dev/shm` or `/tmp`
- It is deleted automatically when the process exits normally
- Zombie memory left uncleaned for more than 30 seconds is **reclaimed by the system automatically**

**You never have to get up at midnight to run `ipcrm` by hand again.**

### 5. Non-blocking send + timeout control — never a traffic jam

Every send operation uses `try_send()`; when the queue is full it returns `IPC_ERR_BUSY` immediately and **never blocks**.

Client RPC supports timeout + cancel:
- `ipc_client_set_timeout()` controls the maximum wait time
- `ipc_client_cancel()` cancels an in-flight call at any time

### 6. Health monitoring — service down? You know first

Each server worker thread updates its heartbeat periodically, and a dedicated monitor thread checks every second. No response for 5 seconds? A warning is logged immediately.

**Before you notice the problem, zIPC has already recorded it for you.**

---

## Same-machine communication options compared: the gap at a glance

- **zIPC** — latency: **< 1 ms**, throughput: **10,000+ /s**, cross-language: ✅ C ABI, configuration complexity: very low, production-verified: **18+ months**
- **Unix Domain Socket** — latency: 1-2 ms, throughput: ~5,000 /s, cross-language: ❌ needs wrapping, configuration complexity: medium, production-verified: ✅
- **TCP loopback** — latency: 2-3 ms, throughput: ~3,000 /s, cross-language: ✅ universal, configuration complexity: low, production-verified: ✅
- **gRPC (same machine)** — latency: 5-10 ms, throughput: ~1,000 /s, cross-language: ✅ universal, configuration complexity: high, production-verified: ✅
- **ZeroMQ IPC** — latency: 3-5 ms, throughput: ~4,000 /s, cross-language: ✅ universal, configuration complexity: medium, production-verified: ✅
- **Raw shared memory** — latency: 0.1-0.5 ms, throughput: extremely high, cross-language: ❌ hand-written, configuration complexity: extremely high, production-verified: 🤷

**zIPC's positioning**: gives you **performance close to raw shared memory** but **you do not manage memory, locks, synchronization or lifetimes by hand** — fully automatic, no brain power needed. **And LingoFuse has already used it hard in production.**

---

## Who uses it, and where?

### 🎮 Game servers
The combat engine is C++, the business logic is C#, the ops tooling is Python — the three talk over zIPC on the same machine with < 1 ms latency, and players feel nothing.

### 🤖 AI inference services
Python loads the model, C++ does pre/post-processing, Go is the gateway — model parameters travel through shared memory, cutting inference latency by 30%.

### 🏭 Industrial automation
A Delphi PLC host application + a C++ motion-control card talk in real time over zIPC — **two orders of magnitude faster than a traditional serial port**.

### 🔧 Microservice sidecar
A sidecar proxy in a service mesh talks to the main service over zIPC — no network port occupied and no firewall restrictions.

### 📦 Plugin systems
The host is C++, plugins can be written in any language — plugins call host functions over zIPC, and **a plugin crash does not affect the host process**.

---

## 5-minute quick start

### Server (C++)

```cpp
#include "z_ipc_api.h"

static void AddHandler(void* trigger, const void* data, size_t size,
                       void** out, size_t* out_size) {
    int a = *(int*)data;
    int b = *(int*)((char*)data + 4);
    int sum = a + b;
    *out = ipc_alloc(sizeof(int));
    *(int*)*out = sum;
    *out_size = sizeof(int);
}

int main() {
    ipc_server_handle_t svr = ipc_server_create("calc_service", 4);
    ipc_server_register_binary_reply(svr, "add", AddHandler, nullptr);
    // service is up; waiting to be called
    while(1) sleep(1);
}
```

### Python client (3 lines)

```python
from lingofuse import C4
client = C4("CalcService", "ipc:calc_service")
result = client.add(10, 20)  # 30, latency < 1ms
```

### Go client (3 lines too)

```go
client, _ := lingofuse.NewClient()
client.PrepareClient("ipc:calc_service")
result, _ := client.Call("CalcService", param, 3000)
```

**A C++ service called directly from Python and Go — latency < 1 ms; you cannot even feel the process boundary.**

---

## Version status: v1.2.0, production ready

Current stable version **v1.2.0** (2026-08-26), including:

- ✅ Zero-copy shared-memory transport
- ✅ CRC32 data integrity checking
- ✅ Lease mechanism that cleans up zombie resources automatically
- ✅ Non-blocking send (never hangs)
- ✅ Client RPC timeout + cancel
- ✅ Server worker health monitoring
- ✅ Cross-platform (Windows / Linux / macOS / BSD)
- ✅ Pure C ABI, callable from any language
- ✅ **Used at large scale in LingoFuse production**

---

## Building

zIPC uses **CMake** for cross-platform builds:

```bash
mkdir build && cd build
cmake .. -DZIPC_BUILD_SHARED=ON -DZIPC_ENABLE_LOGGING=OFF
make -j$(nproc)
```

- **Windows**: prebuilt DLLs are provided (`z_ipc_64.dll` / `z_ipc_32.dll`)
- **Linux**: run `build_on_linux.sh` for a fully automatic build
- **macOS / BSD**: build with CMake yourself

---

## FAQ

**Q: What is the difference between zIPC and gRPC?**

- **Positioning** — gRPC: general RPC (cross-machine + same-machine); zIPC: **high-performance same-machine IPC**
- **Same-machine latency** — gRPC: 5-10 ms; zIPC: **< 1 ms**
- **Serialization** — gRPC: Protobuf (overhead); zIPC: **zero copy (no overhead)**
- **Port usage** — gRPC: needs a port; zIPC: **needs none**
- **Cross-language** — gRPC: needs generated stubs; zIPC: **call the C ABI directly**

**In plain words:** gRPC across machines, **zIPC on the same machine**.

**Q: What is the relationship between zIPC and LingoFuse?**

zIPC is the same-machine communication engine of LingoFuse. LingoFuse's IPC layer is built on zIPC. **If you only need same-machine communication, use zIPC directly; if you need full cross-language RPC + service discovery + load balancing, use LingoFuse.**

**Q: Which languages are supported?**

zIPC itself is based on the C ABI, so any language with FFI can call it. Through LingoFuse bindings, C, C++, Python, Go, Rust, Java, C#, Pascal and more are supported.

**Q: Is it stable in production?**

LingoFuse has run zIPC in production for **18+ months**, peaking at **more than 50 million calls per day**. **Rock solid.**

---

## Summary

- **Positioning**: **a standalone, cross-platform, C ABI same-machine inter-process communication library**
- **Core value**: make same-machine process communication as fast as passing data inside one process
- **Applicable scenarios**: multi-language same-machine communication, AI inference deployment, game servers, industrial control
- **Advantages**: zero copy, zero serialization, zero configuration, cross-language, automatic lifetime management
- **Trust signal**: **large-scale production use by LingoFuse, 50 million+ calls per day**

**Project URL:** [https://github.com/PassByYou888/zIPC](https://github.com/PassByYou888/zIPC)

**zIPC is the underlying IPC engine of LingoFuse.** If you need full cross-language RPC + service discovery + load balancing + agent communication:

👉 **[https://github.com/PassByYou888/LingoFuse](https://github.com/PassByYou888/LingoFuse)**

**Star, Fork, Issue, PR — all welcome. Every Star you give is fuel for our late-night coding.** ⭐

---

*"Let every language easily call every service on the same machine."* — this is not a slogan; it is what zIPC does every day.

---

## What is zIPC? — an IPC engine that stands alone, runs cross-platform and carries LingoFuse on its back

zIPC is not a toy; it is a **process communication library validated at scale in production**:

- **Stands alone**: bound to no upper framework; use it directly in any C/C++ project.
- **Cross-platform**: Windows / Linux / macOS / BSD all work.
- **C ABI interface**: any language with FFI can call it — Python via ctypes, Go via CGO, Java via JNA, C# via P/Invoke... all possible.
- **Used at large scale by LingoFuse**: LingoFuse's same-machine communication layer is built on zIPC and handles tens of millions of calls every day.

```mermaid
flowchart TB
    subgraph AppLayer["Application layer (any language)"]
        Cpp["C++"]
        Py["Python"]
        Go["Go"]
        Java["Java"]
        Cs["C#"]
        Pas["Pascal"]
    end

    subgraph ABILayer["C ABI interface layer (zIPC API)"]
        API["z_ipc_api.h<br/>pure C interface"]
    end

    subgraph Core["zIPC core engine"]
        SHM["Shared memory<br/>(zero-copy transport)"]
        MQ["Message queue<br/>(control signalling)"]
        Lease["Lease mechanism<br/>(automatic cleanup)"]
    end

    subgraph Kernel["OS kernel"]
        OS["Shared memory / named pipes / semaphores"]
    end

    AppLayer -->|"FFI / direct call"| ABILayer
    ABILayer --> Core
    Core --> Kernel

    subgraph LF["LingoFuse ecosystem"]
        LF_Core["LingoFuse core"]
        LF_Core -.->|"large-scale use"| zIPC
    end

    Core -.-> LF
```

**Core design philosophy**: "zero copy, zero serialization, zero configuration". Data going from process A to process B **does not go through a kernel copy, does not go through serialization/deserialization — it directly shares the same memory block**.

---

## Technology Systems

Classified by source files:

- Cross-language RPC and distributed systems (S07)
- Low-level networking and I/O engine (S03)

---

## Code Statistics

- Code lines (non-empty, non-comment): 2,655
- Physical lines: 3,453
- Code files: 8
- Language breakdown: C/C++ 2,548 (96.0%); Shell/Bat/PS 107 (4.0%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 41,796 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 835,920 input tokens, about 334,368 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥16.55（$2.33）
- Claude (Claude Sonnet 5.5/5.6): about ¥35.61（$5.02）
- GPT (GPT-6.2 Sol): about ¥35.61（$5.02）

---

## Licensing and legal risk self-assessment checklist

> This checklist is an engineering self-assessment. It is not legal advice and does not warrant clean title; read the root `LICENSE`, `THIRD_PARTY_NOTICES.md` and `LICENSES/` before use or distribution.

- **Root license**: MIT (see the root `LICENSE`); third-party components (if any) retain their own licenses.
- **Source redistribution**: keep the root `LICENSE`, copyright notices, source-file headers and third-party license notices; when modifying third-party files, keep the original notices and state the changes.
- **Binary and model distribution**: ship this repository's license and third-party notices with the package; if Release assets contain third-party libraries or models, attach their full license texts and attribution as required upstream.
- **Commercial / closed-source distribution**: you may use the original parts after retaining the copyright and license notices; if GPL/LGPL/proprietary third-party files are included, check their obligations item by item and replace them or obtain a license first.
- **Patents and standards**: where codecs, algorithms, models or industry standards are involved, the repository license grants no patent license; perform your own FTO / patent assessment before commercial distribution.
- **No warranty**: the software is provided "as is", without warranties of merchantability, fitness for a particular purpose or non-infringement; use at your own risk.
- **Conclusion**: if you cannot accept any residual risk above, replace the relevant components, obtain a license, or stop using or distributing the project.

## About the author

**Lao Zhang (QQ: 600585)** — independent developer (PassByYou888), long-time maintainer of the Z-series open-source projects. Projects and feedback: <https://github.com/PassByYou888>.

<h1 align="center">🪇 Rattle</h1>
<p align="center"><strong>Write fast systems code. Prove what it does.</strong></p>

<p align="center">
  <a href="https://github.com/rattlelang/rattle">Compiler &amp; source</a> ·
  <a href="https://github.com/rattlelang/rattle/blob/main/rattle/docs/GUIDE.md">Learn Rattle</a> ·
  <a href="https://github.com/rattlelang/rattle/tree/main/skills">Agent skills</a> ·
  <a href="https://github.com/rattlelang/awesome-rattle">Awesome Rattle</a> ·
  <a href="https://discord.gg/c6Ap8GQkFA">Join Discord</a>
</p>

Rattle is a Rust-like systems language with machine-checked mathematical proofs. Our independent community advances the language, compiler, libraries and tools so developers and their AI agents can build fast, resource-efficient software and verify what it does.

<p align="center">
  <a href="https://github.com/rattlelang/rattle/tree/main/rattle/examples/ray_tracer"><img width="32%" src="https://raw.githubusercontent.com/rattlelang/rattle/main/rattle/examples/ray_tracer/room-fast.jpg" alt="A sunlit reading room with a leather armchair"></a>
  <a href="https://github.com/rattlelang/rattle/tree/main/rattle/examples/ray_tracer"><img width="32%" src="https://raw.githubusercontent.com/rattlelang/rattle/main/rattle/examples/ray_tracer/town-fast.jpg" alt="A train crossing a viaduct into a hillside town at dusk"></a>
  <a href="https://github.com/rattlelang/rattle/tree/main/rattle/examples/ray_tracer"><img width="32%" src="https://raw.githubusercontent.com/rattlelang/rattle/main/rattle/examples/ray_tracer/desk-fast.jpg" alt="A polished teapot reflecting a globe, a window and a desk"></a>
</p>

**What can you prove about a reflection in a teapot?** Rattle’s [ray tracer](https://github.com/rattlelang/rattle/blob/main/rattle/examples/ray_tracer/README.md) rendered these scenes. Its proofs connect floating-point arithmetic, SIMD and parallel execution to a mathematical model of light. On scenes with millions of shapes, it [matched the speed of a C++ renderer using Intel Embree](https://github.com/rattlelang/rattle/blob/main/rattle/examples/ray_tracer/README.md#performance-preliminary) in preliminary benchmarks. The C++ renderer was faster on smaller scenes.

## Inside the research release

The renderer and the projects below come from [Anthropic’s original Rattle release](https://github.com/anthropics/rattle).

| Question | What to explore |
| --- | --- |
| Can you optimize without changing the answer? | [Three zlib implementations](https://github.com/rattlelang/rattle/blob/main/rattle/examples/zlib/README.md#three-implementations) satisfy the same specification, including one with handwritten AVX-512 assembly. |
| Can you prove what an executable prints? | [A small expression compiler](https://github.com/rattlelang/rattle/blob/main/rattle/examples/exprc/README.md#the-top-level-theorem) proves that the x86 program it emits prints the same result as the interpreter under the machine model. |
| How far can the proof checker scale? | [AnTT](https://github.com/rattlelang/rattle/tree/main/antt/mathlib), the proof assistant behind Rattle, checked translations of over **230,000 theorems** from Lean’s Mathlib. |
| Can a mathematical model boot Linux? | [The executable x86 model](https://github.com/rattlelang/rattle/tree/main/x86-model/x86-examples) boots Linux to a shell on four simulated processors. Its user-space model even runs Doom. |

## Why we forked Rattle

When Anthropic [released Rattle on 17 December 2026](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md), it marked the research preview as unmaintained and closed to contributions. The release is useful for studying proofs and experimenting with trusted code. Anthropic [advises against production use](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#security-considerations) because Rattle and AnTT have known gaps in their guarantees.

We forked Rattle to give contributors a place to get bug fixes, proof improvements and new tools reviewed and merged. We [track upstream changes](https://github.com/rattlelang/rattle/blob/main/CONTRIBUTING.md#tracking-upstream) and develop the language and its ecosystem independently of Anthropic. Our fork remains an [unaudited research preview](https://github.com/rattlelang/rattle/blob/main/rattle/docs/THREAT_MODEL.md) and carries the same production warning.

## Your first proof, with or without an agent

Start with [six lines of Rattle](https://github.com/rattlelang/rattle/blob/main/rattle/tests/programs/separate/a/src/lib.rt#L24-L29). The function promises to return the larger of two bytes. **If you replace `<` with `<=`, does that promise still hold?** Compare the [specification](https://github.com/rattlelang/rattle/blob/main/rattle/tests/programs/separate/a/specs/Lib.antt) and the [two branches of the proof](https://github.com/rattlelang/rattle/blob/main/rattle/tests/programs/separate/a/proofs/Lib.antt#L21-L22).

<details>
<summary>Check your reasoning</summary>

Only equal inputs take a different branch. Either branch returns the same value in that case, so the promise still holds. The proof refers to a compiler-generated branch name, so checking the edited program is a separate step. Try changing `<` to `>` instead. With inputs 2 and 7, the function now returns 2.

</details>

**Give your coding agent a first task.** Open [the community fork](https://github.com/rattlelang/rattle) and paste this prompt. No compiler installation is needed for the walkthrough.

```text
Read AGENTS.md, skills/rattle/SKILL.md and skills/antt/SKILL.md.
Trace max through src, specs and proofs in rattle/tests/programs/separate/a.
Explain what each branch must prove. Compare <, <= and > on equal and
unequal inputs. Find a counterexample for any version that breaks the
contract. Cite the files and distinguish reasoning from a checked build.
```

## Build with us

[Build the compiler](https://github.com/rattlelang/rattle/blob/main/rattle/README.md#building-from-source) · [Learn AnTT](https://github.com/rattlelang/rattle/blob/main/antt/docs/primer.md) · [Propose a change](https://github.com/rattlelang/rattle/issues/new?template=proposal.yml) · [Contribute a fix](https://github.com/rattlelang/rattle/blob/main/CONTRIBUTING.md)

A small example that makes a difficult proof understandable is a good first contribution.

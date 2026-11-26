# Git Happens-Before Race Detector Visualizer

An interactive, pure client-side web visualizer that demonstrates the isomorphism between a **Vector-Clock Happens-Before (HB) Race Detector** and a **Git Commit DAG**.

$$e \to f \iff \mathrm{VC}(e) \le \mathrm{VC}(f) \iff \texttt{git merge-base --is-ancestor } e\ f$$

## How the Git Analogy Works

| Runtime Verification Concept | Git Equivalent |
| :--- | :--- |
| Thread vector clock $VC_i$ | Branch `T1`, `T2`, … |
| Lock vector clock $VC_l$ | Branch `L1`, … |
| Location write/read clocks $VC^{\text{wr}}_x, VC^{\text{rd}}_x$ | Branches `W_x` and `R_x` |
| Local thread step ($VC_i[i] \gets VC_i[i] + 1$) | `git commit --allow-empty` on `T_i` |
| Lock acquire (`acq(l)`) | `git checkout T_i && git merge --no-ff L` |
| Lock release (`rel(l)`) | `git checkout L && git merge --ff-only T_i` |
| Read check ($VC^{\text{wr}}_x \le VC(e)$) | `git merge-base --is-ancestor W_x T_i` |
| Read update ($VC^{\text{rd}}_x \gets \max(VC^{\text{rd}}_x, VC(e))$) | `git checkout R_x && git merge T_i` |
| Write check ($\max(VC^{\text{wr}}_x, VC^{\text{rd}}_x) \le VC(e)$) | Octopus ancestry check: `W_x` and `R_x` must both be ancestors of `T_i` |
| Write update ($VC^{\text{wr}}_x \gets \max(VC^{\text{wr}}_x, VC(e))$) | `git checkout W_x && git merge --ff-only T_i` |

## Features

- **Interactive SVG Git DAG**: Always-visible swimlanes for all threads, locks, and location read/write branches, with live branch pointer badges and animated red conflict edges on data races.
- **Causal Past Inspector**: Click any commit node to highlight all of its ancestors in the DAG and inspect its SHA, parents, and Vector Clock.
- **Side-by-Side Vector Clocks & Git Command Log**: Watch the Vector Clocks table update in lockstep with the equivalent `git` commands and exit codes.
- **Built-in Presets**:
  1. Safe Lock-Synchronized Access
  2. Write–Read Data Race
  3. Concurrent Reads + Write Race (Octopus Check)
  4. Synced Concurrent Reads + Write
  5. Write–Write Data Race
  6. Empty Critical Sections (HB vs CP)
  7. Flag-Protected Access (CP)
  8. WCP vs CP (Kini, Mathur & Viswanathan)

## Usage

No build step or server is required — open `index.html` directly in any modern browser, or host it via GitLab Pages (configured in `.gitlab-ci.yml`).

## LLM Disclosure

This project's interactive visualizer (`index.html`), documentation (`README.md`), and GitLab CI configuration (`.gitlab-ci.yml`) were developed with the assistance of Large Language Models (LLMs), Gemini 4 Neon Low to be precise.

## License

See [LICENSE](LICENSE).

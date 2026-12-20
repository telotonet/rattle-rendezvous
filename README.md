# rattle-rendezvous

[![verify](https://github.com/telotonet/rattle-rendezvous/actions/workflows/verify.yml/badge.svg)](https://github.com/telotonet/rattle-rendezvous/actions/workflows/verify.yml)

Rendezvous hashing (highest random weight) for Rattle: given a key and a list of node ids, pick the node that owns the key. Its contracts are machine-checked. The choice is one of the nodes, it is the highest ranked node, it depends only on the set of nodes and not on their order, and removing a node that was not chosen does not change it.

This is an unofficial library, not affiliated with or endorsed by Anthropic. Rattle is a research preview; this crate was checked against upstream commit `3237c14`.

## API

```rust
pub fn choose(key: u64, nodes: &[u64]) -> Option<u64>      // key given as a 64-bit hash
pub fn choose_for(key: &[u8], nodes: &[u64]) -> Option<u64> // key hashed with FNV-1a
pub fn weight(key: u64, node: u64) -> u64                   // mix(key ^ mix(node))
pub fn mix(x: u64) -> u64                                   // SplitMix64
pub fn fnv1a(key: &[u8]) -> u64                             // 64-bit FNV-1a
```

```rust
let shard = choose_for(b"user:42", &[10, 11, 12, 13]);   // Some(..)
```

Each node's weight for a key is `mix(key ^ mix(node))`. The node with the highest weight wins, and a tie goes to the larger node id. `None` means that there are no nodes.

## What is proved

Every function is `#[total]`: it terminates and never panics. The build uses no axioms, no unproved modules and no foreign code.

The contracts, from `src/lib.rt` (`specs.*` is in `specs/Lib.antt`):

```rust
pub fn choose(key: u64, nodes: &[u64]) -> Option<u64>
    ensures exact { result ≡ specs.choose key nodes.now }
    ensures none { result ≡ None → nodes.now ≡ [] }
    ensures member { (n : ℕ) → result ≡ Some n → specs.Member nodes.now n }
    ensures highest {
        (n other : ℕ) → result ≡ Some n → specs.Member nodes.now other → specs.Outranks key n other
    }
```

`choose_for` has the same four clauses with `specs.fnv key.now` as the key. `fnv1a`, `mix` and `weight` each return exactly their spec (`specs.fnv`, `specs.mix`, `specs.weight`).

- **Member**: the result is one of the nodes, and it is `None` only for an empty list.
- **Deterministic**: the result is a function of the key and the list (`exact`), with no hidden state.
- **Highest**: `Outranks key a b` means that `a` has a higher weight than `b`, or the same weight and an id at least as large. The chosen node outranks every node in the list.

`proofs/Lib.antt` proves these lemmas about `specs.choose`, and so about what `choose` returns:

```antt
-- Order independence: lists with the same members (in any order, with any repeats) get the same choice.
pub choose_same_members : (k : ℕ) (xs ys : List ℕ)
    → ((n : ℕ) → Member xs n → Member ys n) → ((n : ℕ) → Member ys n → Member xs n)
    → specs.choose k xs ≡ specs.choose k ys

-- Minimal disruption: removing a node that was not chosen does not change the choice.
pub choose_remove_other : (k : ℕ) (xs : List ℕ) (n node : ℕ)
    → specs.choose k xs ≡ Some n → node ≢ n → specs.choose k (remove node xs) ≡ Some n

-- More generally, any sublist that still holds the chosen node keeps that choice.
pub choose_sublist : (k : ℕ) (xs ys : List ℕ) (n : ℕ)
    → ((m : ℕ) → Member ys m → Member xs m)
    → specs.choose k xs ≡ Some n → Member ys n → specs.choose k ys ≡ Some n
```

`specs.remove node xs` is the list without any copy of `node`. The ranking is a total order on node ids: `outranks_antisym` proves that two nodes that outrank each other are the same node. This is why the choice depends only on the set of nodes.

The tests are proved at build time too, since each `#[test]` is `#[total]`. They check the known SplitMix64 outputs `mix(0) = 0xe220a8397b1dcdaf` and `mix(1) = 0x910a2dec89025cc1`, FNV-1a of `"a"`, and concrete choices for reordered and shrunken node lists.

## What is not proved

- **Balance.** Nothing is proved about how evenly keys spread over nodes, or about the quality of the hash. Those are statistical properties of SplitMix64 and FNV-1a.
- **Weighted nodes.** Every node has the same capacity. There is no per-node weight factor.
- The minimal disruption lemmas are about the spec `specs.choose`. They apply to `choose` through its `exact` clause, but they are not themselves clauses of `choose`.

## Using it

Rattle has no package manager yet, so depend on this repository as a Bazel module. You need a checkout of [anthropics/rattle](https://github.com/anthropics/rattle) at commit `3237c14`.

```starlark
# MODULE.bazel
bazel_dep(name = "rattle")
local_path_override(module_name = "rattle", path = "/path/to/rattle/rattle")

bazel_dep(name = "rattle_rendezvous")
git_override(module_name = "rattle_rendezvous", remote = "https://github.com/telotonet/rattle-rendezvous.git", branch = "main")
```

```starlark
# BUILD.bazel
load("@rattle//bazel:rules.bzl", "rattle_library")

rattle_library(name = "mine", deps = ["@rattle//library/std", "@rattle_rendezvous//:rendezvous"])
```

To check every proof in this repository on its own:

```sh
bazel build --override_module=rattle=/path/to/rattle/rattle //:rendezvous
```

CI does the same on each push, using a community-built toolchain image (see `.github/workflows/verify.yml`).

## Layout

- `src/lib.rt`: code, contracts and tests
- `specs/Lib.antt`: the definitions that the contracts use
- `proofs/Invariants.antt`: loop invariants
- `proofs/Lib.antt`: lemmas (ranking, membership, order independence, minimal disruption) and the default tactic

## License

Apache-2.0, see [LICENSE](LICENSE).

---
layout: page
title: Vulnerabilities & advisories
permalink: /vulnerabilities/
description: Public Rust library bug reports, RustSec advisories, original reporters, and upstream fixes from the Reaper research project.
---

# Vulnerabilities & advisories

A Rust library can expose a safe interface while relying on unsafe code internally. I study what happens when the implementation breaks a promise its callers rely on, such as checking an array index or freeing memory exactly once. These are selected results from my work on Reaper with Yaokun Zhang.

## Published advisories

The links identify who reported each bug upstream and who submitted the advisory to RustSec. As of **6 December 2026**, RustSec and OSV list these ten findings under RustSec identifiers, with no associated CVE number. [OSV record for Caja](https://osv.dev/vulnerability/RUSTSEC-2026-0130)

### Reports I filed

| Rust package | Finding and outcome | Public record |
| --- | --- | --- |
| **caja** | Safe indexing could read or write beyond the container. The maintainer added bounds checks in **0.3.0**. | [My report](https://github.com/EmanuelGCC/Caja/issues/1) · [Yaokun's PR](https://github.com/rustsec/advisory-db/pull/2858) · [RUSTSEC-2026-0130](https://rustsec.org/advisories/RUSTSEC-2026-0130.html) |
| **emap** | Iterating over keys could release a value that the map still owned. The maintainer approved disclosure and later closed the issue. | [My report](https://github.com/yegor256/emap/issues/168) · [Yaokun's PR](https://github.com/rustsec/advisory-db/pull/2855) · [RUSTSEC-2026-0128](https://rustsec.org/advisories/RUSTSEC-2026-0128.html) |
| **auto_vec** | The iterator computed a pointer outside its allocation. RustSec published the finding. | [My report](https://github.com/lluvz/AutoVec/issues/1) · [Yaokun's PR](https://github.com/rustsec/advisory-db/pull/2860) · [RUSTSEC-2026-0133](https://rustsec.org/advisories/RUSTSEC-2026-0133.html) |
| **metacall** | The Rust bindings could dereference a null pointer or free the same value twice. The project acknowledged the ownership problems in its future and pointer types. | [My report](https://github.com/metacall/core/issues/618) · [Yaokun's PR](https://github.com/rustsec/advisory-db/pull/2857) · [RUSTSEC-2026-0139](https://rustsec.org/advisories/RUSTSEC-2026-0139.html) |
| **dyn-future** | Cleaning up an asynchronous task could create an invalid reference. The original maintainer acknowledged the problem. | [My report](https://github.com/rustsec/advisory-db/issues/2595) · [My advisory PR](https://github.com/rustsec/advisory-db/pull/2760) · [RUSTSEC-2026-0079](https://rustsec.org/advisories/RUSTSEC-2026-0079.html) |
| **scaly** | I reported four memory-safety problems in the crate's array and string operations. RustSec grouped them in one advisory. | [My report](https://github.com/rustsec/advisory-db/issues/2594) · [My advisory PR](https://github.com/rustsec/advisory-db/pull/2759) · [RUSTSEC-2026-0080](https://rustsec.org/advisories/RUSTSEC-2026-0080.html) |

### Reaper reports filed by Yaokun Zhang

Yaokun opened both the upstream reports and the advisory PRs for these findings from our research.

| Rust package | Finding and outcome | Public record |
| --- | --- | --- |
| **rustdx** | Byte parsing could read beyond a buffer. The maintainer confirmed the fix in **0.4.4**. | [Report](https://github.com/zjp-CN/rustdx/issues/38) · [Advisory PR](https://github.com/rustsec/advisory-db/pull/2862) · [RUSTSEC-2026-0123](https://rustsec.org/advisories/RUSTSEC-2026-0123.html) |
| **dahl-salso** | Inconsistent dimensions in a clustering object could lead to an out-of-bounds read. The maintainer confirmed the fix in **0.6.8**. | [Report](https://github.com/dbdahl/rust-dahl-salso/issues/1) · [Advisory PR](https://github.com/rustsec/advisory-db/pull/2864) · [RUSTSEC-2026-0129](https://rustsec.org/advisories/RUSTSEC-2026-0129.html) |
| **bitchomp** | Extracting an owned value could cause its memory to be freed twice. The maintainer approved disclosure. | [Report](https://github.com/KingPEPSALT/bitchomp/issues/5) · [Advisory PR](https://github.com/rustsec/advisory-db/pull/2856) · [RUSTSEC-2026-0131](https://rustsec.org/advisories/RUSTSEC-2026-0131.html) |
| **accessor** | An unsafe array constructor could miscalculate the number of bytes to map. The maintainer welcomed the report and RustSec published the advisory. | [Report](https://github.com/toku-sa-n/accessor/issues/49) · [Advisory PR](https://github.com/rustsec/advisory-db/pull/2865) · [RUSTSEC-2026-0127](https://rustsec.org/advisories/RUSTSEC-2026-0127.html) |

## Other bugs I reported

- **cfixed-string.** I reported an initialization problem in fixed-length strings. The maintainer identified **1.1.0** as the fixed release. [Issue and release confirmation](https://github.com/emoon/cfixed-string/issues/1)
- **trk-io.** I reported an out-of-bounds indexing problem in a sequence of arrays. The maintainer confirmed the issue and linked the fix. [Report and fix](https://github.com/imeka/trk-io/issues/24)
- **qcow2-rs.** A buffer conversion could give a vector ownership of memory borrowed from a slice. The maintainer fixed it in commit **57a11d4**. [Report and fix](https://github.com/ublk-org/qcow2-rs/issues/9)
- **ach.** Extracting the value from a one-shot container could cause it to be dropped twice. The maintainer confirmed the fix in **175753a**. [Report and fix](https://github.com/rise0chen/ach/issues/1)

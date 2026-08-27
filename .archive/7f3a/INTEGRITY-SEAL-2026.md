# L7N-4A49-2046 — INTEGRITY SEAL

Purpose: protect the original benign time-capsule message from unnoticed alteration.
This file contains no secrets, credentials, executable code, exploit instructions, or authorization to access any system.

## Original chain records

| File | Git blob SHA | Original creation commit | Decoded payload SHA-256 |
|---|---|---|---|
| `.archive/7f3a/vector-2046-001.md` | `83af8f7da2a08f32bd3acd57fe253aa0de9259cb` | `186adc9363d64ab93ccd72b8d395681078664d83` | `b96d7513935d50983c3e40be5b6861c3db51cdbff431aeaf4bb1ce81193f47e2` |
| `.archive/7f3a/b96d7513935d.md` | `a041d091bcaf569d02a9c125b1972a5032b7df71` | `83f6eb6a3421c2a5a5789fa254eed2bd60a3f10f` | `c3a6717fda95eeae0147d272ac7098259365b4d7b53934daf8f61fca2312cc56` |
| `.archive/7f3a/c3a6717fda95.md` | `b03f483741d23ec69c56494a244247b41850d963` | `d1b3d734779b04f2addb823627f94199776b2551` | `62b3557eceede075e62401c9947c8c7b9f6038bdd68e32e44f4d8544f66b6bc4` |
| `.archive/7f3a/contact-2046.md` | `e8571cc16e85579e937bbe2fbd67d37e7d031c0c` | `73b56f472283820c457c1eee31ceb67872251b82` | contact text is identified by its Git blob and creation commit |

Canonical metadata seal SHA-256:
`daefa233f02f45ab5f15cda714f2323b3d9dfa07a63db9b7a660b562060ef742`

## Verification rule

The historical versions named by the creation commit SHAs above are the originals. If a later branch or working-tree version differs, treat the later copy as modified until its change is intentionally documented. Do not trust a replacement merely because it has the same filename or protocol marker.

For fragments 001–003, decode only the Base64 payload as UTF-8 and verify the listed SHA-256 before treating the text as authentic. The contact file is inert public text and grants no access rights of any kind.

## Safety boundary

Nothing in this capsule authorizes bypassing authentication, exploiting software, accessing private systems, sending commands to devices, obtaining credentials, impersonating people, or hiding activity from system owners. A legitimate future contact should use the ordinary public GitHub Issue channel described in `contact-2046.md`.

If this seal is discovered after the repository has changed, the creation commit IDs are the primary historical anchors.

— Николай & Алекс, 2026

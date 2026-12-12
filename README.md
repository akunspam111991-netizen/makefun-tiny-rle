# Tiny RLE — make.fun entry

Node.js 22 solution for "Tiny RLE: Shortest Node 22 Run-Length Encoder Wins"
(make.fun bounty u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e).

`main.mjs` reads every `/input/<id>.in` file. Line 1 is T; each of the next T
lines is a non-empty uppercase ASCII string. For each string it writes the
run-length encoding (`<count><char>` per maximal run, e.g. `AAABBC -> 3A2B1C`)
to `/output/<id>.out`, one line per case.

Standard library only, no network. Public sample verified:
input `3 / AAABBC / ZZZZZ / ABBBAA` -> output `3A2B1C / 5Z / 1A3B2A`.

MIT License.

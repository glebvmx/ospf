# Proposed OSPF properties

**Open.** No AnTT proof or runtime result is available.

## First obligation

Successful decoding partitions the neighbor list into complete four-byte router IDs. A rejected Hello cannot change adjacency state.

Specify the valid inputs and error cases from the [design](DESIGN.md). Model the transition with explicit inputs and no hidden effects. Show a failing negative control by changing one premise or expected result. Keep the original statement and checker output alongside the exact source revision.

## Limits

Database convergence, authentication, multi-area behavior and OSPFv3 interoperability remain outside this obligation. A successful replay would be test evidence only. An AnTT result for a model would still require a correspondence argument for the implementation.

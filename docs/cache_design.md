# Cache Memory Design

> Design notes for a planned extension. This is not implemented in `src/` yet: the current processor is single-cycle.

## Direct Mapped Cache
- Index = address mod N
- Simple but conflict misses

## Set Associative
- 2-way, 4-way options
- Better hit rate
- LRU replacement

## Write Policies
- Write-through
- Write-back with dirty bit
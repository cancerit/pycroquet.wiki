Landing page for documentation that may be updated between releases.

## Input Formats

- [Guide Library Format](Guide-library-format)

## Output Formats

- [Count file](Count-file)
- [Statistics file](Statistics-file)

### Dual-only

- [Query class file](Query-class-file)

## Alignment process

Definitions:

- Query: experimental sequence, e.g. fastq reads
- Targets: designed target sequences, e.g. crispr guide library

High level flow:

1. The targets are reduced to a unique set for each element of a guide set (single, dual).
2. Each query is mapped vs the full set of targets as described [here](https://github.com/cancerit/pygas/wiki).
3. The best target hit (above defined minimum score) is used to identify the possible guide sets and classification.

### Single guide

In the case of single guide the best mapping is linked back to the guide details, in some cases multiple guides may be comparable (see [`unique_guide`](https://github.com/cancerit/pycroquet/wiki/Count-file)).  Unless these are exact replicas the mapping becomes a multi-hit, see [Read count fields](https://github.com/cancerit/pycroquet/wiki/Statistics-file#read-count-fields).

### Dual guide

--- in progress ---
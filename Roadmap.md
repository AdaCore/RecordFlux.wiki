# Proof-of-Concept

The specific requirements for a DSL required to specify and reason about communication protocols are not yet clear to us. To explore possible designs, we define an initial version of the DSL and build a PoC that generates SPARK code to dissect and generate packets. We validate it using [SL3P](https://github.com/jklmnn/sl3p) over Ethernet.

## Collect requirements

Requirements are defined [[here|Requirements]].

## Define RecordFlux DSL

Specification is [[here|Specification]].

We start with a first version of the DSL only describing PDU layout. For the syntax of the DSL we follow Ada as close as feasible.

## Create DSL parser

## Generate packet dissector SPARK code
# Proof-of-Concept

The specific requirements for a DSL required to specify and reason about communication protocols are not yet clear to us. To explore possible designs, we define an initial version of the DSL and build a PoC that generates SPARK code to dissect and generate packets. We validate it using [SL3P](https://github.com/jklmnn/sl3p) over Ethernet.

## Collect requirements

Requirements are defined [[here|Requirements]].

## Define RecordFlux DSL

Specification is [[here|Specification]].

We start with a first version of the DSL only describing PDU layout. For the syntax of the DSL we follow [Ada](http://www.ada-auth.org/standards/12rm/html/RM-TTL.html) as close as feasible. As main data type for PDUs a modification of [variant records](http://www.ada-auth.org/standards/12rm/html/RM-3-8-1.html) may be used. To capture dependencies between packet fields, we may use something like [type invariants](http://www.ada-auth.org/standards/12rm/html/RM-7-3-2.html).

## Create DSL parser

Develop test cases and a parse for the RecordFlux DSL. We start with a Python prototype using `pyparsing`.

## Create dissector code manually

Create Ada/SPARK code manually that dissects Ethernet and SL3P frames manually. The code should validate a sequence and provide preconditions, post conditions and accessor functions/procedures for field elements.

## Generate packet dissector SPARK code

Extend the DSL parser with a SPARK code generator that generates dissector code automatically.
# Background

Many times will build trusted components to securely implement protocols or validate the communication of legacy components. We have done this for the binary RIL protocol on Android and we plan that for [MQTT](http://mqtt.org/). Other potential applications are TLS, OPC-UA, SIP or the Signal Protocol.

So far, implementing protocols is manual work. Headers values are converted from bytes arrays to integers, lengths get checked and fields get converted to enumerations manually. Not only is this approach tedious and error prone, it also prevents us from proving protocol properties with reasonable effort.

# Requirements

We want to realize trusted protocol implementations in SPARK. The specification should be comprehensible for a human evaluator who is not an expert in any of the tools. Formal proofs may be done in Isabelle/HOL using the existing Why3/SPARK 2014 integration by Stefan Berghofer.

From the same protocol specification, we want to code that parses and validates protocol messages as well as generates valid protocol data units.

# Related Work

## Calculi

- [Dependent Types](https://en.wikipedia.org/wiki/Dependent_types)

- [Effect Systems](https://en.wikipedia.org/wiki/Effect_system)

- [Session Types](http://groups.inf.ed.ac.uk/abcd/) _are a type discipline for communication-centric programming, where programs can be checked to see if they conform to protocols._

- [Psi Calculi](https://www.it.uu.se/katalog/jesperb/psi.pdf) are an extension of the Pi calculus with a [formalization in Isabelle](https://www.it.uu.se/katalog/jesperb/psiFormal.pdf).

## Protocol dissection and generation

- Wireshark defines a generic way to analyze protocols using _dissector_ plugins in [C](https://www.wireshark.org/docs/wsdg_html_chunked/ChapterDissection.html) and [Lua](https://wiki.wireshark.org/Lua/Dissectors).

- [Scapy](http://www.secdev.org/projects/scapy/) is a Python package to define protocol dissectors and generators.

- [Suitcase](https://digidotcom.github.io/python-suitcase/latest/index.html) - similar to Scapy

## Verification

- The integration of SPARK and Isabelle/HOL is described [here](https://isabelle.in.tum.de/library/HOL/HOL-SPARK-Manual/document.pdf) and [here](https://frama-c.com/download/framaCDay/FCSD17/talk/09_Berghofer.pdf)

## Formal Reasoning and Verification

- Prolac
    - programming of entire logic of protocol, but no special purpose abstractions for protocol analysis
- LOTOS
    - based on temporal logic model
- TLA+
    - Temporal Logic of Actions 
    - Formal specification language for concurrent systems
    - Safety, liveness and desired invariants can be shown using model checking and proofs in a temporal logic
    - No connection to actual code
- Estelle
- StateChart
- Promela++ 
- SDL
- RTAG
- CFSM (Communicating Finite State Machines)
    - each process modeled as finite state machine
    - FIFO queues between machines used for communication
    - most common analysis: reachability analysis
- SCM (System of Communicating Machines)
    - allows simultaneous transitions
    - uses shared variables for communication
        - allows modelling of shared medium as single shared variable
    - programming language style syntax
    - allows easier visualization of protocol operations
- CSP (Communicating Sequential Processes)
    - programming language model combined with FSMs
- Event-B
    - Event-B is a formal method for system-level modelling and analysis. Key features of Event-B are the use of set theory as a modelling notation, the use of refinement to represent systems at different abstraction levels and the use of mathematical proof to verify consistency between refinement levels. (Source: [Event-B Website](http://www.event-b.org/)).

- P
    - [P is a language](https://github.com/p-org/p) for asynchronous event-driven programming. P allows the programmer to specify the system as a collection of interacting state machines, which communicate with each other using events. P unifies modeling and programming into one activity for the programmer. P has been used to implement and validate the USB device driver stack that ships with Microsoft Windows 8 and Windows Phone.

## Protocol Parsing

- Spicy ([Paper](https://dl.acm.org/citation.cfm?id=2991100), [Code](http://www.icir.org/hilti/))
    - framework for dissecting and assembling wire format data from high-level specifications
    - parser generator
    - unifies syntax and semantics inside scripting language (in contrast to binpac)
    - leverages HILTI (domain-specific abstract machine model with corresponding compiler toolchain)
- binpac ([Paper](https://dl.acm.org/citation.cfm?id=1177119), [Code](https://www.bro.org/sphinx/components/binpac/README.html))
    - declarative language and compiler
    - construction of robust and efficient semantic analyzers for network protocols
    - focus on parser generation
        - binpac compiler generates C++ parsers 
    - depends on user C++ code to steer parsing and track state
    - broad deployment base due to integration in Bro
- GAPA ([Paper](https://www.microsoft.com/en-us/research/publication/generic-application-level-protocol-analyzer-and-its-language/))
    - protocol parsing and traffic analysis
    - GAPAL (Protocol Specification Language)
        - based on (augmented) BNF
        - includes protocol syntax and analysis state and logic
    - analysis engine operating on network streams and traces
- PacketTypes ([Paper](https://dl.acm.org/citation.cfm?id=347563))
    - supports only binary packet formats
- DataScript
- PADS
- Zebu

## Related Tools and Projects

- [Haka](http://www.haka-security.org/)
    - open source security oriented language which allows to describe protocols and apply security policies on (live) captured traffic
- [Open Protocol Notation](https://blogs.technet.microsoft.com/messageanalyzer/2013/11/20/message-analyzer-protocol-parsers/)

- [Idris](https://www.idris-lang.org/) is a pure functional programming language with dependent types.

## Standardized Languages for Protocol Specification

- ASN.1
    - notation used for describing the data structures carried by messages exchanged between communicating parts
    - only deals with data that has semantics for the communicating applications
- ECN (Encoding Control Notation)
    - formal notation used to specify specialized encoding rules for ASN.1
    - defines the way auxiliary fields that are specific to the encoding are inserted
- MSC (Message Sequence Charts)
    - notation used for the description of typical or exceptional message exchanges between entities
    - provide a clear description of system traces in the form of message flows
- SDL
    - provides behaviour descriptions of individual communicating entities, but no direct description of communication between several entities
    - used in 802.11 standard
    - based on extended state model
    - no amenable to verification techniques
    - provides no intuition behind operation of protocol
- UML
    - well suited to the collection and analysis of requirements, but weak for specifying detailed protocol behaviour in an unambiguous way
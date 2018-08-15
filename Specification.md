# RecordFlux DSL

## Basic Types

### Integer Type

A integer type is used to represent numbers. It can be defined as a modular or range type.

#### Syntax

__type__ name __is__ (__mod__ 2**number | __mod__ number)

__type__ name __is__ __range__ number __..__ number

#### Static Semantics

The set of values of a modular type consists of the values from 0 to one less than the modulus. The set of values of a range type consists of all numbers from the lower bound to the upper bound.

#### Example

```
type U48 is mod 2**48;
type Length is range 1 .. 2_000;
```

### Enumeration Type

A enumeration type represents a value out of a list of possible values.

#### Syntax

__type__ name __is__ __(__ enumeration_literals __)__

__for__ name __use__ __(__ enumeration_literal_values __)__

#### Static Semantics

The set of values of an enumeration type consists of the list of declared enumeration literals. Each enumeration literal has a distinct value. If no explicit value is given, the first literal is zero, and the value of each subsequent literal is incremented by one.

#### Example

```
type Packet_Type is (Msg_Error, Msg_Data);
for Packet_Type use (Msg_Error => 1, Msg_Data => 2);
```

## Record Type

A record type is a collection components. A type invariant allows to apply additional restrictions or define dependencies between components.

#### Syntax

__type__ name __is__ [__abstract__] __record__ components __end record__ [__with Type_Invariant =>__ expression]

#### Static Semantics

A record specifies the PDU format of a protocol. Each component corresponds to one field in a message.

#### Example

```
type PDU is abstract
   record
      Destination : U48;
      Source : U48;
      EtherType : U16;
      Payload : Payload_Type;
   end record
      with Type_Invariant => Payload'Length >= 46 and Payload'Length <= 1500;
```

## Type Derivation

A new type can be derived from an abstract record. This can be used to add an expression to the type invariant.

#### Syntax

__type__ name __is new__ refined_type_name [__with Type_Invariant =>__ expression]

#### Static Semantics

Only abstract records can be the parent of a derived type. The given type invariant is linked to the parent´s type invariant by a logical conjunction.

#### Example

```
type IEEE_802_3 is new PDU
   with Type_Invariant => EtherType <= 1500 and Payload'Length = EtherType;
```

## Type Refinement

A generic type in a record can be refined by a concrete type.

#### Syntax

__type__ name __is new__ refined_type_name __(__ generic_type_name __=>__ concrete_type_name __)__ [__with Type_Invariant =>__ expression]

#### Static Semantics

The relation between two protocols is defined by a type refinement. Usually it describes under which conditions a protocol can be expected inside of a payload field.

#### Example

```
type IP_In_Ethernet is new Ethernet.PDU (Payload_Type => IP.PDU);
```

## Package

A package is a collection of types.

#### Syntax

__package__ name __is__ body __end__ name

#### Static Semantics

A package is used to structure the specification. Usually only one protocol is specified in one package.

#### Example

```
package Ethernet is

   type U16 is mod 2**16;
   type U48 is mod 2**48;

   type PDU is abstract
      record
         Destination : U48;
         Source : U48;
         EtherType : U16;
         Payload : Payload_Type;
      end record
         with Type_Invariant => Payload'Length >= 46 and Payload'Length <= 1500;

   type IEEE_802_3 is new PDU
      with Type_Invariant => EtherType <= 1500 and Payload'Length = EtherType;

   type Version_2 is new PDU
      with Type_Invariant => EtherType >= 1536;

end Ethernet;
```

## Context Clause

The context clause is used to specify the relation to other packages and consists of a list of with clauses.

#### Syntax

__with__ package_name

#### Static Semantics

For each package referenced in the file, a corresponding with clause has to be added.

#### Example

```
with IP;
```

## File

A RecordFlux specification file can be recognized by the file extension `.rflx`. Each specification file has to contain a package with a name which corresponds to the file name.

#### Example

```
simple_ethernet.rflx
```

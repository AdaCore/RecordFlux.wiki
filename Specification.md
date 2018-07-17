# RecordFlux DSL

## Basic Types

### Enumeration Type

A enumeration type represents a value out of a list of possible values.

_Example_

```
type Packet_Type is (Msg_Error, Msg_Data);
```

### Integer Type

A integer type is used to represent numbers. It can be defined as a range or modular type.

_Example_

```
type Length is range 1 .. 2_000;
type U48 is mod 2**48;
```

## Record Type

A record type is a collection of types (components) and is used to specify the PDU format.

_Example_

```
type PDU is
   record
      Destination : U48;
      Source      : U48;
      EtherType   : U16;
      Payload     : Payload_Type;
   end record;
```

## Type Invariant

A type invariant allows to apply additional restrictions to a type. For record types it also allows for defining dependencies between components of a record.

_Example_

```
type PDU is
   record
      Destination : U48;
      Source      : U48;
      EtherType   : U16;
      Payload     : Payload_Type;
   end record
      with Type_Invariant =>
         Payload'Length >= 46 and
         Payload'Length <= 1500 and
         (EtherType <= 1500 or EtherType >= 1536);
```

## Type Derivation

A type can be derived from an abstract record. This can be used to add an expression to the type invariant.

_Example_

```
type Ethernet_Version_2 is new PDU_Base
   with Type_Invariant => EtherType >= 1536;
```

## Type Refinement

A generic type (like `Payload_Type`) in a record can be refined by a concrete type.

_Example_

```
type Ethernet_Version_2 is new PDU_Base (Payload_Type => PDU_Version_2);
```

## Package

A package is a collection of types.

_Example_

```
package Simple_Ethernet is

   type U48 is mod 2**48;

   type PDU is
      record
         Destination : U48;
         Source : U48;
         EtherType : U16;
         Payload : Payload_Type;
      end record
         with Type_Invariant =>
            Payload'Length >= 46 and
            Payload'Length <= 1500 and
            (EtherType <= 1500 or EtherType >= 1536);

end Simple_Ethernet;
```

## File

A RecordFlux specification file can be recognized by the file extension `.rflx`. Each specification file has to contain a package with a name which corresponds to the file name.

_Example_

```
simple_ethernet.rflx
```

# RecordFlux DSL

## Basic Types

### Integer Type

A integer type is used to represent numbers. It can be defined as a modular or range type.

_Syntax_

__type__ name __is__ (__mod__ 2**number | __mod__ number)

__type__ name __is__ __range__ number __..__ number

_Example_

```
type U48 is mod 2**48;
type Length is range 1 .. 2_000;
```

### Enumeration Type

A enumeration type represents a value out of a list of possible values.

_Syntax_

__type__ name __is__ __(__ comma_separated_names __)__

_Example_

```
type Packet_Type is (Msg_Error, Msg_Data);
```

## Record Type

A record type is a collection components. It is used to specify the PDU format. A type invariant allows to apply additional restrictions or define dependencies between components.

_Syntax_

__type__ name __is__ [__abstract__] __record__ components __end record__ [__with Type_Invariant =>__ expression]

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

A new type can be derived from an abstract record. This can be used to add an expression to the type invariant.

_Syntax_

__type__ name __is new__ refined_type_name [__with Type_Invariant =>__ expression]

_Example_

```
type Ethernet_Version_2 is new PDU_Base
   with Type_Invariant => EtherType >= 1536;
```

## Type Refinement

A generic type in a record can be refined by a concrete type.

_Syntax_

__type__ name __is new__ refined_type_name __(__ generic_type_name __=>__ concrete_type_name __)__ [__with Type_Invariant =>__ expression]

_Example_

```
type Ethernet_Version_2 is new PDU_Base (Payload_Type => PDU_Version_2);
```

## Package

A package is a collection of types.

_Syntax_

__package__ name __is__ body __end__ name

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

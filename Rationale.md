# Dependent types

Messages in real-world communication protocols usually cannot be expressed using static types. Beyond variable-length arrays, fields often get enabled by flags contained in the same message or the message layout changes based on some field. To model that, union types are typically used in languages like C:

```C
#include <stdio.h>                                                                                                                             
#include <stdint.h>

enum { MSG_ERR = 0, MSG_DATA = 1 };

struct Message
{
    uint8_t kind;
    union
    {
        uint32_t error;
        struct
        {
            uint16_t key;
            uint16_t value;
        } payload;
    } data;
};

int main()
{
    struct Message msg = { .type = MSG_DATA, .data.payload.key = 0xdead, .data.payload.value = 0xbeef };
    printf ("error: %x\n", msg.data.error);
}
```

The obvious issue with unions is that the field determining the type of the packet is not related to the union element chosen by the programmer. Hence, it is easily possible to use the wrong interpretation and thus work with an invalid message as in the example above.

Another problem is the lack of semantics in the above type definition. What the `kind` field means and what happens if undefined values are found in that field is unclear. To express this relation between fields and type variants we need dependent types.

The above example can be expressed as follows in the RecordFlux DSL which reuses the concept of [variant records](http://www.ada-auth.org/standards/12rm/html/RM-3-8.html) (and in fact many other concepts) of the Ada language:

```Ada
package Example is                                                                                                                                                                             

   type Unsigned_Int16 is mod 2**16;
   type Unsigned_Int32 is mod 2**32;

   type Packet_Kind is (Msg_Error, Msg_Data);
   for Packet_Kind use (Msg_Error => 1, Msg_Data => 2);

   type Example is
      record
         Kind : Packet_Kind;
         case Kind is
            when Msg_Error =>
               Error : Unsigned_Int32;
            when Msg_Data =>
               Key   : Unsigned_Int16;
               Value : Unsigned_Int16;
         end case;
      end record;

end Example;

```

The layout of the message is determined by the value of its _Kind_ component. This correlates the type field with the record layout and allows for automatic detection of invalid types and malformed messages.

The above concept is insufficient in cases where the message layout is not determined by some dedicated type field. The example above could be changed, such that the message type is derived from the first 8 bits of the message, e.g. if those first bits are 0 the remaining message has an _Error_ field and a _Key_/_Value_ pair otherwise. If these 8 bits are part of the _Error_ field as well as the _Key_ field, we do not have a field to determine the message type from.

To model those cases we introduced _abstract_ record components as seen in the example below. Those components are *not* part of the record and are only usable as discriminants for variant record components. That means, especially, that they take up no space in the record, i.e. that the component _Error_ as well as _Key_ start at position 0 of the record.

```Ada
package Example is                                                                                                                                                                             

   type Unsigned_Int8  is mod 2** 8;
   type Unsigned_Int16 is mod 2**16;
   type Unsigned_Int32 is mod 2**32;

   type Example is
      record
         
         Kind : Unsigned_Int8 is abstract;
         case Kind is
            when 0 =>
               Error : Unsigned_Int32;
            when 1..255 =>
               Key   : Unsigned_Int16;
               Value : Unsigned_Int16;
         end case;
      end record;

end Example;
```

The _abstract_ record component construct has the benefit that discriminants can be represented rather naturally (i.e. similar to existing prose specifications). On the other hand, it breaks the existing semantics of records that all record components except discriminants take up space in the record. This may confuse the user of the language.

We considered other options for representing non-exclusive discriminants:

## Special section

In a special section of the variant case statement, the discriminant could be specified. This would make the special properties of that field clear to the reader of the specification.

```Ada
...
   type Example is
      record

         discriminant
            Kind : Unsigned_Int8;
         case Kind is
            when 0 =>
               Error : Unsigned_Int32;
            when 1..255 =>
               Key   : Unsigned_Int16;
               Value : Unsigned_Int16;
         end case;
      end record;
...
end Example;
```

## Standard Ada discriminants

This option is syntactically identical to Ada's variant records. However, it requires a representation clause for the _Kind_ discriminant that overlaps _Kind_ with _Error_/_Key_ (which would be an error in Ada).

It would also require dedicated type definitions for nested variant records. While this is no different in Ada, it seems beneficial for a specification language to support nested case statements with multiple discriminants in a single type definition.

```Ada
...
   type Example (Kind : Unsigned_Int8) is
      record
         case Kind is
            when 0 =>
               Error : Unsigned_Int32;
            when 1..255 =>
               Key   : Unsigned_Int16;
               Value : Unsigned_Int16;
         end case;
      end record;
...
end Example;
```
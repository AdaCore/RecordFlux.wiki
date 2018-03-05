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
# Dissector Code Generation

## Evaluation of Logical Expressions

Logical operators (and, or, xor) are on the same precedence level in Ada. "For a sequence of operators of the same precedence level, the operators are associated with their operands
in textual order from left to right. Parentheses can be used to impose specific associations." (Ada RM 2012)

## Precondition Generation

For each component in a record type a validation and an accessor function is generated. The preconditions of these functions are derived from the type invariant of the record in the following way:
- iterate over the components of the record 
- for each component determine, if the type invariant refers to any previous component or the current component
    - if this is not the case, continue with the next component
    - if it refers to any previous or the current component, replace all relations containing unknown components with _True_ and simplify the expression
    - if it refers to the length of the current component, replace these relations with relations to the buffer length by adding the offset of the current component
        - add the resulting expression as body of the validation function and as precondition of the accessor function
    - if it refers to the current component, replace all relations which are refering to the the current component with _True_ and simplify the expression
        - add the resulting expression as precondition of the validation function
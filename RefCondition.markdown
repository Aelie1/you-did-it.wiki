# Condition reference

Conditions are used in state actions to trigger a result, skip it or trigger an other one.

A condition is an `array` of `string` following an operand/operator/operand pattern.

You can use arrays to nest conditions as you would do in logic with parenthesis to give them priorities.

## or

Do a logic `or` operation on preceding and following operands. Unlike in logical arithmetic there is no weight associated to the operator. Use arrays to set priorities for operands.

## and

Do a logic `and` operation on preceding and following operands. Unlike in logical arithmetic there is no weight associated to the operator. Use arrays to set priorities for operands.

## in

`in` or `is in` checks if the first operand which is an item code is in the second operand. This second operand can be an inventory location code or the string "item" to check presence in available items.

`not in` or `is not in` checks for the absence.

## is

`is` checks if the variable named by the first operand as string is equals to the value given in the second operand.

`is not` checks for unequality.

## of

`of` or `times out of` is a random check. Both operands are number and the operation is statisticaly true operand1 times out of operand2.
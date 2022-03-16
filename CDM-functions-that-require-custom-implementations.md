# Iterate two lists in parallel

## VectorOperation

Generates a result vector by applying the supplied arithmetic operation to each element of the supplied left and right vectors in turn.  i.e. result[n] = left[n] <op> right[n], where <op> is the arithmetic operation defined by ArithmeticOperationEnum.

// Requires DSL get-item(index)

```
func VectorOperation:
    inputs:
        arithmeticOp ArithmeticOperationEnum (1..1)
        left number (0..*)
        right number (0..*)
    output:
        result number (0..*)
```

## VectorGrowthOperation

Generates a result vector by starting with the supplied base value (typically 1), and then multiplying it in turn by each growth factor, which is typically a number just above 1. For instance, a growth factor of 1.1 represents a 10% increase, and 0.9 a 10% decrease. The results will show the successive results of applying the successive growth factors, with the first value of the list being the supplied baseValue, and final value of the results list being the product of all of the supplied values.  i.e. result[1] = baseValue * factor[1], result[n] = result[n-1] * factor[n]. The resulting list will have the one more element than the supplied list of factors.

// Requires DSL get-item(index)

```
func VectorGrowthOperation:
    inputs:
        baseValue number (1..1)
        factor number (0..*)
    output:
        result number (0..*)
```

# Remove list item by index / prev item / next item

## PopOffDateList

// Requires DSL remove-item(index)

```
func PopOffDateList:
    inputs:
        dates date (0..*)
    output:
        newList date (0..*)
```

# Attribute metadata (scheme, key, reference)

## UpdateAmountForEachQuantity

```
func UpdateAmountForEachQuantity: <"Updates all quantities on each price quantity with the new amount.">
    inputs:
        priceQuantity PriceQuantity (0..*) <"List of price quantities to update.">
        amount number (1..1) <"The new amount.">
    output:
        updatedPriceQuantity PriceQuantity (0..*) <"List of price quantities with all quantity amounts updated.">
```

## UpdateAmountForEachMatchingQuantity

```
func UpdateAmountForEachMatchingQuantity: <"Updates any quantity from the list of new quantities if the unit of amount matches.">
    inputs:
        priceQuantity PriceQuantity (1..*) <"List of price quantities to update.">
        change PriceQuantity (1..*)
        direction QuantityChangeDirectionEnum (1..1)
    output:
        updatedPriceQuantity PriceQuantity (1..*) <"List of price quantities with quantity amounts updated.">

    condition: direction <> QuantityChangeDirectionEnum -> Increase
```

// Require DSL changes to prevent overwriting of reference metadata  (not supported in DSL)
		
## FpmlIrd8

// Access to reference metadata (not supported in DSL)

```
func FpmlIrd8: <"FpML validation rule ird-8 - If the same party is specified as the payer and receiver, then different accounts must be specified.">
    inputs:
        tradableProduct TradableProduct (1..1)
        accounts Account (0..*)
    output:
        success boolean (1..1) <"Validation result">
```

# Decimal Rounding

## RoundToNearest

```
func RoundToNearest:
    inputs:
        value number (1..1)
        nearest number (1..1)
        roundingMode RoundingModeEnum (1..1)
    output:
        roundedValue number (1..1)
    
    condition: nearest > 0
```

## RoundToPrecision

```
func RoundToPrecision: <"Round a rate to the supplied precision, using the supplied rounding direction">
    inputs:
        value number (1..1) <"The original (unrounded) number.">
        precision int (1..1) <"The number of decimal digits of precision.">
        roundingMode RoundingDirectionEnum (1..1) <"The method of rounding (up/down/nearest).">
    output:
        roundedValue number (1..1) <"The value to the desired precision">

    condition: precision >= 0
```

# Date

## Now

```
func Now: <"Current date time.">
    output: now zonedDateTime (1..1)
```

## Today

```
func Today: <"Current date.">
    output: today date (1..1)
```

## AddDays

## CalculationPeriodRange

## DateDifference

## LeapYearDateDifference

## DayOfWeek

## CalculationPeriod

## CalculationPeriods


# Provide external data

// Data providers (external data)

## BusinessCenterHolidays

## IndexValueObservation

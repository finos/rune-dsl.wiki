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

# Access list items by index / prev item / next item

## SelectScheduleStep

// Requires DSL get-item(index)

```
func SelectScheduleStep:
    inputs:
        steps Step (0..*)
        stepNo int (1..1)
    output:
        step Step (0..1)
```

## SelectNonNegativeScheduleStep

// Requires DSL get-item(index)

```
func SelectNonNegativeScheduleStep: 
    inputs:
        schedule NonNegativeStepSchedule (1..1)
        stepNo int (1..1)
    output:
        step NonNegativeStep (0..1)
```

# Remove list item

## PopOffDateList

// Requires DSL remove-item(index)

# Attribute metadata (scheme, key, reference)

		// Require DSL changes to prevent overwriting of reference metadata  (not supported in DSL)
//		bind(UpdateAmountForEachQuantity.class).to(bindUpdateAmountForEachQuantity());
		bind(UpdateAmountForEachMatchingQuantity.class).to(bindUpdateAmountForEachMatchingQuantity());
		
## FpmlIrd8

// Access to reference metadata (not supported in DSL)

# Decimal Rounding

// Rounding (not supported in DSL)
bind(RoundToNearest.class).to(bindRoundToNearest());
bind(RoundToPrecision.class).to(bindRoundToPrecision());

# Date

		// Date functions (not supported in DSL)
		bind(Now.class).to(bindNow());
		bind(Today.class).to(bindToday());
		bind(AddDays.class).to(bindAddDays());
		bind(CalculationPeriodRange.class).to(bindCalculationPeriodRange());
		bind(DateDifference.class).to(bindDateDifference());
		bind(LeapYearDateDifference.class).to(bindLeapYearDateDiff());
		bind(DayOfWeek.class).to(bindDayOfWeek());
		bind(CalculationPeriod.class).to(bindCalculationPeriod());
		bind(CalculationPeriods.class).to (bindCalculationPeriods());

# Provide external data

// Data providers (external data)
bind(BusinessCenterHolidays.class).to(bindBusinessCenterHolidays()).asEagerSingleton();
bind(IndexValueObservation.class).to(bindIndexValueObservation()).asEagerSingleton();
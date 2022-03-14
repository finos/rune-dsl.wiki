# Iterate two lists in parallel

## VectorOperation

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

// Requires DSL get-item(index)

# Access list items by index / prev item / next item

## SelectScheduleStep

// Requires DSL get-item(index)

## SelectNonNegativeScheduleStep

// Requires DSL get-item(index)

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
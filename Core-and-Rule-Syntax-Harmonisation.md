# Introduction

The Core syntax contains functionality for specifying models (e.g., types, attributes etc), expressions, and functions.  The Core syntax is used in both the CDM and DRR models.

The Rule syntax contains functionality for specifying reports, and reporting rules.  The Rule syntax is used only in the DRR model.

Although each syntax has a separate purpose, there is an amount of overlap where the same functionality has been implemented in both syntaxes with different keywords and different underlying code.  The differing syntax can be confusing for users, and different underlying code is inefficient to support and maintain.  

The functionality that is duplicated in the Rule syntax is mostly used in expressions for extracting and filtering data required for creating reports.  This functionality will be moved to the Core syntax and removed from the Rule syntax so there is only one syntax for writing expressions. 

The Rule syntax has some useful features that not currently supported in the Core.  This proposal also recommends changes to migrate the any useful Rule syntax when it is migrated to the Core syntax, while removing any limitations.  The benefits and limitations of the Rule syntax are summarised in the next section.
 
# Rule Syntax

## Limitations

### Single Input Parameter

The Rule syntax has a limitation that a rule can only have one input parameter.  

### Single Item Processing

The Rule syntax has a limitation that a rule input parameter must have single cardinality, therefore no aggregate functions can be written.

### Inefficient Type and Cardinality Validation

The Rule syntax does not allow the rule input or output parameters to have their type or cardinality specified.  Although this makes for concise syntax, means that the logic cannot be validated without also analysing adjacent rules.  Also, if syntax errors are present in any of the rules, then it is much harder to report accurate validation messages.

## Benefits

### Concise Syntax

The Rule syntax has concise syntax for calling rules where the parameter does not need to be specified.

If TradeForEvent was implemented as a rule:

`extract TradeForEvent`

If TradeForEvent was implemented as a func:

`extract TradeForEvent( ReportableEvent ) `
 
### List Keywords – `extract` and `filter when` 

The Rule keywords `extract` and `filter when` are equivalent to the Rosetta keywords `map` and `filter`.  Users have generally expressed a preference for `extract` over `map`, and somewhat neutral on `filter when` over `filter`.

### Concatenate operations with `then` keyword

The Rule syntax supports the ability to chain together operations using the `then` keyword.  This allows users to break larger operations into a set of smaller steps which can help with readability.

```
extract TradeForEvent( ReportableEvent )
    then extract Trade -> executionDetails -> executionVenue -> entityId
```
 
# Syntax Proposal

This section details the proposed changes to the Core and Rule syntax.

## Adopt List Keyword – `extract`

The Core syntax will adopt the preferred keyword for processing list items, e.g. `extract` replacing `map`.

The following syntax and examples show expressions that contain a default list parameter, `item`.  There are further examples in the Appendix that use a named list parameter.  

###  Syntax

#### Before

```
set outputList:
    inputList
        map [<Expression to modify item>]
        filter [<Boolean expression to filter item>]
```

#### After

```
set outputList:
    inputList
        extract [<Expression to modify item>]
        filter when [<Boolean expression to filter item>]
```

### Example

#### Before

```
func ExtractPriceType: 
    inputs:
        prices Price (0..*)
    output:
        priceTypeEnums PriceTypeEnum (0..*)

    set priceTypeEnums:
        prices 
            map [ item -> priceType ]
            filter [ item = PriceTypeEnum->AssetPrice ]
```

#### After

```
func ExtractPriceType: 
    inputs:
        prices Price (0..*)
    output:
        priceTypeEnums PriceTypeEnum (0..*)

    set priceTypeEnums:
        prices 
            extract [ item -> priceType ]
            filter [ item = PriceTypeEnum->AssetPrice ]
```
 
## Implement CodeLens feature to overlay type and cardinality in Rosetta UI

The DSL underlying technology and Rosetta application infrastructure both support CodeLens, which allows for information to be displayed over the code to assist the user.

In the example below, the type and cardinality information has been inferred and overlayed in grey text.  Note that is a UI feature.

Written code:
```
prices
    extract [ item -> priceType ]
    filter [ item = PriceTypeEnum->AssetPrice ]
```

CodeLens information overlayed in grey text over the written code:

![image](https://user-images.githubusercontent.com/39260692/188462307-afb81713-2851-472b-9237-08241319f4f0.png)

This feature would require further analysis to determine feasibility and effort to implement.
 
## Adopt feature to concatenate operations

The Core syntax will adopt the feature to concatenate operations.

### Example

#### Before

Rule syntax:

```
extract TradeForEvent( ReportableEvent ) 
then extract Trade -> tradableProduct -> product
then extract InterestRateLeg1( Product )
then extract InterestRatePayout -> rateSpecification -> floatingRate -> initialRate
then filter when Price -> priceExpression -> spreadType = SpreadTypeEnum -> Spread
then extract Price -> amount
```

Core syntax (as an inline expression)

```
InterestRateLeg1( TradeForEvent( reportableEvent ) -> tradeableProduct -> product ) 
    -> rateSpecification -> floatingRate -> initialRate
        filter [ item -> priceExpression -> spreadType = SpreadTypeEnum -> Spread ]
        map [ item -> amount ]
```

Core syntax (as a function)

```
alias trade: TradeForEvent( reportableEvent )
alias product: trade -> tradeableProduct -> product
alias interestRateLeg1: InterestRateLeg1( product )
set result: 
    interestRateLeg1 -> rateSpecification -> floatingRate -> initialRate
        filter [ item -> priceExpression -> spreadType = SpreadTypeEnum -> Spread ]
        map [ item -> amount ]
```

#### After

Note that:
- Single cardinality expressions can be concatenated with the `extract` keyword, no need for `then`
- Multiple cardinality expression concatenation is already supported in Core syntax (no changes required).  The `extract` step will process the list items one-by-one.  See next section for processing as a list.

Written code:

```
extract [ TradeForEvent( item ) ]
extract [ item -> tradableProduct -> product ]
extract [ InterestRateLeg1( item) ]
extract [ item -> rateSpecification -> floatingRate -> initialRate ]
filter  [ item -> priceExpression -> spreadType = SpreadTypeEnum -> Spread ]
extract [ item -> amount ]
```

With CodeLens:

![image](https://user-images.githubusercontent.com/39260692/188479893-2441ad6b-c4d1-48de-9ff9-2f43a7493e0d.png)

## Adopt feature to concatenate operations (part 2)

The Core syntax will adopt the feature to concatenate operations where the previous step returns a list that must be processed as a list.

### Example

#### Before

Rule syntax - the current rule expression concatenation syntax does not support processing as a list, therefore the `extract` of the initialRate attribute (e.g. a list of Price) cannot be separated from the function call.

```
extract FloatingRateSpread( InterestRatePayout -> rateSpecification -> floatingRate -> FloatingRateSpread )
```
```
func FloatingRateSpread:
   inputs: prices Price (0..*)
   output: spread number (0..1)
```

#### After

The proposed concatenation syntax supports processing as a list using the `extract all` syntax.

Written code:
```
extract     [ item -> rateSpecification -> floatingRate ]
extract all [ FloatingRateSpread( item ) ]
```

With CodeLens:

![image](https://user-images.githubusercontent.com/39260692/188488935-0e0b0cf3-4bbf-45c6-a6e3-9a111534fc4f.png)

      










Then processes lists as lists

TradeForEvent( reportableEvent ) 
    then [ item Trade -> tradableProduct -> product ]
    then [ InterestRateLeg1( item Product ) ]
    then [ item InterestRatePayout -> rateSpecification -> floatingRate -> initialRate ]
    filter when [ item Price -> priceExpression -> spreadType = SpreadTypeEnum -> Spread ]
    extract [ item Price -> amount ]


Then processes lists as single items


TradeForEvent( reportableEvent ) 
    then [ item Trade -> tradableProduct -> product ]
    then [ InterestRateLeg1( item Product ) ]
    then [ item InterestRatePayout -> rateSpecification -> floatingRate -> initialRate ]
    then-all CallPricesFunc( item )

TradeForEvent( reportableEvent ) 
    then [ item Trade -> tradableProduct -> product ]
    then [ InterestRateLeg1( item Product ) ]
    then [ item InterestRatePayout -> rateSpecification -> floatingRate -> initialRate ]
    then filter when [ item Price -> priceExpression -> spreadType = Spread ]
    then [ item Price -> amount ]





extract TradeForEvent( reportableEvent ) 
    then extract [ item -> tradableProduct -> product ]
    then extract [ InterestRateLeg1( item ) ]
    then extract [ item -> rateSpecification -> floatingRate -> initialRate ]
    filter when [ item -> priceExpression -> spreadType = SpreadTypeEnum -> Spread ]
    extract [ item -> amount ]




TradeForEvent( reportableEvent ) 
    map [ item -> tradableProduct -> product ]
    map [ InterestRateLeg1( item ) ]
    map [ item -> rateSpecification -> floatingRate -> initialRate ]
    filter [ item -> priceExpression -> spreadType = Spread ]
    map [ item -> amount ]




extract ReportableEvent TradeForEvent( item ) 
    extract Trade              [ item -> tradableProduct -> product ]
    extract Product            [ InterestRateLeg1( item) ]
    extract InterestRatePayout [ item -> rateSpecification -> floatingRate -> initialRate ]
    filter  Price              [ item -> priceExpression -> spreadType = Spread ]
    extract Price              [ item -> amount ]

extract ReportableEvent TradeForEvent( item ) 
    extract Trade              [ item -> tradableProduct -> product ]
    extract Product            [ InterestRateLeg1( item ) ]
    extract InterestRatePayout [ item -> rateSpecification -> floatingRate -> initialRate ]
    extract all Price (0..*)   [ CallPricesFunc( item ) ]



Implicit inputs

extract ReportableEvent TradeForEvent 
    extract Trade              [ item -> tradableProduct -> product ]
    extract Product            [ InterestRateLeg1 ]
    extract InterestRatePayout [ item -> rateSpecification -> floatingRate -> initialRate ]
    filter  Price              [ item -> priceExpression -> spreadType = Spread ]
    extract Price              [ item -> amount ]

extract ReportableEvent TradeForEvent
    extract Trade              [ item -> tradableProduct -> product ]
    extract Product            [ InterestRateLeg1 ]
    extract InterestRatePayout [ item -> rateSpecification -> floatingRate -> initialRate ]
    extract all Price (0..*)   [ CallPricesFunc ]
  
Reporting rules allow multiple inputs parameters / multiple cardinality
Add a mandatory inputs and output declaration in the Reporting Rule syntax.  This has a few advantages:
•	Multiple inputs can be specified (currently only one allowed)
•	Input parameters can have multiple cardinality (currently only single cardinality allowed)
•	The rule expression can be validated against the declared input and output type/cardinality rather than analysing the surrounding rules.

Example
Before

reporting rule FloatingRateSpread
    [regulatoryReference ESMA EMIR Refit table "2h" dataElement "87"]
    extract ReportableEvent -> reportableTrade -> trade
        then extract Trade -> tradableProduct -> product
        then extract InterestRateLeg1( Product )
        then extract InterestRatePayout -> rateSpecification -> floatingRate -> initialRate
            then filter when Price -> priceExpression -> spreadType = Spread
            then extract Price -> amount
    as "9.999 Floating rate spread of leg 1"

After

reporting rule FloatingRateSpread:
    [regulatoryReference ESMA EMIR Refit table "2h" dataElement "87"]
    inputs: 
        reportableEvent ReportableEvent (1..1)
        spreadType SpreadTypeEnum (1..1)
    output: spread number (1..1)
    set spread:
      extract ReportableEvent TradeForEvent 
      extract Trade              [ item -> tradableProduct -> product ]
      extract Product            [ InterestRateLeg1 ]
      extract InterestRatePayout [ item -> rateSpecification -> floatingRate -> initialRate ]
      filter  Price              [ item -> priceExpression -> spreadType = Spread ]
      extract Price              [ item -> amount ]
      only-element
    as "9.999 Floating rate spread of leg 1"


reporting rule FloatingRateSpread:
    [regulatoryReference ESMA EMIR Refit table "2h" dataElement "87"]
    // for single input, specifying inputs is not required
    extract ReportableEvent TradeForEvent 
    extract Trade              [ item -> tradableProduct -> product ]
    extract Product            [ InterestRateLeg1 ]
    extract InterestRatePayout [ item -> rateSpecification -> floatingRate -> initialRate ]
    filter  Price              [ item -> priceExpression -> spreadType = spreadType ]
    extract Price              [ item -> amount ]
    only-element Price
    as "9.999 Floating rate spread of leg 1"

reporting rule FloatingRateSpread:
    [regulatoryReference ESMA EMIR Refit table "2h" dataElement "87"]
    // for single input, specifying inputs is not required
    TradeForEvent
            extract [ item -> tradableProduct -> product ]
            extract [ InterestRateLeg1( item ) ]
            extract item -> rateSpecification -> floatingRate -> initialRate
            filter when [ item -> priceExpression -> spreadType = Spread ]
            extract [ item -> amount ]
    as "9.999 Floating rate spread of leg 1"



reporting rule FloatingRateSpread:
    [regulatoryReference ESMA EMIR Refit table "2h" dataElement "87"]
    inputs: reportableEvent ReportableEvent (1..1)
    return:
        reportableEvent -> reportableTrade -> trade
            then item -> tradableProduct -> product
            then InterestRateLeg1( item )
            then item -> rateSpecification -> floatingRate -> initialRate
                filter when [ item -> priceExpression -> spreadType = Spread ]
                extract [ item -> amount ]
    as "9.999 Floating rate spread of leg 1"



 
Adopt concise syntax to call a reporting rule
For a Reporting Rule that has a has one input parameter, the call to invoke the rule can omit the parameter.

Example
Before
The calls to ProductForTrade and InterestRateLeg1 both have one input parameter.

extract TradeForEvent
    then extract ProductForTrade
    then extract InterestRateLeg1
    then InterestRatePayout -> rateSpecification -> floatingRate -> initialRate



extract TradeForEvent( ReportableEvent )
    then extract ProductForTrade( Trade )
    then extract InterestRateLeg1( Product )
    then InterestRatePayout -> rateSpecification -> floatingRate -> initialRate

After
The calls to ProductForTrade and InterestRateLeg1 both have the input parameter omitted as it can be inferred by the DSL.

TradeForEvent
    extract ProductForTrade
    extract InterestRateLeg1
    extract [ item -> rateSpecification -> floatingRate -> initialRate ]


Auto-formatting



Implementation

1.	Support rules as either Rule or Core syntax 
2.	Top level report code generator
3.	Release
4.	Add CodeLen simple use case in DSL (CodeLens support in Rosetta can be investigated in parallel) 
5.	Reporting rule syntax optionally match function syntax with matching args
6.	Add rule/function chaining functionality (optional use of extract)
7.	Add extract all keyword
8.	Release?
9.	Add deprecation warnings on all blueprints syntax
10.	Release
11.	Update all DRR rules (using extract)
12.	Delete Blueprints syntax
13.	Update CDM and all other models (to use extract)
14.	Replace top-level report code generator with func generator
 
Appendix

Adopt List Keywords – extract and filter when
The Core syntax will adopt the preferred keywords for processing lists, e.g. “extract” and “filter when”, replacing “map” and “filter”.

Syntax
Before
Using expression with named list parameter.

set outputList:
    inputList
        map <Named item> [<Expression to modify named item>]
        filter <Named item> [<Boolean expression to filter named item>]


After
Using expression with named list parameter.

set outputList:
    inputList
        extract <Named item> [<Expression to modify named item>]
        filter when <Named item> [<Boolean expression to filter named item>]


Example
Before
Using expression with named list parameter.

func ExtractPriceType: 
    inputs:
        prices Price (0..*)
    output:
        priceTypeEnums PriceTypeEnum (0..*)

    set priceTypeEnums:
        prices 
            map price [ price -> priceType ]
            filter priceType [ priceType = PriceTypeEnum->AssetPrice ]


After
Using expression with named list parameter.

func ExtractPriceType: 
    inputs:
        prices Price (0..*)
    output:
        priceTypeEnums PriceTypeEnum (0..*)

    set priceTypeEnums:
        prices 
            extract price [ price -> priceType ]
            filter when priceType [ priceType = PriceTypeEnum->AssetPrice ]


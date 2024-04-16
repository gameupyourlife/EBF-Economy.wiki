The mod has a bunch of underlying values used to calculate further population based values.
The population consists of adults, pensioneers, unemplyed, workforce and rich people. To calculate these values there are used some assumptions to reduce needed compute power.

## Adult Population
The adult population is calculated based on the age of majority and the life expectancy.
Currently the player can only influence the age of mahority via his economy overview panel.

`Adult Population = Population * (1 - (Age of Majority / Life Expectancy))`

### Vars
* Life Expectancy = 80
* Age of Majority = (18)

## Pensioner Population
`Pensioner Population = Population * ( ( Life Expectancy - Retirement Age ) / Life Expectancy )`
### Vars
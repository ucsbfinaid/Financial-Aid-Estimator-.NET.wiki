The .NET Financial Aid Estimator project includes an `AwardRange` class to easily create and display "ranged" values for use in displaying financial aid estimations.

See the following examples for how to use this class:

```csharp
AwardRange range = new AwardRange(500, 1000);
range.ToString(); // $500.00 - $1000.00

// Negative numbers are set to zero
AwardRange range = new AwardRange(-100, 300);
range.ToString(); // $0.00 - $300.00

// If the upper and lower values are the same, only one value is displayed
AwardRange range = new AwardRange(600, 600);
range.ToString(); // $600.00

// A static utility method is also provided to create a range given a base value and a lower/upper "buffer"
AwardRange range = AwardRange.GetRangeFromValue(4200, 500, 300);
range.ToString(); // $3700.00 - $4500.00
```
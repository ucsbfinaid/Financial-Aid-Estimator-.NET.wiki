The full EFC formula requires a number of arguments from the user, which can lead to a poor user experience. To address this issue, a "simplified" EFC formula is provided for users who simply want a rough estimate of their EFC.

This "simplified" approach is not actually a different formula; instead, an alternate validation method is used when retrieving and validating user input. This alternate method uses some assumptions about the user's input values to create a set of arguments that can be passed to the `EfcCalculator`.

The following code example demonstrates this process:

```csharp
// Collect user input
RawSimpleDependentEfcCalculatorArguments rawArgs = new RawSimpleDependentEfcCalculatorArguments();

rawArgs.MaritalStatus = "married";
rawArgs.StateOfResidency = "california";

rawArgs.ParentIncome = "123000";
rawArgs.ParentOtherIncome = "5678";
rawArgs.ParentIncomeEarnedBy = "both";
rawArgs.ParentIncomeTax = "24600";
rawArgs.ParentAssets = "3200";

rawArgs.StudentIncome = "5600";
rawArgs.StudentOtherIncome = "200";
rawArgs.StudentIncomeTax = "1120";
rawArgs.StudentAssets = "0";

rawArgs.NumberInCollege = "1";
rawArgs.NumberInHousehold = "3";

// Validate user input
AidEstimationValidator validator = new AidEstimationValidator();
DependentEfcCalculatorArguments args = validator.ValidateSimpleDependentEfcCalculatorArguments(rawArgs);

// If validation fails, display errors
if (validator.Errors.Any())
{
    errorList.DataSource = validator.Errors;
    errorList.DataBind();
    return;
}

// Calculate EFC
EfcCalculator calculator = EfcCalculatorConfigurationManager.GetEfcCalculator(AidEstimatorKey);
EfcProfile profile = calculator.GetDependentEfcProfile(args);

Response.Write(profile.ExpectedFamilyContribution);
```

## Full Example

A full example of this simplified approach is provided in the [sample web application](https://github.com/ucsbfinaid/Financial-Aid-Estimator-.NET/blob/master/AidEstimation.Web/Simple/Dependent.aspx.cs).

## Assumptions

To reduce the number of arguments supplied estimator, the following values are "assumed":

* "Age of Oldest Parent" is 45
* "Parent's AGI" is equal to "Parent's Income"
* Parents are tax filers
* "Parent's Untaxed Income and Benefits" is equal to "Parent's Other Income"
* "Parent's Additional Financial Information" is zero
* "Student's AGI" is equal to "Student's Income"
* Student is a tax filer
* "Student's Untaxed Income and Benefits" is equal to "Student's Other Income"
* "Student's Additional Financial Information" is zero
* "Parent's Cash, Savings, and Checking" is equal to "Parent's Assets"
* "Parent's Net Worth of Investments" is zero
* "Parent's Net Worth of Business and/or Investment Farm" is zero
* "Student's Cash, Savings, and Checking" is equal to "Student's Assets"
* "Student's Net Worth of Investments" is zero
* "Student's Net Worth of Business and/or Investment Farm" is zero
* Student is NOT qualified for simplified formula
* Student is enrolled for nine months
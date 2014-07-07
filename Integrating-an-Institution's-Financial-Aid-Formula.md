Given the variation in how each university calculates financial aid eligibility, the .NET Financial Aid Estimator project does not directly include logic for estimating financial aid at a particular university. Instead, the .NET Financial Aid Estimator provides tools to _support_ creating a financial aid estimator specific to each institution's financial aid methodology.

Thus, each institution's financial aid estimator will make use of one or more tools from the library, including:

* [Core EFC Formula](Getting-Started) or [Simplified Formula](Simplified-Formula)
* [Validation](Validating-User-Input)
* [Cost of Attendance Estimator](Cost-of-Attendance-Estimator)
* [Award Ranges](Using-Award-Ranges)

The following code sample demonstrates one way in which these pieces could be combined in a web application for a particular institution:

```csharp
// Collect user input using simplified formula
RawSimpleDependentEfcCalculatorArguments rawArgs = new RawSimpleDependentEfcCalculatorArguments();

rawArgs.MaritalStatus = inputMaritalStatus.SelectedValue;
rawArgs.StateOfResidency = inputStateOfResidency.SelectedValue;

rawArgs.ParentIncome = inputParentIncome.Text;
rawArgs.ParentOtherIncome = inputParentOtherIncome.Text;
rawArgs.ParentIncomeEarnedBy = inputParentIncomeEarnedBy.SelectedValue;
rawArgs.ParentIncomeTax = inputParentIncomeTax.Text;
rawArgs.ParentAssets = inputParentAssets.Text;

rawArgs.StudentIncome = inputStudentIncome.Text;
rawArgs.StudentOtherIncome = inputStudentOtherIncome.Text;
rawArgs.StudentIncomeTax = inputStudentIncomeTax.Text;
rawArgs.StudentAssets = inputStudentAssets.Text;

rawArgs.NumberInCollege = inputNumberInCollege.Text;
rawArgs.NumberInHousehold = inputNumberInHousehold.Text;

// Validate user input
AidEstimationValidator validator = new AidEstimationValidator();
DependentEfcCalculatorArguments args = validator.ValidateSimpleDependentEfcCalculatorArguments(rawArgs);

// If validation fails, display errors
if (validator.Errors.Any())
{
	// Display error message
	errorList.DataSource = validator.Errors;
	errorList.DataBind();
	return;
}

// Calculate EFC
EfcCalculator calculator = EfcCalculatorConfigurationManager.GetEfcCalculator("1314");
EfcProfile profile = calculator.GetDependentEfcProfile(args);

// Determine Cost of Attendance
CostOfAttendanceEstimator coaEstimator = CostOfAttendanceEstimatorConfigurationManager.GetCostOfAttendanceEstimator("1314");
CostOfAttendance coa = coaEstimator.GetCostOfAttendance(EducationLevel.Undergraduate, HousingOption.OnCampus);

// Use calculated EFC values and COA values to estimate financial aid
double selfHelp = 0;
double grant = 0;
double altHelp = 0;

// Output: SC/PC/EFC
studentContributionOutput.Text = profile.StudentContribution.ToString("C");
parentContributionOutput.Text = profile.ParentContribution.ToString("C");
efcOutput.Text = profile.ExpectedFamilyContribution.ToString("C");

// Output: Awards
AwardRange selfHelpRange = AwardRange.GetRangeFromValue(selfHelp, 1000);
AwardRange grantRange = AwardRange.GetRangeFromValue(grant, 1000);
AwardRange altHelpRange = AwardRange.GetRangeFromValue(altHelp, 1000);

selfHelpAwardOutput.Text = selfHelpRange.ToString();
grantAwardOutput.Text = grantRange.ToString();
altHelpAwardOutput.Text = altHelpRange.ToString();

// Make a copy of the Cost of Attendance, so we can modify it
CostOfAttendance displayCoa = new CostOfAttendance();
displayCoa.Items.AddRange(coa.Items.ToList());
displayCoa.OutOfStateFees = coa.OutOfStateFees;

// If Out-of-State, add Non-Resident Tuition
if (args.StateOfResidency != UnitedStatesStateOrTerritory.California)
{
	displayCoa.Items.Add(new CostOfAttendanceItem
	{
		Name = "Non-Resident Tuition",
		Value = coa.OutOfStateFees
	});
}

// Output: COA Items
coaItemList.DataSource = displayCoa.Items;
coaItemList.DataBind();

// Output: Total COA
double coaTotal = displayCoa.Total;
coaOutput.Text = coaTotal.ToString("C");
```
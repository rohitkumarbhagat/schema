# Examples: Education StatVars

These examples are minimized frozen MCF snippets for education StatVar authoring.

## EX-EDU-STUDENT-ENROLLMENT-001

Use for: student enrollment counts.

Rules supported:
- `PREFER`: Use `Student` as the population for enrollment counts.
- `PREFER`: Put enrollment status and demographics as constraints.

MCF:

```mcf
Node: dcid:Count_Student_Enrolled_Female
typeOf: dcid:StatisticalVariable
populationType: dcid:Student
measuredProperty: dcid:count
statType: dcid:measuredValue
schoolEnrollment: dcid:EnrolledInSchool
gender: dcid:Female
```

## EX-EDU-DROPOUT-FRACTION-001

Use for: dropout rate, dropout percentage, dropout share.

Rules supported:
- `PREFER`: Model dropout rates as numerator count with `measurementDenominator`.
- `PREFER`: Put school level and demographic dimensions as constraints.

MCF:

```mcf
Node: dcid:DropoutRate_Student_Female_PrimarySchool
typeOf: dcs:StatisticalVariable
populationType: dcs:Student
measuredProperty: dcs:count
statType: dcs:measuredValue
measurementDenominator: dcs:Count_Student_Female_PrimarySchool
gender: dcs:Female
levelOfSchool: dcs:PrimarySchool
```

## EX-EDU-SCHOOL-COUNT-001

Use for: school counts by level or management.

Rules supported:
- `PREFER`: Use school population classes for school counts.
- `PREFER`: Put school level and management as constraints when supplied.

MCF:

```mcf
Node: dcid:Count_School_PrimarySchool_Public
typeOf: dcid:StatisticalVariable
populationType: dcid:School
measuredProperty: dcid:count
statType: dcid:measuredValue
levelOfSchool: dcid:PrimarySchool
schoolManagement: dcid:PublicManagement
```

## EX-EDU-ASSESSMENT-MEAN-001

Use for: mean assessment score by subject and grade.

Rules supported:
- `PREFER`: Use `assessmentScore` as the measured property.
- `PREFER`: Put subject and grade as constraints.
- `PREFER`: Use `meanValue` for average scores.

MCF:

```mcf
Node: dcid:Mean_AssessmentScore_Student_Mathematics_Grade4
typeOf: dcid:StatisticalVariable
populationType: dcid:Student
measuredProperty: dcid:assessmentScore
statType: dcid:meanValue
schoolSubject: dcid:Mathematics
schoolGradeLevel: dcid:Grade4
```

## EX-EDU-FACULTY-COUNT-001

Use for: teacher or faculty counts.

Rules supported:
- `PREFER`: Use faculty/teacher population for staff counts.
- `PREFER`: Put employment, certification, or staff type as constraints.

MCF:

```mcf
Node: dcid:Count_Faculty_FullTime_Teacher
typeOf: dcid:StatisticalVariable
populationType: dcid:Faculty
measuredProperty: dcid:count
statType: dcid:measuredValue
employmentStatus: dcid:FullTime
facultyType: dcid:Teacher
```

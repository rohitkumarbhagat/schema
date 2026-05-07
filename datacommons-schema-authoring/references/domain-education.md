# Domain Guide: Education

Use this for students, schools, enrollment, dropout, grade, subject, assessment, faculty, and school facilities.

## Rules

- `PREFER`: Use `populationType: dcid:Student` for enrollment, dropout, and assessment concepts about students.
- `PREFER`: Use `schoolEnrollment`, `levelOfSchool`, `schoolGradeLevel`, `schoolSubject`, `gender`, and `race` as explicit constraints when supplied.
- `PREFER`: Model dropout rates as a count/share shape with a denominator rather than a standalone numeric enum.
- `PREFER`: Use `assessmentScore` with `meanValue` for average test scores.
- `PREFER`: Use a school or faculty population type for school and teacher counts.
- `OBSERVED`: Education StatVars often combine grade, subject, demographic, and school type constraints.

## Examples To Load

- Student enrollment count: `EX-EDU-STUDENT-ENROLLMENT-001`.
- Dropout fraction/rate: `EX-EDU-DROPOUT-FRACTION-001`.
- School count: `EX-EDU-SCHOOL-COUNT-001`.
- Mean assessment score: `EX-EDU-ASSESSMENT-MEAN-001`.
- Faculty count: `EX-EDU-FACULTY-COUNT-001`.

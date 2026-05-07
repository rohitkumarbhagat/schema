# Domain: Education

Read this for students, schools, enrollment, attendance, dropout, school grades, subjects, assessments, teachers, staff, school facilities, and educational attainment.

## Cues

Student, school, enrollment, grade, subject, score, assessment, NAEP, dropout, attendance, teacher, staff, classroom, education facility, school management, lunch eligibility.

## Rules

- `MUST`: Model dimensions as explicit properties such as `schoolGradeLevel`, `schoolSubject`, `schoolType`, `schoolEnrollment`, `educationalAttainment`, `assessmentType`, `assessmentScoreLevel`, `educationalAchievementLevel`, and `facultyType`.
- `MUST`: Use existing enum nodes where possible; avoid free-text grades, subjects, attainment, school types, or assessment levels.
- `MUST`: Use `Student` for student populations and `School` for school/facility counts.
- `PREFER`: Use `assessmentScore` for test scores and pair it with `schoolSubject`, `schoolGradeLevel`, and assessment-scale constraints when present.
- `PREFER`: Use `count` for enrollment or number of students/schools.
- `PREFER`: Use `measurementDenominator` for dropout rates, participation rates, and shares when a base population is defined.
- `PREFER`: Use `educationalAttainment` for person attainment, not school grade level.
- `PREFER`: Use `levelOfSchool` for UDISE school-level facility/count patterns; use `schoolGradeLevel` for student grade-level patterns.
- `OBSERVED`: Education StatVars often combine `gender`, `race`, `schoolGradeLevel`, `schoolSubject`, `schoolType`, `disabilityStatus`, and `schoolLocationType`.

## Examples

- `core/edu.mcf:3`: `Student`, `Faculty`, `SchoolDistrict`, `PrivateSchool`, `PublicSchool`.
- `core/edu.mcf:61`: grade and school-level enum nodes.
- `core/edu.mcf:506`: `schoolGradeLevel`.
- `core/edu.mcf:522`: `schoolSubject` and `SchoolSubjectEnum`.
- `core/edu.mcf:767`: assessment event/type/status vocabulary.
- `core/edu.mcf:1710`: `assessmentScore`, `subjectAssessmentScale`, and achievement-level vocabulary.
- `core/census_properties.mcf:62`: `educationalAttainment`.
- `stat_vars/udise_school_dropout_rate.mcf:1`: dropout rate by gender, school level, social category.
- `stat_vars/US_UrbanSchool_Enrollment_statvars.mcf:1`: student count by disability, enrollment status, and gender.
- `stat_vars/us_ccd_enrollment_statvars.mcf:23`: student count by race, grade, and public school.
- `stat_vars/udise_schools.mcf:1`: school count by level and management/department.
- `stat_vars/naep_education_performance.mcf:7686`: mean assessment score by student, grade, subject, and race.
- `stat_vars/naep_education_performance.mcf:356251`: assessment score stat-type variants.
- `stat_vars/US_Urban_Schools_Teachers_And_Staff.mcf:1`: faculty/teacher counts with `facultyType`, certification, and employment status.
- `core/edu.mcf`: education vocabulary for school, grade, subject, and attainment.

## Mistakes

- Do not use `Person` for school-level facility counts.
- Do not use `schoolGradeLevel` for adult educational attainment.
- Do not use `schoolGradeLevel` and `levelOfSchool` interchangeably.
- Do not create one StatVar for "score plus margin of error"; margin/error values should be separate StatVars.
- Treat `Teacher` carefully because examples use teacher-like concepts as both a population and faculty type.

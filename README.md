# LINQ Console Lab - University Data Analysis

Console application implementing LINQ queries on in-memory university data (students, courses, lecturers, enrollments).

## Implemented tasks

### Basic operators
| # | Description | Operators used |
|---|-------------|----------------|
| 1 | Students from Warsaw | `Where`, `Select` |
| 2 | Student email addresses | `Select` |
| 3 | Students sorted alphabetically | `OrderBy`, `ThenBy` |
| 4 | First Analytics course | `FirstOrDefault` |
| 5 | Any inactive enrollment? | `Any` |
| 6 | All lecturers have a department? | `All` |
| 7 | Count of active enrollments | `Count` |
| 8 | Distinct student cities | `Distinct`, `OrderBy` |
| 9 | Three newest enrollments | `OrderByDescending`, `Take` |
| 10 | Second page of courses | `Skip`, `Take` |
| 11 | Students joined with enrollments | `Join` |
| 12 | Student–course pairs | `SelectMany`, `Join` |
| 13 | Enrollments grouped by course | `GroupBy`, `Join` |
| 14 | Average grade per course | `Where`, `GroupBy`, `Average` |
| 15 | Lecturers and course counts | `GroupJoin` |
| 16 | Highest grade per student | `GroupBy`, `Max` |

### Advanced challenges
| # | Description |
|---|-------------|
| C1 | Students with more than one active enrollment |
| C2 | Courses starting in April 2026 with no final grades |
| C3 | Lecturers and average grade across all their courses |
| C4 | Cities ranked by number of active enrollments |

## Project structure

```
├── Data/
│   └── UniversityData.cs      
├── Exercises/
│   └── LinqExercises.cs
├── Models/
│   ├── Student.cs
│   ├── Course.cs
│   ├── Lecturer.cs
│   └── Enrollment.cs
└── Program.cs
```

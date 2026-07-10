# Module Trace & Manual Desk Checking Tables

### Menu Loop Trailing Verification
| Step | intOption | Condition / Action | Output |
| :--- | :--- | :--- | :--- |
| 1 | 0 | Display menu | Menu displayed |
| 2 | 1 | User selects option 1 | Input Student Results |
| 3 | 1 | Call `InputStudentResults()` | Module executed |

### Input Sub-Module Tracking
| Step | i | j | strSubjCode | intTestMark | intAssign1 | intAssign2 | count |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 0 | PROG1A | 70 | 80 | 75 | 1 |
| 2 | 0 | 1 | PROG1A | 65 | 70 | 60 | 2 |
| 3 | 1 | 0 | INFOSSI | 55 | 60 | 50 | 3 |

### Exam Entry Qualification Check
| Step | i | Student ID | Semester Mark | Exam Mark | Qualified? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 101 | 74.25 | 80 | Yes |
| 2 | 1 | 102 | 64.5 | 70 | Yes |
| 3 | 2 | 103 | 34.25 | 0 | No |

### Performance Evaluation & Final Standing Marks
| Step | i | Final Mark | Academic Standing |
| :--- | :--- | :--- | :--- |
| 1 | 0 | 77.13 | Merit |
| 2 | 1 | 67.25 | Merit |
| 3 | 2 | 17.13 | Fail |

### Subject Evaluation Lookup Analytics (`PROG1A`)
| Step | i | Search Subject | Final Mark | Pass Count | Fail Count | Risk Count | Found? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | PROG1A | 77.13 | 1 | 0 | 0 | TRUE |
| 2 | 1 | PROG1A | 67.25 | 2 | 0 | 0 | TRUE |
| 3 | 2 | PROG1A | 17.13 | 2 | 1 | 1 | TRUE |

### Summary Progression Verification
| Step | i | Semester Mark | Exam Mark | Final Mark |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 74.25 | 80 | 77.13 |
| 2 | 1 | 64.5 | 70 | 67.25 |
| 3 | 2 | 34.25 | 0 | 17.13 |

### Bubble Sort Algorithm Iteration Logs
| Pass | i | j | Surname[i] | Surname[i+1] | Swap Needed? | Temp Value | Result After Swap |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 0 | Segal | Grey | Yes | Segal | Grey, Segal |
| 1 | 1 | 0 | Ophirton | Adam | Yes | Ophirton | Adam, Ophirton |
| 1 | 2 | 0 | Wexler | Gunther | Yes | Wexler | Gunther, Wexler |

### Comprehensive Weighted Formulas Audit Trace
| Step | i | intTestMark | intAssign1 | intAssign2 | Weighted Test | Weighted Assign1 | Weighted Assign2 | Semester Mark | Qualification |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 70 | 80 | 75 | 28 | 20 | 26.25 | 74.25 | Qualify |
| 2 | 1 | 65 | 70 | 60 | 26 | 17.5 | 21 | 64.5 | Qualify |
| 3 | 2 | 30 | 40 | 35 | 12 | 10 | 12.25 | 34.25 | Not Qualify |
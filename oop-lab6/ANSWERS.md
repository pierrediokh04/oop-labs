## exercice 1 
```mermaid
sequenceDiagram
    autonumber
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    participant St as student: UndergraduateStudent
    User->>S: drop(student, course)
    S->>C: removeStudent(student)
    C-->>S: true
    S->>C: getCredits()
    C-->>S: 6
    S->>St: removeCredits(6)
    S-->>User: "dropped"
```
(a) the messages return are : 3, 5 ,7 

(b) 
 Course should has the removeStudent operator receive message(2),  return message(3)
 UndergraduateSudent  should has the removeCredits operator receive message (6), return messaqge (7)

 (c)if the student doens t exist then we the credit wouldn t exist then it will return an error  I would add the (break) fragment and the message inside would be : message (3)  

 ## exercice 2

 ```mermaid
  sequenceDiagram
  autonumber
  participant S as service Enrollemnt
  participant E as Enrollment
  participant P as Printer

  par
  S->>E: new Enrollment (student, Course)
  and
  S->>P: printConfirmation(enrollment)  
  end
 ```

(a)
(b) IN UML it would appear like dash line and open arrow

## exercice 3 - 7

```mermaid
sequenceDiagram
    participant S as service: EnrollmentService
    participant C as course: Course
    participant L as lab: LabSession
    S->>C: hasLab()
    C-->>S: has a lab?
    opt course has a lab
        S->>L: reserveBench(student)
    end
```


```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    participant W as waitlist: Waitlist
    User->>S: enroll(student, course)
    S->>C: hasSeatLeft()
    C-->>S: seat left?
    alt a seat is left
        S->>C: addStudent(student)
        S-->>User: "enrolled"
    else no seat is left
        S->>W: add(student)
        S-->>User: "waitlisted"
    end
```


```mermaid
sequenceDiagram
    participant T as transcript: Transcript
    participant E as enrollment: Enrollment
    loop for each of the student's enrollments
        T->>E: getGrade()
        E-->>T: grade
        T->>E: getCredits()
        E-->>T: credits
    end
```



```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    participant St as student: UndergraduateStudent
    User->>S: enroll(student, course)
    S->>C: getPrerequisite()
    C-->>S: prereq
    S->>St: hasPassed(prereq)
    St-->>S: passed?
    break student has not passed prereq
        S-->>User: "missing prerequisite"
    end
    S->>C: isOpen()
    C-->>S: open?
```



## exercise 8 

| Sentence from the requirements | Fragment |
|---|---|
| "For each course in the student's list, …" | loop |
| "If the student asked for a printed timetable, also print it." | opt |
| "The student pays the fees either by card or by bank transfer." | alt |
| "If registration is closed, refuse and stop." | break |
| "Email the student and the advisor at the same time." | par |



## Exercise 9

```mermaid
sequenceDiagram
    actor Registrar
    participant S as service: WaitlistService
    participant C as course: Course
    participant W as waitlist: Waitlist
    Registrar->>S: promote(course, waitlist)
    S->>C: hasSeatLeft()
    C-->>S: seat left?
    alt no seat is left
        S-->>Registrar: undefined
    else a seat is left
        S->>W: next()
        W-->>S: next
        alt waitlist is empty
            S-->>Registrar: undefined
        else next is a student
            S->>C: addStudent(next)
            S-->>Registrar: next
        end
    end
```

## exercise 10

```typescript
enrollAll(student: Student, courses: Course[]): number {
  let accepted = 0;
  for (const course of courses) {
    if (course.isOpen()) {
      const credits = course.getCredits();
      if (student.addCredits(credits)) {
        accepted++;
      }
    }
  }
  return accepted;
}
```


## exercise 11

| # | Line of the diagram | What is wrong | Correction |
|---|---|---|---|
| 1 | `S->>E: new Enrollment(student, course)` | The enrollment is created before `isOpen()` is checked, so it exists even when the course is closed. | Move the creation after the check, inside the "course is open" path. |
| 2 | `C->>S: true` | A return is drawn with a solid arrow, which means a call, and its label gives only one answer. | `C-->>S: open?` (dashed arrow, labelled with a question). |
| 3 | `S->>C: seats = seats - 1` | This is not a message: the service changes the course's private data directly instead of calling a method. | `S->>C: addStudent(student)` |


```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    User->>S: enroll(student, course)
    S->>C: isOpen()
    C-->>S: open?
    alt course is open
        S->>C: addStudent(student)
        create participant E as enrollment: Enrollment
        S->>E: new Enrollment(student, course)
        S-->>User: enrollment
    else course is closed
        S-->>User: undefined
    end
```
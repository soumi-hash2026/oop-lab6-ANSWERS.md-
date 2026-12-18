# Object-Oriented Programming — DAUST Fall 2026
# Lab 6 — UML, Part 2: Sequence Diagrams

## Exercise 1 — Read a Diagram

**(a) Which messages are returns?**

Messages **3 and 5** are returns.

- Message 3 returns `true`.
- Message 5 returns `6`.

**(b) Which operations must each class have?**

- `Course`: `removeStudent(student)` — message 2; `getCredits()` — message 4.
- `UndergraduateStudent`: `removeCredits(6)` — message 6.

**(c) What happens if the student was never enrolled?**

As drawn, the service still retrieves the course credits and removes 6 credits from the student, even though the student was not enrolled.

I would add an `alt` fragment after message 3:

- `[student was enrolled]`: execute messages 4, 5 and 6.
- `[student was not enrolled]`: do not remove any credits.

## Exercise 2 — A New Object and a Message That Does Not Wait

```mermaid
sequenceDiagram
    participant S as service: EnrollmentService
    participant P as printer: Printer
    create participant E as enrollment: Enrollment
    S->>E: new Enrollment(student, course)
    S-)P: printConfirmation(enrollment)
```

**(a)** The enrollment box appears lower because the object is created during the interaction, after the service and printer already exist.

**(b)** Message 2 uses a solid line with an open arrowhead because it is an asynchronous message.

## Exercise 3 — opt

```mermaid
sequenceDiagram
    participant S as service: EnrollmentService
    participant C as course: Course
    participant L as lab: LabSession

    S->>C: hasLab()
    C-->>S: hasLab?

    opt course has a lab
        S->>L: reserveBench(student)
    end
```

## Exercise 4 — alt

```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    participant W as waitlist: Waitlist

    User->>S: enroll(student, course)
    S->>C: hasSeatLeft()
    C-->>S: seatAvailable?

    alt seat is available
        S->>C: addStudent(student)
        S-->>User: "enrolled"
    else no seat is available
        S->>W: add(student)
        S-->>User: "waitlisted"
    end
```

## Exercise 5 — loop

```mermaid
sequenceDiagram
    participant T as transcript: Transcript
    participant E as enrollment: Enrollment

    loop for each enrollment
        T->>E: getGrade()
        E-->>T: grade
        T->>E: getCredits()
        E-->>T: credits
    end
```

## Exercise 6 — break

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

    break student has not passed the prerequisite
        S-->>User: "missing prerequisite"
    end

    S->>C: isOpen()
    C-->>S: open?
```

## Exercise 7 — par

```mermaid
sequenceDiagram
    participant G as grades: GradeService
    participant S as student: Student
    participant A as advisor: Advisor

    par notify student
        G-)S: notify(grade)
    and notify advisor
        G-)A: notify(grade)
    end
```

## Exercise 8 — Which Fragment?

| Sentence from the requirements | Fragment |
|---|---|
| "For each course in the student's list, …" | `loop` |
| "If the student asked for a printed timetable, also print it." | `opt` |
| "The student pays the fees either by card or by bank transfer." | `alt` |
| "If registration is closed, refuse and stop." | `break` |
| "Email the student and the advisor at the same time." | `par` |

## Exercise 9 — From Code to Diagram

```mermaid
sequenceDiagram
    actor Registrar
    participant S as service: WaitlistService
    participant C as course: Course
    participant W as waitlist: Waitlist

    Registrar->>S: promote(course, waitlist)
    S->>C: hasSeatLeft()
    C-->>S: seatLeft?

    alt no seat is left
        S-->>Registrar: undefined
    else a seat is available
        S->>W: next()
        W-->>S: next

        alt waitlist is empty
            S-->>Registrar: undefined
        else a student is available
            S->>C: addStudent(next)
            S-->>Registrar: next
        end
    end
```

The three possible outcomes are:

1. No seat is available: returns `undefined`.
2. The waitlist is empty: returns `undefined`.
3. A student is available: adds the student to the course and returns that student.

## Exercise 10 — From Diagram to Code

```typescript
enrollAll(student: Student, courses: Course[]): number {
    let acceptedCount = 0;

    for (const course of courses) {
        if (course.isOpen()) {
            const credits = course.getCredits();

            const accepted = student.addCredits(credits);

            if (accepted) {
                acceptedCount++;
            }
        }
    }

    return acceptedCount;
}
```

## Exercise 11 — Find Three Mistakes

### 1. Correction table

| # | Line of the diagram | What is wrong | Correction |
|---|---|---|---|
| 1 | `create participant E as enrollment: Enrollment` | The enrollment is created before checking whether the course is open. | Move object creation inside the course-open branch. |
| 2 | `C->>S: true` | The return is drawn as a normal solid message. | Use `C-->>S: open?` for the return. |
| 3 | `S->>C: seats = seats - 1` | The service directly modifies the course's internal attribute. | Call `addStudent(student)` instead. |

### 2. Corrected diagram

```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course

    User->>S: enroll(student, course)
    S->>C: isOpen()
    C-->>S: open?

    alt course is open
        create participant E as enrollment: Enrollment
        S->>E: new Enrollment(student, course)
        S->>C: addStudent(student)
        S-->>User: enrollment
    else course is closed
        S-->>User: undefined
    end
```

---

**End of Lab 6 — Sequence Diagrams**
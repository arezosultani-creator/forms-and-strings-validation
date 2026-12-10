# Forms & Strings Validation

Course project for CS303A (Object-Oriented Programming & Data Structures), Northeastern Illinois University, 2025.
README expanded in December 2026. The code is the original course submission.

## Overview

The same sweepstakes entry form is built twice so I could compare input validation in two places:

- **Web:** `simple_form.html` uses HTML5 `required` and `pattern` attributes, so the browser checks the input before the form is sent.
- **Desktop:** `SweepstakesJavaFX.java` is a JavaFX app that checks each field with Java string methods and regular expressions when the user clicks Submit.

## Problem

Forms are where bad data, and sometimes attacks, get into a system. The goal was to accept only input in the right shape, and to tell the user clearly what to fix.

## Validation rules

| Field | Rule | Regex |
|---|---|---|
| First and last name | Letters only, at least 2 | `[A-Za-z]{2,}` |
| Phone | `###-###-####` | `\d{3}-\d{3}-\d{4}` |
| Email | `name@domain.ext` | `[A-Za-z0-9._-]+@[A-Za-z0-9.-]+\.[A-Za-z0-9]+` |
| Lucky number | Whole number from 1 to 100 | `([1-9][0-9]?\|100)` in HTML; `Integer.parseInt` plus a range check in Java |
| Date of birth | `m/d/yyyy` or `mm/dd/yyyy`, years 1900–2099 | `(0?[1-9]\|1[0-2])/(0?[1-9]\|[12][0-9]\|3[01])/(19\|20)\d\d` |

All fields are required.

## How the JavaFX version works

- One `check...()` method per field. Each method first checks for an empty value, then checks the pattern.
- Errors are **collected** in one label instead of stopping at the first problem, so the user sees everything to fix at once.
- The lucky number uses `Integer.parseInt` inside `try/catch`, so text like `abc` gives "must be numeric" instead of crashing.

## Technologies

HTML5, regular expressions, Java, JavaFX (event handling, `GridPane` layout).

## How to run

**Web form:** open `simple_form.html` in any browser and try submitting good and bad values.

**JavaFX app:** needs a JDK (11 or newer) and the JavaFX SDK.

```bash
javac --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls SweepstakesJavaFX.java
java  --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls SweepstakesJavaFX
```

## Testing

I checked the patterns with valid and invalid inputs:

| Input | Field | Result |
|---|---|---|
| `Al` / `A` / `Ann3` | Name | accepted / rejected / rejected |
| `312-555-0199` / `3125550199` | Phone | accepted / rejected |
| `ana@neiu.edu` / `ana@neiu` | Email | accepted / rejected |
| `1`, `100` / `0`, `101` | Lucky number | accepted / rejected |
| `2/9/2001`, `02/09/2001` / `13/01/2001` | Date of birth | accepted / rejected |

## Limitations

- The date pattern checks the format only, so impossible dates like `2/30/2001` still pass. A real app should parse the date (for example with `java.time.LocalDate`).
- HTML validation can be skipped by anyone who sends the request directly, so a real web app also needs server-side validation.
- Names with spaces, hyphens or accents (like `Mary-Ann` or `José`) are rejected by the letters-only rule.

## What I learned

- Client-side vs. desktop-side validation and why both need care
- Writing and testing regular expressions in HTML and Java
- Collecting errors instead of failing on the first one, for a better user experience

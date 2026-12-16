# Java for-loop quiz

A practice quiz for AP Computer Science A on Java loops (`for` and `while`), written for the point in the course before students learn arrays and ArrayLists.

Students trace loop code and predict what it prints. They also write their own loops and run them with real Java (the javac compiler) right in the browser.

## What's inside

- 17 problem types in five topics, easiest to hardest: loop basics, accumulators, String loops, nested loops, while loops
- Every problem is generated fresh, with new numbers, words and patterns, so students never run out
- **Practice mode:**
  - endless problems, each labeled by type
  - a topic picker and a "Try another like this" button
  - unlimited tries, with a hint after a wrong answer
  - a **Done practicing** summary showing results by problem type, with one-click practice for the weakest types
- **Check-in mode:** one problem of each type (17 in all, about 25 minutes)
- **Quick check-in:** 7 problems covering every topic (about 10 minutes), good as an exit ticket
- Both check-ins:
  - different numbers for each student
  - one try per problem, then a score screen by topic
  - a **See results** button on every problem once the check-in is finished
  - **Download results (PDF)**: the score and check-in code, plus each missed problem with the student's answer and lines for writing a fix
- **Teacher answer key:** use the link at the bottom of the page and type in a student's check-in code (like `F-K3J9QZ`) to see that student's exact problems with the answers. You can print the key. Students see their code only after they finish. Anyone who has a code can open its key, though, so keep codes from a class to yourself until everyone is done.
- **Class mode:** large text for the projector
- Progress is saved on the student's own device, and a Start over button erases it

## How writing answers are checked

1. The student's code is compiled with real javac. Compiler errors are shown exactly as an IDE would show them, and they don't use up a try.
2. The code runs, and its output must match the expected output exactly. Spaces at the ends of lines are ignored.
3. The code must contain the kind of loop the problem asks for (`for` or `while`). Loops that appear only in comments don't count.
4. The answer can't be typed straight into the code, as in `System.out.println(408);`.
5. **Hidden test:** the code runs again with different starting values, such as a new word or a new number of rows, and must still produce the right output.

Endless loops are stopped automatically after 3 seconds, so the page never freezes.

## Privacy

There are no names, logins, or tracking, and student answers are never sent anywhere. Results stay on the student's device unless they download the PDF.

## Requirements

- An internet connection
- The school web filter must allow:
  - `cjrtnc.leaningtech.com`, which runs Java. Without it, tracing problems still work, but writing problems can't run.
  - `cdnjs.cloudflare.com`, which makes the results PDF. Without it, students can use Print, then Save as PDF, instead.

## Credits

Real Java in the browser is provided by [CheerpJ](https://cheerpj.com) Community Edition, which is free for personal and non-business use. The results PDF is made with [jsPDF](https://github.com/parallax/jsPDF).

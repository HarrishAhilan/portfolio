---
layout: post
title: AP CSA Practice Exam 1 MCQ Reflection
description: How I did on my first AP CSA practice MCQ, what went well, and what I'm working on next.
permalink: /csa/mcq/practice-exam-1
categories: [AP CSA, MCQ]
---

My first full AP CSA practice exam: **32/42 (76%)** in **59:26**.

![Practice Exam 1 MCQ score: 32/42]({{ '/images/ap-mcq/pe1-score.png' | relative_url }})

## Results by unit

| Unit | Correct | Accuracy |
|---|---|---|
| Unit 1: Using Objects & Methods | 3/6 | 50% |
| Unit 2: Selection & Iteration | 11/13 | 85% |
| Unit 3: Class Creation | 5/7 | 71% |
| Unit 4: Data Collections | 13/16 | 81% |

![Performance by unit]({{ '/images/ap-mcq/pe1-units.png' | relative_url }})

Unit 2 was my strongest unit. Unit 1 was my weakest, and it's the one I need to bring up the most.

## What I did well

- Boolean logic and De Morgan's law
- `if/else` selection
- Nested loops
- 2D arrays and ArrayLists
- Searching and sorting algorithms
- Class design and encapsulation

## Where I need to improve

- **Boundary and off-by-one errors:** substring indexes, `Math.random()` ranges, and loop start and end values.
- **Code tracing:** following loops and traversals carefully all the way to the last iteration.
- **Recursion:** tracing what happens as the calls return, not just as they're made.
- **Classes:** setters (mutator methods) and `static` variables.
- **Operator precedence:** order of operations with `%`, `/`, and `+`.
- **Pacing:** not getting stuck on one question and then rushing the ones after it.

### A question I missed

This nested-loop question is a good example of the code-tracing mistake. I picked **4**, but the answer was **5**. I stopped tracing too early instead of following the outer loop all the way to the last match.

![Missed nested-loop tracing question: picked 4, answer was 5]({{ '/images/ap-mcq/pe1-tracing-question.png' | relative_url }})

## Next steps

- Write down the first and last values before picking an answer.
- Practice tracing recursion with a call stack.
- Review setters and `static` until I can explain them without notes.
- Keep each question under 3 minutes, and flag it if I'm stuck.

**Goal:** 80%+ on Unit 1 and 35/42+ on the next practice exam.

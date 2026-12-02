---
source_sha: f01b14946ae0
---

# How to read the figures

English mirror of the [Japanese original](../figures.md); where the two differ, the Japanese text governs.

The figures in the textbooks and the question sets all use one notation. This page explains what the colors and shapes mean.

- The only text inside a figure is expressions, dates, and the Kairos weekday words (`Mon`–`Sun`).
- Dates are written the Kairos way: `2026-08` is a year and a month, `08-10` is a month and a day.
- Every figure is drawn from the result of running the expressions on the reference implementation.

## Marks

| Mark | Meaning |
|---|---|
| ![A green band and a green dot](../assets/figures/key-answer.svg) | An element in the sequence of the answer expression |
| ![A green outline with no fill](../assets/figures/key-answer2.svg) | The second answer, when two answers are laid over one calendar. A day in both answers is filled green with a thick outline |
| ![A light gray band and a gray dot](../assets/figures/key-step.svg) | An element in the sequence of an intermediate expression |
| ![An orange band with diagonal hatching](../assets/figures/key-note.svg) | An annotation interval (out of coverage). The answer is not settled in this interval |
| ![A solid gray outline](../assets/figures/key-cover.svg) | Coverage: the range the table declares as known |
| ![A dashed black outline labeled # eval](../assets/figures/key-eval.svg) | The evaluation range: the range the question looks at |
| ![A thin horizontal line and a vertical dashed line](../assets/figures/key-axis.svg) | The time axis, and a year boundary |

- The text at the left of a row is the expression of that row.
- A band or a cell marks a day on which the sequence has a point. A dot is one point on a long axis.
- The figures stay readable without color. Annotations are hatched, the evaluation range is dashed, and coverage is a solid outline. The answer is dark; the intermediate steps are light.

## Kinds of figures

### Bands

![Example of a band figure: seven days side by side, one row per expression; the four days in the last row are the answer](../assets/figures/L3-011-bands.svg)

- The horizontal direction is the days of the evaluation range, with the date and the weekday on top.
- One row per expression. A band sits on each day that is in the sequence of that expression.
- The rows build the expression up from the top. The last row is the answer.

### Month view

![Example of a month-view figure: on a two-month calendar, Mondays are gray and the first and third Mondays are green](../assets/figures/L2-013-months.svg)

- A calendar whose weeks start on Monday.
- Days in the sequence of the intermediate expression are gray; the days of the answer are green.
- The key under the calendar pairs each color with its expression.
- With three or more months, the calendar wraps to a new row every two months.
- A figure with no intermediate expression has green only.

### Number line

![Example of a number-line figure: on a three-year axis, coverage outlines, points and annotation intervals; inside the evaluation-range outline there are no points, and an annotation overlaps it](../assets/figures/L1-011-line.svg)

- The horizontal direction is time. The numbers on top are a year and a month.
- One row per expression, with the coverage outline, the points of the sequence, and the annotation intervals of that expression.
- Comparing a row with the row below shows how the annotation intervals were transported.
- The answer is the green inside the dashed outline. No green inside the outline means the answer has no points. Orange inside the outline means the answer carries an annotation.

## Figures that compare two results

![Example of an overlaid figure: on a four-month calendar, the 25th is gray, the day rolled to the preceding business day is filled green, and the day rolled to the following business day is outlined in green](../assets/figures/L2-ch3-months.svg)

- When the conditions differ (the premise, the coverage declaration, or the evaluation range), the rows are split into groups and placed one above the other. The one line that differs between the two heads each group. Both are answers, so both are filled green.
- When two answers branch from the same intermediate expression at the last step only, they are laid over one calendar. The first answer is filled green; the second answer is outlined in green.
- A long gray band is one window (a week, for example). A window that continues outside the figure is cut at the edge of the figure.
- A coverage outline has no side on the edge where the coverage continues outside the figure.
- When the text at the left of a row is a `# eval:` line, the dashed outline in that row is the evaluation range of that row alone.

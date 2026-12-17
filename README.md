# CWI Part A practice questions and welding symbol drawings

77 free multiple-choice questions on welding inspection, each with an explanation and a public source, plus 43 welding symbol drawings. Use them in class, in your course software or on your own. No sign-up.

They cover Part A (Fundamentals) of the Certified Welding Inspector (CWI) exam, and suit welding classes that teach symbols, discontinuities, testing or metallurgy.

## Download

| You use | File | What is in it |
|---|---|---|
| Canvas | [Practice test](https://github.com/footholdindex/cwi-practice-questions/releases/latest/download/cwi-part-a-practice-test-qti.zip), [topic questions](https://github.com/footholdindex/cwi-practice-questions/releases/latest/download/cwi-part-a-topic-questions-qti.zip), [welding symbols quiz](https://github.com/footholdindex/cwi-practice-questions/releases/latest/download/welding-symbols-quiz-qti.zip) | Three quizzes of 30, 22 and 25 questions (QTI 1.2) |
| Moodle | [Moodle XML](https://github.com/footholdindex/cwi-practice-questions/releases/latest/download/cwi-part-a-moodle.xml) | All 77 questions in three categories, drawings included |
| Anki | [Anki deck](https://github.com/footholdindex/cwi-practice-questions/releases/latest/download/cwi-part-a-anki.apkg) | All 77 as cards in three decks, drawings included |
| A spreadsheet or another program | [CSV](https://github.com/footholdindex/cwi-practice-questions/releases/latest/download/cwi-part-a-questions.csv) or [`questions.json`](questions.json) | Question, four options, answer, explanation, sources |
| Slides and handouts | [Drawings](https://github.com/footholdindex/cwi-practice-questions/releases/latest/download/welding-symbols-svg-png.zip) | 43 welding symbols as SVG and PNG, with a reading for each of the 18 chart symbols |

**Canvas:** Settings, Import Course Content, then "QTI .zip file". **Moodle:** Question bank, Import, then "Moodle XML format". **Anki:** File, Import.

Every file is checked against `questions.json` before release. We have not run the import in every version of these programs; if yours refuses a file, [open an issue](https://github.com/footholdindex/cwi-practice-questions/issues) with the message it shows.

To take the questions in a browser instead: [practice test](https://rootpassprep.com/cwi-part-a-practice-test/), [questions by topic](https://rootpassprep.com/topics/), [welding symbols quiz](https://rootpassprep.com/practice/welding-symbols-quiz/). There is also a [printable symbols worksheet](https://rootpassprep.com/practice/welding-symbols-worksheet/) with an answer key.

## Topics

| Topic | Questions |
|---|---|
| Welding symbols | 30 |
| Welding and cutting processes | 7 |
| Discontinuities | 6 |
| NDE | 6 |
| Metallurgy and heat control | 5 |
| Inspector duties | 5 |
| Joints and weld terminology | 4 |
| Destructive testing | 4 |
| Filler metals | 4 |
| Measurement and conversions | 3 |
| Safety | 3 |

## Drawings

`symbols/svg` and `symbols/png` hold the same 43 drawings.

- `S-01` to `S-25` belong to the questions with the same ID. They carry no answer.
- `chart-01` to `chart-18` form a reference chart. [`symbols/chart.csv`](symbols/chart.csv) gives the reading of each.

They follow the U.S. convention: arrow side below the reference line, other side above. Dimensions are in millimeters. Example:

<img src="symbols/svg/chart-05-fillet.svg" width="420" alt="Staggered intermittent fillet welds on both sides, 6 mm legs, 40 mm long at 100 mm pitch">

Fillet weld on both sides, 6 mm leg, in 40 mm segments at 100 mm pitch (centre to centre), in a staggered pattern.

To build your own symbol and see how it reads, use the [welding symbol reader](https://rootpassprep.com/tools/welding-symbol-reader/).

## How the questions were written

- The wording is original, based on public sources outside AWS publications. Nothing is copied from code books, textbooks or other question banks, and these are not real exam questions.
- Each question names its source. Each set was checked against its sources in a separate review and corrected before it was published.
- A certified welding inspector has not reviewed them yet. If you are one and something is wrong, please [open an issue](https://github.com/footholdindex/cwi-practice-questions/issues) with the question ID, or use "Report an error" under the question on the site. Corrections are listed in the [changelog](CHANGELOG.md).

## License

[Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0). You may copy, change and share the questions and drawings, also commercially, if you give credit. Suggested line:

> Questions and drawings by [Root Pass Prep](https://rootpassprep.com), CC BY 4.0.

Root Pass Prep is an independent study site. It is not affiliated with or endorsed by the American Welding Society. AWS and CWI are named only to describe the exam.

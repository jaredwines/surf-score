# Surf Score

Surf Score is an object-oriented Java Swing desktop application for recording and displaying scores in a surfing competition.

## Features

- Add surfers to a heat or disqualify them.
- Enter wave scores and display each surfer's position, rank, two highest wave scores, combined score, and percentage of all surfers' combined scores.
- Write competition results to a text file and read previously saved results.
- Switch between application color themes.

## Repository Structure

| Source | Responsibility |
| --- | --- |
| [`src/SurfScoreDemo.java`](src/SurfScoreDemo.java) | Application entry point |
| [`src/SurfGui.java`](src/SurfGui.java) | Desktop interface and competition actions |
| [`src/SurfScore.java`](src/SurfScore.java) | Individual surfer scores and rankings |
| [`src/SurfComparator.java`](src/SurfComparator.java) | Score ordering |
| [`src/AllSurfRecords.java`](src/AllSurfRecords.java) | Aggregate display records |
| [`src/SurfFileO_I.java`](src/SurfFileO_I.java) | Text-file output and reading |
| [`src/`](src/) | Java sources, including input-validation exceptions |

## Installation

A Java Development Kit (JDK) and a graphical desktop environment are required. From the repository root, the expected compile and launch commands are:

```sh
javac src/*.java
java -cp src SurfScoreDemo
```

## Usage

1. Add surfers using the Surf Score Menu.
2. Select a wave score from 1 to 10 and enter the surfer's name.
3. View the score display or disqualify a surfer as needed.
4. Use the Record Data menu to write or read `SurfRecord.txt` in the working directory.

The total score is the sum of the two highest recorded wave scores, not an average. Reading the saved text displays the previous record; it does not restore the editable competition state. Writing replaces the previous record file.

## Screenshot

![Surf Score application screenshot](https://gdurl.com/U7r3)

The original external screenshot reference is retained; its availability was not verified during this review.

## Validation Status

The documented scoring logic, interface actions, and text-file behavior were checked against the Java sources. Compilation, runtime behavior, and current Java compatibility were not tested during this documentation update.

## License

See [LICENSE](LICENSE).

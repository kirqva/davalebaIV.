# davalebaIV.[app.js](https://github.com/user-attachments/files/36588487/app.js)
// grade.js - grade for a score from 0 to 100
function evaluateGrade(score) {
  let grade;

  if (score < 0 || score > 100 || Number.isNaN(score)) {
    grade = "Invalid";
  } else if (score >= 91) {
    grade = "A";
  } else if (score >= 81) {
    grade = "B";
  } else if (score >= 71) {
    grade = "C";
  } else if (score >= 61) {
    grade = "D";
  } else if (score >= 51) {
    grade = "E";
  } else {
    grade = "F";
  }

  const status = score >= 51 ? "passed" : "not passed";

  let message;
  switch (grade) {
    case "A":
      message = "Excellent result.";
      break;
    case "B":
      message = "Very good work.";
      break;
    case "C":
      message = "Good job.";
      break;
    case "D":
      message = "Satisfactory.";
      break;
    case "E":
      message = "Minimum passing grade.";
      break;
    case "F":
      message = "Needs more practice.";
      break;
    default:
      message = "Score out of range.";
      break;
  }

  const output = `score=${score} | grade=${grade} | ${status} | ${message}`;
  console.log(output);
  return output;
}

const testScores = [0, 50, 51, 87, 91, 100];
for (const score of testScores) {
  evaluateGrade(score);
}


# hw04-grade

## Terminal Output

```text
score=0 | grade=F | not passed | Needs more practice.
score=50 | grade=F | not passed | Needs more practice.
score=51 | grade=E | passed | Minimum passing grade.
score=87 | grade=B | very good work.
score=91 | grade=A | Excellent result.
score=100 | grade=A | Excellent result.

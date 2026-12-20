# Do The Letters Behave?

A free, open-source dyslexia screener for adults. 24 questions, about four minutes, and the score is shown at the end. No email, no payment, no tracking. Answers never leave the browser.

**This is a screener, not a diagnosis.** Only a qualified assessor can say whether someone is dyslexic.

## Run it

It is one static file. Open `index.html`, or serve the folder:

```
npx serve .
```

Add `?demo=0`, `?demo=1`, `?demo=2` or `?demo=3` to the URL to jump straight to a result with every answer set to that value.

## How the score works

- 20 scored questions in five rounds: reading, spelling and writing, finding words, order and direction, school years.
- Each answer is 0 to 3 (rarely or never, sometimes, often, almost always).
- Weights: the two word-level reading questions count ×3. Losing your place, spelling, getting thoughts on paper and childhood reading count ×2. Everything else counts ×1. Maximum raw score 84, shown as 0 to 100.
- Bands: 0–27 few signs, 28–57 some signs, 58–100 many signs.
- 4 more questions are unscored. They are about strengths and light up Dyslexic Thinking skills on the result page.

The weights follow the pattern of the British Dyslexia Association adult checklist (Smythe and Everatt), where word-level reading items carry the most weight. The bands are that checklist's 45 and 60 cut-offs scaled onto this quiz's range.

**The questions here are original and this exact set has not been validated in a study.** Treat the bands as a rough guide.

## Sources

- British Dyslexia Association Adult Dyslexia Checklist (Smythe and Everatt): https://www.staffs.ac.uk/students/docs/pdf/access-ability/adult-checklist.pdf
- Validation of that checklist (sensitivity 76%, specificity 88% at a cut-off of 45): https://pmc.ncbi.nlm.nih.gov/articles/PMC11632572
- Adult Reading History Questionnaire (Lefly and Pennington) and its short form: https://pmc.ncbi.nlm.nih.gov/articles/PMC8993940
- International Dyslexia Association adult screener: https://dyslexiaida.org/screener-test/
- ADHD and dyslexia overlap: https://www.additudemag.com/dyslexia-evaluation-adhd-comorbidity-overlap/amp
- Made By Dyslexia, for the six Dyslexic Thinking skills and the strengths framing: https://www.madebydyslexia.org/
  - Dyslexic Thinking test: https://www.madebydyslexia.org/quiz
  - DyslexicU: https://www.open.edu/openlearncreate/course/index.php?categoryid=1656

This project is not affiliated with or endorsed by any of these organisations.

## Why

Plenty of online dyslexia quizzes ask fifty questions and then want an email address or a card number before showing the score. This one does not.

## Music

`audio/theme.mp3` is an instrumental theme made with Suno for this project. It plays only when the Music button is switched on.

## License

MIT

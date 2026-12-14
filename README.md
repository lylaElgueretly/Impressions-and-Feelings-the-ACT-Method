# Impressions and Feelings: the ACT Method

A guide and quiz for Cambridge Lower Secondary English, Stage 7. Pupils learn to turn what a character does into a character trait or a feeling, then answer 26 written questions. Every answer is saved and marked in the teacher's Google Sheet.

## What pupils do

1. **Guide:** why retelling the action loses marks, how to spot what a question wants, the ACT method, sentence frames.
2. **Quiz:** a word bank of 12 traits and 12 feelings at the top. Each extract is shown above its questions.
   26 questions in six parts. Pupils pick an option, type one word (or tap it from the word bank), copy evidence, or write a full answer. Answers save as they type. Two attempts; the best score counts. The second attempt starts with the pupil's first answers filled in.

## How marking works

Each answer gets **1**, **0** or **CHECK**.

- **1:** the answer contains an accepted word or phrase.
- **0:** blank, or a word-bank word that does not fit.
- **CHECK:** the script is not sure. On the **Marks** tab, type 1 or 0 over the yellow CHECK cell. The scores on Marks and Summary update by themselves.

The **Summary** tab shows "Marks to check" for each pupil, so you can see who still needs marking.

## Setting it up

1. Create a new Google Sheet. Open **Extensions > Apps Script**, delete what is there, paste in `quiz-backend.gs` (kept privately by the teacher), and save.
2. Choose `setup` in the function list and click **Run**. Allow access.
3. **Deploy > New deployment >** cog **> Web app**. Execute as: **Me**. Who has access: **Anyone**. Deploy and copy the link ending in `/exec`.
4. In `index.html`, paste that link between the quotes in `var API_URL = '';` and commit.
5. Turn on GitHub Pages: **Settings > Pages > Deploy from a branch > main / (root)**.

## The Google Sheet

| Tab | Contents |
|---|---|
| Responses | One row per attempt, the pupil's written answer to each question |
| Marks | One row per attempt, 1, 0 or CHECK for each question |
| Summary | One row per pupil: attempt scores, final score, marks to check, whether answers were revealed |
| Answer key | Target word, other accepted answers and the model answer for each question |
| Live answers | Every answer as it is typed or changed, before submitting |
| Drafts | Each pupil's unsubmitted answers, used to restore them if the page closes |

To get an Excel file: **File > Download > Microsoft Excel (.xlsx)**.

Pupils are identified by full name and class, so the same name and class always counts as the same pupil. Check the Summary tab for misspelt names, which show up as a separate pupil. To use student IDs instead, set USE_STUDENT_ID to true at the top of the script.

## Texts

The extracts are public domain: *A Christmas Carol* and *Oliver Twist* by Charles Dickens, and *Little Women* by Louisa May Alcott. Check the wording against the Project Gutenberg editions before use.

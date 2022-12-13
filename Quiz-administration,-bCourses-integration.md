(work in progress)

In this explanation, "assessment" can be either a homework-mode or exam-mode PrairieLearn assessment, i.e. anything that has its own `infoAssessment.json` file.

# Can students see/review assessments after the quiz is closed?

[External docs](https://prairielearn.readthedocs.io/en/latest/accessControl/#active-assessments)

If you want students to be able to have read-only access to quizzes **after** the quiz closes (eg for review), make the following the **first** stanza of the `allowAccess` part of `infoAssessment.json`:

```javascript
{
  "mode": "Public",
  "active": false
}
```

Public mode actually doesn't matter for us - it means any IP address can access the exam.  (`Exam` mode is used if you have a physical facility where exams are given and IP-address filtering is used to limit access.  In that case, the assessment would ONLY be accessible from within the exam lab unless the mode was set to `Public`.)

Non-active means that students cannot interact with the assessment in any way, only view it. 


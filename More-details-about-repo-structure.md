# The infoCourse.json file

Topics and tags in this file are used inside of a [question's info.json](https://prairielearn.readthedocs.io/en/latest/question/#question-infojson).

# What to put it clientFilesCourseInstance, clientFilesAssessment, clientFilesCourse, etc.

In general, the top level assets of a course (esp. questions) should be independent of any particular assessment or course instance.  Therefore:

* `clientFilesCourseInstance` is good  for linking specific material that will appear on multiple homework/exam as part of instructions (think formula sheets, cheatsheets, etc).
* `clientFilesAssessment` would restrict it further to just that particular assignment within the course.
* `clientFilesCourse` is for files that will be used across course instances and may be directly referenced within a question.



An *assessment* is either a homework/lab or an exam that students take via PrairieLearn. 
Essentially, you will create a JSON file that sets some assessment metadata (due date, points, grading, etc.) and then incorporates by reference one or more of the questions (in the `questions` subdirectory) of your course repo.

# Assessment deployment policy: READ THIS

Before an assessment can be deployed to students, you **must** do the following, **at least 7 days before** the assessment is opened to students.  **Failure to do these steps may result in the assessment not working, not being open to students, etc., and you will have no one to blame but yourself.**

* Add an event on [this shared Google calendar](https://calendar.google.com/calendar/u/1?cid=Y19taDQ5ajY4Z2liaXYwN211NHNtOWJjYWU2OEBncm91cC5jYWxlbmRhci5nb29nbGUuY29t).  If you need edit access, ask Prof. Fox.  

* Designate a course staff member who will be **on call** by email for the duration of the assessment in case something goes wrong and the ops team needs to notify course staff.

* In the event name and description, include the course number, assessment name ("Midterm 1", "Lab 1", etc.), and the name and email of the assessment contact.  (Ideally, the assessment contact should be the person creating the calendar entry.)

* If the assessment is a synchronous exam, the calendar entry should match those times and **include a timezone**.  If it is open-ended, just make a 1-hour entry and note the due date in the event description, i.e. for how long students will be accessing this assessment.

* Post a note in the `#berkeley-cbt-ops` channel of the [UIUC PL Slack](https://prairielearn.slack.com) stating that you've made the calendar entry.

# Creating the assessment

TBD: instructions on creating the appropriate JSON file(s) for the assessment

# Deploying the assessment

`cbt-dev.berkeley.edu` is the current student-facing server.

TBD: instructions for "testing" an assessment using Docker, then deploying it on `cbt-dev`

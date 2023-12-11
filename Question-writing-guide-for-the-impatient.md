# server.py

The `generate(data)` entry point is passed a nested hash `data`.  You should fill out the following **and return the hash as the return value of this function**:

* `data["params"]`: a hash of things that need to be available for rendering `question.html` and/or available at grading time

* `data["correct_answers"]`: for question elements that have a notion of a correct answer, like `pl-number-input` and `pl-string-input`, a hash (dict) whose keys are referenced in the elements.  For example, if you have a `<pl-string-input answer-name="foo">`, you should set `data["correct_answers"]["foo"]` to the correct answer for that string input.  

The `grade(data)` entry point gets handed the same `data` hash but now `data["submitted_answers"]` contains what the student submitted. Its keys are the same as the corresponding `correct_answers` keys, so in our example above, `data["submitted_answers"]["foo"]` is whatever the student actually typed in that box.

All elements that support "correct answer" functionality are graded for you.  For elements whose contents you want to grade yourself, use `data["submitted_answers"]` to extract the answers, and fill in `data["partial_scores"][key]` with the partial-credit score (0.0 to 1.0) for getting that answer right.  The total of all partial scores for a question should be 1.0 (100%).

Debugging `server.py` is a pain; I have not been able to get the interactive debugger (`pdb.set_trace()`) to work, probably because at runtime the grading process is not connected to an interactive terminal.  The best thing I have found is to `import sys` at the top, then use `sys.stderr.write(string)` to log stuff. When running PL in development mode, the console log will be captured and shown to you when you submit a question for grading.  Another possibility is to `import logging`, then use `logging.warn("something")` and raise an exception.  This will cause a runtime error when the question is submitted for grading, but the embedded terminal display in the PrairieLearn window will show the result of the logging call.

# question.html

Regular HTML markup, interspersed with PL [elements](https://prairielearn.readthedocs.io/en/latest/elements/).

The two main required parts are `<pl-question-panel>...</pl-question-panel>`, which shows the question and collects responses, and `<pl-answer-panel>...</pl-answer-panel>`, which shows the correct answer after student submits their answer (if the assessment is so configured).

[Bootstrap](https://getbootstrap.com) is loaded, so use its standard classes for formatting things.  **Don't** use hardwired style attributes (`<div bgcolor="red">`).  **Don't** use tables to lay things out; use Bootstrap's `row` and `col` classes.  **Don't** use inline CSS stylesheets unless there is absolutely no other choice; you'll almost certainly make either an aesthetically poor choice or one that harms a11y.

[Mustache](http://mustache.github.io/mustache.5.html) can be used to dereference `params`.  If something was set up in `server.py` as `data["params"]["foo"]` then it can be interpolated in HTML with `{{params.foo}}`.  The namespace of params is flat.

You can iterate over a collection of objects.  For example, if you setup `data["params"]["anArray"]` as follows:

```python
data["params"]["anArray"] = [
  {"first": "armando", "last": "fox"},
  {"first": "dan", "last": "garcia"}
]
```

then in your template you can loop over it like this:

```html
<ul>
  {{#params.anArray}}
    <li>Full name: {{last}}, {{first}} </li>
  {{/params.anArray}}
</ul>
```

See the [Mustache docs](http://mustache.github.io/mustache.5.html) for more behaviors.

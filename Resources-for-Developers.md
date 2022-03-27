# Server info

Server questions should be asked in the `#berkeley-cbt-ops` channel of the main [UIUC Slack workspace](prairielearn.slack.com), which is monitored by [Erik Rogers](mailto:ejrogers@berkeley.edu) and others.

[Info about version of PL the `cbt-dev` server is running](https://cbt-dev.berkeley.edu/vers.txt)

The version normally matches [this repo and branch](https://github.com/cbt-sys/UCB-PrairieLearn/tree/ucb-pldev).

# Zoom Recordings and slides from team meetings (please don't distribute to people who can't access this repo)

[Slides](https://docs.google.com/presentation/d/1FD-bVeL12exQBpJVTKXMlwGvxYjCjjeCmzSoWkKNVFE/edit#slide=id.g8a9dc46297_1_0) (single deck, updated for each meeting except Kickoff)

Zoom meeting recordings:

* [2021-09-17 - Authoring questions using Faded Parsons element](https://youtu.be/F6C_hKRyGrk) by Logan Caraco
* [2021-08-02 - Adding hints to MCQs](https://studio.youtube.com/video/ZZ-1xb4Nbls/edit) by Cristian Moran and Irene Ortega
* [2021-07-21 - New drawing element enhancements](https://www.youtube.com/watch?v=fP-LLmgDBFE) by Ruben Bramasco and Gregory Litman-Navarro at CSULB
* [2021-06-21](https://youtu.be/aZo2mY5HuM4)
* [2020-09-01](https://berkeley.zoom.us/rec/share/_dBLLLbz9mNOc7fj5xnuZLYNIJ3Yeaa8gXAZ-6YJyk5wBH_I_YNr8j1WiOvMIGpb) (needs password: `6iX5Ny7@`)
* [2020-08-18](https://berkeley.zoom.us/rec/share/tcopELrz-0pIQZWX7n7ud7wHQ6v1T6a8gXUc-qFfyx1Lup-1UZOHSxcQwxiVB7OP) (needs password: `4bCNEL^@`) [Youtube link](https://www.youtube.com/watch?v=5kkQA_Dvp8s)
* [2020-08-04](https://berkeley.zoom.us/rec/share/zOYoDune7GVJG6fhth_wRIoZGqm1aaa8hykW8_Fenx6-pE--QSUt9SrVIwLfqcj9) (needs password: `529hxt0.`) [Youtube link](https://www.youtube.com/watch?v=bJV2g1tEt4Q)
* [2020-07-21](https://berkeley.zoom.us/rec/share/19JJD4HczkVIWqf_8E7wA_4aQIe5T6a82yYb_fEImEnX3Z-8FBJ4vFZA8YfkacFv) (needs password: `U1N6^h@2`) [Youtube link](https://www.youtube.com/watch?v=paH19nUYYls)
* [2020-07-07](https://berkeley.zoom.us/rec/share/osIubOHrrE9Obrfp1HH8VKUlQq7kT6a81iIdr_QLzkgAkqz97zl3cZIGQ9B7pz3X) (needs password: `3I=$lQb!`) [Youtube link](https://www.youtube.com/watch?v=6WBpRs6lPf4)
* [2020-06-23](https://berkeley.zoom.us/rec/share/6eNvcLGzyDlIR8-Qs2L0AqQfQJS9T6a823AervRbzRpjxnL-d0vZQ2Cb3I1N5URB) (needs password: `6v#!1v^X`) [Youtube link](https://www.youtube.com/watch?v=QNGyujVE9eI)
* **2020-06-09 Kickoff meeting:** [Zoom recording](https://berkeley.zoom.us/rec/share/y9EvD5vQ8lJJf5Xt6Ab9QP8-LsfKaaa80XUXrPMPyRk-Ai_QNCbCNACsTIiIfbVw) (needs password: `1w$9=.3&`), [Slides](https://docs.google.com/presentation/d/1lkTCnLFtjlihn2aES7zQAn7muV37faYI5kcIAHTxojY/edit?usp=sharing), [Youtube link](https://www.youtube.com/watch?v=f2F7xdGx3Oo)

**Note: All Zoom videos no longer exist.**

# Resources from UIUC PL team

[Mariana Silva](https://mfsilva.web.illinois.edu/)'s [quick start tutorial](https://github.com/ace-lab/pl-berkeley-dev/blob/master/Instructions-for-TAs/Starting-with-PL.md) for GSIs developing question generators. Note that some of the text is necessarily UIUC-specific.  One good development practice is to create each QG on its own branch, then use pull requests to merge it in.

* Full [PL docs](https://prairielearn.readthedocs.io)
  * Specific entries on [question generators](https://prairielearn.readthedocs.io/en/latest/question/) and [Elements](https://prairielearn.readthedocs.io/en/latest/elements/)
* [Source code for all existing PL Elements](https://github.com/PrairieLearn/PrairieLearn/tree/master/elements)

Comprehensive [PDF cheat sheet](https://coatless.github.io/pl-cheatsheets/pdfs/prairielearn-authoring-cheatsheet.pdf) for QG development


# Cross-Team Projects

* [Working Ideas for Drawing Problems](https://docs.google.com/document/d/16nWFoo0G9J7A9K_A1AGjHD0PvXpX_41Eza_sG2VXRhg/edit?usp=sharing) (Google Doc, use a berkeley address to edit)

# Creating an element? Want to have decent tests for it?

1. Write a `test()` function inside the element, following [this spec](https://prairielearn.readthedocs.io/en/latest/devElements/#element-functions)
 
2. Add a question in the directory `exampleCourse/questions/element/` that exercises all the main functionality of the element. The `pl-number-input` element has a question called `element/numberInput`, for example.

3. Add that question to the list in `tests/testExampleCourseQuestions.js` so it will be tested as part of CI.

# Additional links of interest

[Paper from UIUC stats professors](https://arxiv.org/abs/2003.06500) about creating a PL autograder for R questions.

[CS10 Team's Presentation Video](https://youtu.be/KY5RM732oTI) from Snap!Con2020 showing their progress in PL/CBT.

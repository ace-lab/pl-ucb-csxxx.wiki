# 1. Get connected to team

Make sure you're part of the `berkeley-private` channel on the [PrairieLearn Slack](https://prairielearn.slack.com).  If not, email Prof. Fox and he'll add you.

**Please use your full first and last name and a real photo** so everyone knows everyone else -- ideally on both Slack and Github, and especially if your Github username has no resemblance to your real name.

It is safe to use the `berkeley-private` channel to discuss "semi-confidential" private topics, e.g. QG content, as UIUC generally doesn't monitor that channel.

If you're unable to get your questions answered within `berkeley-private`, use the `pl-help` channel to ask (polite, well-formed, concise) questions about general QG development, using PL, etc., and the `pl-dev` channel specifically about developing new Elements or contributing to core PL development.

# 2. Review materials from 2020-06-09 kickoff meeting

* [Slides](https://docs.google.com/presentation/d/1lkTCnLFtjlihn2aES7zQAn7muV37faYI5kcIAHTxojY/edit?usp=sharing)
* [Recording of the Zoom meeting](https://berkeley.zoom.us/rec/share/y9EvD5vQ8lJJf5Xt6Ab9QP8-LsfKaaa80XUXrPMPyRk-Ai_QNCbCNACsTIiIfbVw) (needs password: `1w$9=.3&`)

# 3. Get PrairieLearn running locally

0. Install the free Docker Community Edition on your [Mac](https://docs.docker.com/docker-for-mac/install/), [Windows](https://store.docker.com/editions/community/docker-ce-desktop-windows), or Linux computer. **Windows users note:** You want the Community Edition, not the Toolbox.   Windows Home Edition doesn’t support running this, but Windows 10 Pro or Edu does. Anyone with a CalNet ID can get Windows 10 Edu from [software.berkeley.edu](https://software.berkeley.edu).
 
0. [Install PrairieLearn onto your local Docker](https://prairielearn.readthedocs.io/en/latest/installingLocal/).  **NOTE:** Follow the instructions carefully and methodically. Be particularly careful about punctuation, spaces, etc. as the Docker command lines are quite elaborate. (HINT: wherever an example suggests using `$PWD` to expand to the full path of the current working directory, if using Windows remember that the equivalent Windows-ism is `%cd%`) The first time you run PL, it will take up to 30 minutes to download and install  a _whole bunch of stuff_, so you can do other work in the background meanwhile.

0. Start PL locally (instructions still in that same doc) and visit `http://localhost:3000/pl` to access PL. In the top navbar click "Load from Disk" to load some test courses into PL. (In the future, you’ll instead be loading up your own courses and assessments.)

0. Once the load-from-disk sequence finishes, click PrairieLearn (top left) to return to main PL view. 
Under Course Instances (NOT Courses), click one of the courses, and start clicking around to look at the different questions, to get a sense of what is possible.
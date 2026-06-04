These files are used in "EPS Shared Teaching Content - Intro to Python", which we will distribute within our university on Canvas Commons. There is limited access to it, for those who are enrolled already, at this url on Canvas https://canvas.qub.ac.uk/courses/34644.
We have used numbers to map the files to the topics, based on that sequence number, so that 

- files beginning with 1 belong to topic/chapter 1, 
- files beginning with 2 belong to topic/chapter 2, etc.

Two academic staff have contributed files:
- Files in the root folder are derived from those of Dr Matt Nicholl, specifically "DSA8002: Database & Programming Fundamentals (2241_AUT)" in our Canvas, https://canvas.qub.ac.uk/courses/29362
- Files in the subfolder "Andrew" are derived from those of Dr Andrew Brown in "Introduction to Python" on Free-for-Teacher Canvas, which is temporarily disabled but was at https://canvas.instructure.com/courses/8616046

These files have then been mapped to the topics by Tadiyos (PhD student in EEECS); dividing them if necessary.

## AutoFeedback

The notebooks in the `andrew/` folder use [AutoFeedback](https://github.com/autofeedback-exercises) to provide automated feedback to students. The test code is not stored in this repo. Instead, each notebook contains a boilerplate cell that installs the tests at runtime from the companion [`tomasdore/exercises`](https://github.com/tomasdore/exercises) repo, which holds the `setup.py` and `testsrc/` structure required by AutoFeedback.

The notebooks are served to students via Google Colab using links of the form:

```
https://colab.research.google.com/github/tomasdore/STC-Intro_to_Python/blob/main/andrew/<notebook-name>.ipynb
```

These Colab links do not need to change if the test code in `tomasdore/exercises` is updated. Only if the notebooks themselves are moved or renamed would the Colab links need updating.

If you need to redirect the tests to a different fork of the `exercises` repo, update the `git+https://github.com/tomasdore/exercises.git#subdirectory=...` line in the boilerplate cell of each notebook.

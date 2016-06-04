*(DRAFT, WIP)*

## TODO

- [x] Tania & Julian meet to talk about our Unix Shell lesson plan
- [x] Julian set up a GitHub repository with a wiki for collaboration on planning
- [ ] Go over the Software Carpentry lessons for the Unix Shell
- [ ] Meet with Victor to discuss our approach
- [x] Clarify the allotted time for Unix Shell - 2 hours
- [ ] Clarify the scope of our Unix Shell curriculum
  - [ ] Decide if we want to use the same dataset as all the other modules
  - Should include pulling Andre's dataset from GitHub
  - Modify/clean this dataset using shell commands
  - Upload modified dataset to CyVerse Data Store using iCommands
  - Push modified dataset to their own GitHub repository
- [ ] Clarify the fields of study and level of knowledge of participants
  - [ ] Get the information from Uwe
  - [ ] Decide on whether we should mix people of different skill levels and different fields of study
  - Mostly biologists and biomedical research folks
  - Also some physicists and astronomy
  - Might want to give the people who already know Shell something to do
    - Katas? Advanced exercises? Helping other people?
- [ ] Decide on a goal, to make it worthwhile learning and remembering the Shell
- [ ] Think about giving/finding participants a set 'deliberate practice' exercises for them to keep their Shell skills honed
- [ ] Prepare our lesson
- [ ] Dry-run with Victor
  - Invite novices to participate as test audience member
- [ ] Talk to Naupaka
- [ ] Talk to Uwe about how to demonstrate pushing data to the CyVerse Data Store using command line tools


## Meeting Notes

Date: 2016-06-01
Attendees: Tania, Julian, Blake, Marnee

### Ideas

- 00 Introducing shell
  - Some emotional hook like Nelle's to drag them in
- 01 Files and directories: Most of this 
  - Have the Windows Explorer or Mac Finder open while moving around to help them visualize where they are
- 02 Creating things: Most of this
- 03 Pipes and filters: Maybe don't do `sort`, but `wc` might be useful
  - Neuron analogy for flow (input/output)
  - Legos analogy vs pre-built toy (for shell scripts)
  - Any other useful models/analogy?
- 04 Loops: No
- 05 Shell Scripts: Briefly
  - Swap with 06, and if there is not time for them to actually create a shell script, then just show them what one looks like, and what it can do.
- 06 Finding things: Most of this

- Split CSV up by columns, as well as by attributes (female/male)
- Search for a name
- Find a file which contains a string
- Find a file if you've forgotten where you've put it: `find . | grep titanic_data`
- Use `curl` to download data
- Swap 'Finding Things' and 'Shell Scripts'. If there is a chance of not getting to 'Shell Scripts', don't mention that they will learn it.

- Maybe skip most of the examples

### TODOs

- [ ] Watch the Unix Shell YouTube video
- [ ] Talk to Andre about our plans so we don't duplicate effort, especially data-wrangling stuff. E.g. should we teach `grep` at all?
- [ ] Does GitBash contain `curl`? Probably.
- [ ] We will most likely use the data from the SWC Shell curriculum, instead of the Titanic set
- [ ] Think about deleting `Desktop` directory from data
- [ ] Read the 'Preparing to Teach' section at <http://swcarpentry.github.io/shell-novice/instructors.html>
- [ ] Check if GitBash has the `nano` editor. Update: Blake thinks it does
- [ ] Fork the `shell-novice` repository and start editing (JP)
- [ ] Type this detailed plan up (JP)
  - Email to Victor, Blake, Marnee, Uwe & Tania
- [ ] History recorder
  - <http://software-carpentry.org/blog/2015/05/instructor-debriefing-2015-04-28.html>
  `export PROMPT_COMMAND="history 1 >> ~/Dropbox/Public/history.txt"`
  - `shellther`: <https://github.com/c-martinez/shellther>
    - Depends on this PR on Etherpad: <https://github.com/ether/etherpad-lite/pull/2914>
  


## References

- <https://github.com/resbaz/lessons/tree/master/shell>
- <http://swcarpentry.github.io/shell-novice/instructors.html>
- <http://software-carpentry.org/blog/2015/03/teaching-tips.html>
- <http://www.cs.toronto.edu/~shiva/cscb07/lectures/glass-facts-fallacies.html>
- <http://software-carpentry.org/lessons/>
- <http://swcarpentry.github.io/shell-novice/reference.html>
- <http://swcarpentry.github.io/shell-novice/>
- <http://explainshell.com/> - Very useful!
- <http://unix.stackexchange.com/questions/158689/history-list-only-successfully-run-commands>
- Shell Katas
  - <http://web.cs.sunyit.edu/~realemj/cs307/slides/CS_307_Fall_2014_03_IntroToShell.pdf>
  - <http://web.cs.sunyit.edu/~realemj/cs307/slides/CS_307_Fall_2014_EXAM_01_KATAS.pdf>
  - <http://web.cs.sunyit.edu/~realemj/cs307/slides/CS_307_Fall_2014_EXAM_02_KATAS.pdf>
  - More: <https://encrypted.google.com/search?hl=en&q=kata%20bash%20unix%20shell#hl=en&q=unix+shell+site:web.cs.sunyit.edu>
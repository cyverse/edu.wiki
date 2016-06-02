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
  - Some emotional hook like Nelle's
- 01 Files and directories: Most of this 
- 02 Creating things: Most of this
- 03 Pipes and filters: Maybe don't do `sort`, but `wc` might be useful
- 04 Loops: No
- 05 Scripts: Briefly
- 06 Finding things: Most of this

- Split CSV up by columns, as well as by attributes (female/male)
- Search for a name
- Find a file which contains a string
- Find a file if you've forgotten where you've put it: `find . | grep titanic_data`
- Use `curl` to download data

- Maybe skip most of the examples

### TODOs

- [ ] Watch the Unix Shell YouTube video
- [ ] Talk to Andre about our plans so we don't duplicate effort, especially data-wrangling stuff. E.g. should we teach `grep` at all?
- [ ] Does GitBash contain `curl`? Probably.
- [ ] We will most likely use the data from the SWC Shell curriculum, instead of the Titanic set
- [ ] Think about deleting `Desktop` directory from data
 


## References

- <https://github.com/resbaz/lessons/tree/master/shell>
- <http://swcarpentry.github.io/shell-novice/instructors.html>
- <http://software-carpentry.org/blog/2015/03/teaching-tips.html>
- <http://software-carpentry.org/lessons/>
- <http://swcarpentry.github.io/shell-novice/reference.html>
- <http://swcarpentry.github.io/shell-novice/>
- Shell Katas
  - <http://web.cs.sunyit.edu/~realemj/cs307/slides/CS_307_Fall_2014_03_IntroToShell.pdf>
  - <http://web.cs.sunyit.edu/~realemj/cs307/slides/CS_307_Fall_2014_EXAM_01_KATAS.pdf>
  - <http://web.cs.sunyit.edu/~realemj/cs307/slides/CS_307_Fall_2014_EXAM_02_KATAS.pdf>
  - More: <https://encrypted.google.com/search?hl=en&q=kata%20bash%20unix%20shell#hl=en&q=unix+shell+site:web.cs.sunyit.edu>
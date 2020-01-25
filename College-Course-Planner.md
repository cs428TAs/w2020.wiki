I like obsessively planning out my college classes way in advance. So during the first couple years of college, every time I would change majors (or consider changing majors), I would plan out all of the courses for that major in a spreadsheet that I stole from the Chemical Engineering department. This would let me compare different major  and minor combinations, or different elective combinations, and see how long it would take to graduate, etc. This is what it looked like:

![](https://gocyrus.net/collegeCoursePlanner.png)

I'm proposing making a web app to let students do this. Ideally, it would link up to BYU's course catalog and major/minor requirements database, but for this project we'd probably create our own dummy data. The web app would have a UI that is set up similarly to my spreadsheet. Students could select a major and minor, and the app would auto-fill the slots with a suggested course schedule (including GE's). Then students could click-and-drag to rearrange things as they like. On the side of the screen would be lists of electives and options for all the requirements, so students could try out different options. The app would enforce prerequisite requirements and availability constraints. They could also save different schedules, and have one of the schedules set as their official plan (so that this app could ideally replace the MyPlan functionality in BYU MyMap. In this case, it would also be visible to college advisors, so they could talk to students about their scheduling plans). 

Realistically, there is probably more here than we could complete in a semester, but it would be fun to at least get the skeleton working. This is an app that I definitely would have used in real life, and I think it would be cool to make something that I think is useful, and hopefully other students would think its useful as well.

## Proposed User Experience
* Ability to choose a major
  * Stretch goals: multiple majors and minors
* Ability to add/remove semesters
* Autofill courses into a 4-5 year schedule

## Team Members
* **Jacob Cho** - Project Manager/Quality Assurance
* **Blaine Johnson** - Chief Architect/Backend Architect
* **Tyler Willis** - Backend Developer
* **David Hafen** - Backend Developer
* **Kailean O'Keefe** - Frontend Architect
* **Jeremy Rees** - Frontend Developer
* **Carson Hinckley** - Frontend Developer

## Organization Chart
![](https://dev.blainejohnson.name/img/CS428OrgChart.png)

## Status Reports
[Status Report 1](https://docs.google.com/spreadsheets/d/1GWiHyJd9N2KgNlR5KdokrcXd39wOCTkWP3WUUKVP4Jc/edit?usp=sharing)
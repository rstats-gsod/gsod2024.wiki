# Cookbook for CRAN Package Maintainers - The R Project  
_Your proposal title should be short and specific. "Update ORGNAME Contributor Guide" is a good proposal title. "Documentation Improvements" is too vague; "Update Sections 5,7,23,99 of Contributor Guide, Create FAQ, and Create Style Guide" is too long._

## About your organization
_In this section, tell us about your organization or project in a few short paragraphs. What problem does your project solve? Who are your users and contributors? How long has your organization or project been in existence? Give some context to help us understand why funding your proposal would create a positive impact in open source and the world._

The R Project maintains and develops [R](https://www.r-project.org/), an integrated suite of software facilities for data manipulation, calculation, and graphical display. R is available under the GNU General Public License (first major release in the year 2000). There are thousands of add-on packages available through the [Comprehensive R Archive Network (CRAN)](https://cran.r-project.org/), extending the core functionality of R to cover a wide range of tools for modern data science. 

R is used by millions worldwide across academia, industry, government, and the non-profit sector. It is especially widely used in life, earth, and social science research; finance, healthcare, retail, manufacturing, and the public sector. 


## About your project

### Your project's problem
_Tell us about the problem your project will help solve. Why is it important to your organization or project to solve this problem?_

The [CRAN Team](https://cran.r-project.org/CRAN_team.htm) often see the same issues cropping up in package (re-)submissions to CRAN. The solution may be documented in the [Writing R Extensions](https://cran.r-project.org/doc/manuals/R-exts.html) manual or the [CRAN Repository Policy](https://cran.r-project.org/web/packages/policies.html), however, it may take package maintainers some time to work out how to fix their package. For new submissions, this can mean a long delay in getting a nearly finished package onto the official repository. For re-submissions, maintainers may miss the deadline set by the CRAN Team to fix the package, meaning a package can be temporarily or permanently archived, affecting users.

## Your project's scope
_Tell us about what documentation your organization will create, update, or improve. If some work is deliberately not being done, include that information as well. Include a time estimate, and whether you have already identified organization volunteers and a technical writer to work with your project._

This project will create a "cookbook style" problem and solution documentation that directly documents how to fix common issues, making it easier for maintainers to respond to feedback from the CRAN Team.

Project tasks include:
* Gathering data from recent CRAN (re-)submissions to identify common issues.
* Setting up scaffolding for the documentation, e.g. with Bookdown/Quarto.
* Identifying any existing documentation that can be referenced in writing solutions.
* Writing new documentation in easy to navigate problem/solution format.
* Sharing with the community of package maintainers and revising in the light of feedback.
* Integrating with the CRAN Team's workflow for submissions.

Work that is out-of-scope for this project:
* Extensive re-writes of material in the Writing R Extensions manual or the CRAN Repository Policy - the new documentation should complement rather than replace these resources.

We have two strong technical writing candidates for this project, one is currently working as a part-time assistant on the CRAN Team with responsibility for handling CRAN submissions and the other is a data science consultant with substantial cross-functional experience including project management, CRAN package development and technical documentation writing. Although the CRAN assistant is a student, they bring knowledge and experience that is vital for this project's success and will be key to incorporating the documentation into the workflow for handling CRAN submissions. By pairing them with an experienced consultant, we believe the project will generate useful and high quality documentation. 

The writers will benefit from the mentoring and advice of a steering committee with expertise in CRAN package development and technical writing:

 - [Heather Turner (@hturner)](https://github.com/hturner): member of the R Foundation, former R Journal Editor, maintainer of 4 CRAN packages, has run several workshops on R package development.
 - [Bettina Grün (@bettinagruen)](https://github.com/bettinagruen): member of the R Foundation, Journal of Statistical Software Editor-in-Chief, former R Journal Editor, maintainer of 5 CRAN packages, manager of the two assistants on the CRAN Team working on CRAN submissions.
 - [gwynn gebeyehu (@nzgwynn)](https://github.com/nzgwynn) data scientist, former lecturer and academic researcher, has experience of technical writing for range of audiences. R user for over 10 years with package development experience.

We estimate that this work will take seven months to complete. The technical writers will be hired over staggered periods, with the Junior Writer (CRAN assistant) working 150 hours over May to October and the Senior Writer/Project Manager working 16 hours a month from June to November.

## Measuring your project's success
_How will you know that your new documentation has helped solve your problem? What metrics will you use, and how will you track them?_

This project will be a success if it expedites the time it takes for package maintainers to solve common problems, clearing the pathway for CRAN acceptance and reducing repeat problems.

We would consider the project successful if:
* The documentation covers at least the top 10 issues identified by the CRAN Team.
* Website analytics show that the documentation is being viewed by people outside the GSoD project team.   
* Documented problems occur less frequently as package maintainers proactively check against these issues.
* The CRAN Team begin to directly link to documented problems/solutions when package (re-)submissions are rejected.

## Timeline
_How long do you estimate this work will take? Are you able to breakdown the tech writer tasks by month or week?_

The project itself will take approximately seven months to complete. As we already have technical writers in mind, we expect to be able to start quickly on prioritising issues to document, then spend the bulk of the time working on the documentation itself.

|Dates	| Action Items  | People|
|-------|---------------|-------|
|April 10, 2024	- April 30, 2024| Finalising agreements with technical writers| Admin, writers |
|May 1, 2024 - May 31, 2024| Gathering data on common issues, prioritising | Junior writer, mentors |
|June 1, 2024 - August 9, 2024| Create first version of documentation | All |
|August 10, 2024 - October 30, 2024| Test with package maintainers and CRAN Team, update based on feedback | All |
|November 1, 2024 - November 30, 2024| Release second version of documentation, write case study, promote within R community | Senior writer, mentors |

## Project budget

| Budget   item                 | Amount | Running Total | Notes/justifications                                         |
|-------------------------------|--------|---------------|--------------------------------------------------------------|
| Junior writer                 | 4500   | 4500          | Undergraduate with critical knowledge in high-income country |
| Senior writer/project manager | 9600   | 14100         | Experienced consultant in high-income country                |
| Volunteer stipend             | 500    | 14600         | Only 1 stipend required                                      |
| Support to attend [useR! 2024](https://events.linuxfoundation.org/user/register/#registration-rates) and [R Dev Day](https://contributor.r-project.org/r-dev-day-plus-2024/)  | 400    | 15000         | We will cover early-bird registration and travel support for the Junior Writer to attend useR! 2024 and the satellite R Dev Day. This is a unique opportunity to meet other members of the project team in person and to gather early feedback on the project from senior CRAN Team members and CRAN package maintainers |

## Additional information
_Include here any additional information that is relevant to your proposal._
_* Previous experience with technical writers or documentation: If you or any of your mentors have worked with technical writers before, or have developed documentation, mention this in your application. Describe the documentation that you produced and the ways in which you worked with the technical writer. For example, describe any review processes that you used, or how the technical writer's skills were useful to your project. Explain how this previous experience may help you to work with a technical writer in Google Season of Docs._
_* Previous participation in Google Season of Docs, Google Summer of Code or others: If you or any of your mentors have taken part in Google Summer of Code or a similar program, mention this in your application. Describe your achievements in that program. Explain how this experience may influence the way you work in Google Season of Docs._

**Previous experience with technical writers or documentation:** Heather Turner, a member of the Steering Committee, co-mentored a project funded by the R Foundation that produced the initial version of the [R Dev Guide](https://contributor.r-project.org/rdevguide/). The project took place over 3 months, with the co-mentors (based in the UK and the US) meeting the technical writer (based in India) for 30 minutes each week to discuss the documentation plans and advise on content. The project benefited from the input of a wide group of volunteers belonging to the R Contribution Working Group. Co-mentors or volunteers reviewed pull requests to the documentation and provided additional support through the R-devel Slack workspace. We anticipate similar participation from the community in this project. The Steering Committee have a wealth of experience related to technical documentation, including writing documentation for R packages published on CRAN, contributing content for the R Project website, editing the R Journal and Journal of Statistical Software, and authoring teaching materials on data science and R programming, including R package development.

**Previous participation in Season of Docs, Google Summer of Code, or others:** The R Project participated in [Google Season of Docs 2021](https://github.com/rstats-gsod/gsod2021/wiki/GSOD-2021-Case-Study) and [Google Season of Docs 2022](https://github.com/rstats-gsod/gsod2022/wiki/GSOD-2022-Case-Study), in the first case creating a [knowledgebase](https://rconf.gitlab.io/userknowledgebase/main/) and [information board](https://rconf.gitlab.io/userinfoboard/) for the useR! conference and in the second case extending and improving the [R Dev Guide](https://contributor.r-project.org/rdevguide/). These outputs are serving their intended purpose well, in supporting the organizers of useR! and novice contributors to R, respectively, and they continue to be maintained. We have based the current proposal on our experience from those projects. For example, we have found that working with two technical writers helps to mitigate issues that can arise with individual writers affecting their ability to deliver. The Steering Committee structure helps to ensure documentation is reviewed as it is developed. After the first project we put web analytics in place to help measure the impact of web-based documentation. The R Project has also participated as a Google Summer of Code (GSoC) organization every year since 2008. We typically have around 20 student projects, with a low failure rate and many students remaining engaged with the community. The person we have in mind for the Senior Writer role was a Google Summer of Code 2015 participant.


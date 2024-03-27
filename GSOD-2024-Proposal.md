# Cookbook for CRAN Package Maintainers - The R Project  
_Your proposal title should be short and specific. "Update ORGNAME Contributor Guide" is a good proposal title. "Documentation Improvements" is too vague; "Update Sections 5,7,23,99 of Contributor Guide, Create FAQ, and Create Style Guide" is too long._

## About your organization
_In this section, tell us about your organization or project in a few short paragraphs. What problem does your project solve? Who are your users and contributors? How long has your organization or project been in existence? Give some context to help us understand why funding your proposal would create a positive impact in open source and the world._

The R Project maintains and develops [R](https://www.r-project.org/), an integrated suite of software facilities for data manipulation, calculation, and graphical display. R is available under the GNU General Public License (first major release in the year 2000). There are thousands of add-on packages available through the [Comprehensive R Archive Network (CRAN)](https://cran.r-project.org/), extending the core functionality of R to cover a wide range of tools for modern data science. 

R is used by millions worldwide across academia, industry, government, and the non-profit sector. It is especially widely used in life, earth, and social science research; finance, healthcare, retail, manufacturing, and the public sector. 


## About your project

### Your project's problem
_Tell us about the problem your project will help solve. Why is it important to your organization or project to solve this problem?_

The [CRAN Team](https://cran.r-project.org/CRAN_team.htm) often see the same issues cropping up in package (re-)submissions to CRAN. The solution may be documented in the [Writing R Extensions](https://cran.r-project.org/doc/manuals/R-exts.html) manual or the [CRAN Repository Policy](https://cran.r-project.org/web/packages/policies.html), however, it may take package maintainers some time to work out how to fix their package. For new submissions, this can mean a long delay in getting a nearly finished package onto the official repository. For re-submissions, maintainers may miss the deadline set by CRAN to fix the package, meaning a package can be temporarily or permanently archived, affecting users.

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

We have two strong technical writing candidates for this project, one is currently working as a part-time assistant on the CRAN Team with responsibility for CRAN submissions and the other is a data science consultant with substantial cross-functional experience including project management, CRAN package development and technical documentation writing. The writers will benefit from the mentoring and advice of a steering committee with expertise in CRAN package development and technical writing:

 - [Heather Turner (@hturner)](https://github.com/hturner): member of the R Foundation, former R Journal Editor, maintainer of 4 CRAN packages, has run several workshops on R package development.
 - [Bettina Grün (@bettinagruen)](https://github.com/bettinagruen): member of the R Foundation, Journal of Statistical Software Editor-in-Chief, former R Journal Editor, maintainer of 5 CRAN packages, manager of the two assistants on the CRAN Team working on CRAN submissions.
 - [gwynn gebeyehu (@nzgwynn)](https://github.com/nzgwynn) data scientist, former lecturer and academic researcher, has experience of technical writing for range of audiences. R user for over 10 years with package development experience.

We estimate that this work will take sevenca months to complete, with the technical writers working part-time. [Add total hours later]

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
### General guidelines
_* You can include your budget in your proposal, or as a separate link. If your budget is fewer than ten items, we recommend including it in your proposal._
_* All budgets should be in US dollars. We expect grants to range from US000 to US5000; if your project is outside of that range, provide additional information to justify your budget._
_* We expect the bulk of your budget (60-70% minimum) to be allocated to the technical writer working on your project. We recommend budgeting on a per-project basis wherever possible._
_* We expect open source projects to use open source tools whenever possible; if your project absolutely requires funds for proprietary software licenses or support, include a justification for the amount._
_* Other possible expenses include: _
_* Design work to create branding, logos, templates, or other design assets for your documentation site_
_* Minimal amounts (<US00) for project swag (t-shirts or stickers for your participants). If you use the Google Season of Docs logo, it must be accompanied by your project or organization logo or name. Your swag may not use the name Google._
_* Minimal stipends for volunteers who take on considerable mentorship or guidance roles in the project (we recommend no more than 00 per volunteer, please)_
_* Downstream donations to other open source projects should be no more than 10% of your budget total._
_* Include other budget items as needed, along with justification for the amount sought. Expense justifications should highlight how the expenditure will contribute to the success of the project as a whole._

### Sample budget
| Budget item     | Amount     | Running Total | Notes/justifications  |
|-----------------|------------|---------------|-----------------------|
| Technical writer 1: general development workflow |  4500  |  4500  | Experienced technical writer from lower-middle-income country    |
| Technical writer 2: case studies and structural issues |  4500  |  9000  | Experienced technical writer from lower-middle-income country |   
| Project manager: direct and review updates to the documentation| 3000 | 12000 |  Experienced technical writer/contributor from high-income country    |
| Volunteer stipends | 1000 | 13000 | Only 2 volunteer stipends required |
| Donations in lieu of stipend | 1000 | 14000 | Donations to R-Ladies and Minorities in R in lieu of volunteer stipends |
| Admin | 840 | 14840| 3% payment processing fees on incoming and outgoing payments |

## Additional information
_Include here any additional information that is relevant to your proposal._
* Previous experience with technical writers or documentation: If you or any of your mentors have worked with technical writers before, or have developed documentation, mention this in your application. Describe the documentation that you produced and the ways in which you worked with the technical writer. For example, describe any review processes that you used, or how the technical writer's skills were useful to your project. Explain how this previous experience may help you to work with a technical writer in Google Season of Docs.
* Previous participation in Google Season of Docs, Google Summer of Code or others: If you or any of your mentors have taken part in Google Summer of Code or a similar program, mention this in your application. Describe your achievements in that program. Explain how this experience may influence the way you work in Google Season of Docs.


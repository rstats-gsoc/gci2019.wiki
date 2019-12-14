## Overview of appropriate tasks

The project ideas need to be small tasks (each doable in a few hours) suitable for high school students. Some appropriate ideas (with links to more detailed descriptions on the Common Task Info page):
- closing issues
- fixing simple bugs
- translation! https://developer.r-project.org/Translations30.html
- updating documentation
- [pkgdown](https://github.com/rstats-gsoc/gci2019/wiki/Common-Task-Information#creating-pkgdown-docs): setting up pkgdown web pages for projects that don't already have it
- [CI+badges](https://github.com/rstats-gsoc/gci2019/wiki/Common-Task-Information#ci-setup--badges): setting up CI and badges for projects that don't already have it

Some ideas which are NOT appropriate include:
- developing new R packages from scratch. 
- setting up sample R packages with specific functions [which can be done in 1-2 days]
- anything else that takes a whole day or more.

Mentor responsibilities are listed on
https://developers.google.com/open-source/gci/help/responsibilities#mentor_responsibilities

## Tasks list

TODO https://developers.google.com/open-source/gci/help/org-sample-tasks

- Find issues which are labeled as beginner-task, and fix/close them.
  - 6 in [data.table](https://github.com/Rdatatable/data.table/issues?q=is%3Aopen+is%3Aissue+label%3Abeginner-task) as of 16 Oct 2019.
  - https://github.com/search?p=2&q=is%3Aopen+is%3Aissue+label%3Abeginner+language%3AR+state%3Aopen&type=Issues
  - other packages?
- Find packages without pkgdown web sites, and make them.
  - https://github.com/tdhock/penaltyLearning
  - https://github.com/tdhock/PeakSegOptimal
  - https://github.com/tdhock/PeakSegDP
  - https://github.com/tdhock/PeakSegJoint
  - https://github.com/tdhock/PeakSegPipeline
  - https://github.com/tdhock/PeakSegDisk
  - https://github.com/tdhock/animint2
  - https://github.com/tdhock/namedCapture
  - https://github.com/tdhock/directlabels
  - https://github.com/tdhock/nc
  - https://github.com/tdhock/WeightedROC
- Fix CRAN packages with WARN, e.g.
  - https://cloud.r-project.org/web/checks/check_results_re2r.html, e.g. solaris warnings should be easy to fix by moving unicode text to inst/extdata/file_with_unicode.txt
  - https://cloud.r-project.org/web/checks/check_results_Segmentor3IsBack.html
- Add URL/BugReports to DESCRIPTION file of R packages that are on github, e.g.
  - https://github.com/tdhock/PeakSegOptimal
  - https://github.com/tdhock/PeakSegDP
  - https://github.com/tdhock/PeakSegJoint
  - https://github.com/tdhock/directlabels
  - https://github.com/tdhock/WeightedROC
- Setup linux/mac/windows CI + code coverage + code_quality + other badges in README. 
  - https://github.com/tdhock/penaltyLearning only has travis/linux CI
  - https://github.com/tdhock/PeakSegOptimal only has travis/linux CI
  - https://github.com/tdhock/PeakSegDP only has travis/linux CI
  - https://github.com/tdhock/PeakSegJoint only has travis/linux CI
  - https://github.com/tdhock/PeakSegPipeline only has travis/linux and appveyor/windows CI
  - https://github.com/tdhock/PeakSegDisk only has travis/linux and appveyor/windows CI
  - https://github.com/tdhock/animint2 only has travis/linux CI
  - https://github.com/tdhock/namedCapture only has travis/linux CI and code coverage
  - https://github.com/tdhock/directlabels only has travis/linux CI
  - https://github.com/tdhock/nc only has travis/linux CI and code coverage
  - https://github.com/tdhock/WeightedROC only has travis/linux CI and code coverage

- add license to DESCRIPTION
- bug triage
- build package on their computer.
- artwork/badge
- write a blog post for rweekly or r-bloggers
- test for increasing code coverage.
- animint2 manual post rendered Rmd or gist
- MRE?
- migrate a github repo to gitlab? tutorial here https://blog.methodsconsultants.com/posts/developing-r-packages-with-usethis-and-gitlab-ci-part-ii/
- translate github-centric R tutorials to gitlab, https://www.google.com/search?q=using+github+with+r https://www.google.com/search?q=using+travis+with+r 
- Draw a cheatsheet ex https://github.com/Rdatatable/data.table#cheatsheets 

- Restructure package and documentation (NEED TO BE MORE SPECIFIC)
  - https://github.com/avinashbarnwal/Momentum-Strategy

- Run example code provided within package documentation and report errors through issue reporting
  - https://github.com/vijaybarve/bdvis
  - https://github.com/vijaybarve/taxotools

- Provide documentation (in README pages) of all the tools (and their web links) used to build and deploy the following:
  - https://github.com/benubah/r-community-explorer
  - https://github.com/RConsortium/project-analysis

- RC
  - Add latitude and longitude columns with corresponding values to the CSV file - https://github.com/RConsortium/project-analysis/blob/master/data/events.csv
  - Generate a GeoJSON data file from this updated CSV
  - Create a leaflet map with this data
  - Create a heatmap / density map with this data
  - Curate a CSV of all [RC working groups](https://www.r-consortium.org/projects/isc-working-groups)
  - Generate a list of all R-Hub platforms in a CSV file
  - Add text and hyperlink for the most recent quarterly reports of ISC projects on [this dashboard](https://rconsortium.github.io/project-analysis/isc.html)

- R Community Explorer
  - Write code that reads this [CSV file](https://raw.githubusercontent.com/benubah/r-community-explorer/master/docs/data/rugs.csv) and extract groups that were created between July and September 2019
  - From the selected data above provide answers to the questions: How many groups were created in each month? How many groups were created between July and September? 
  - More answers to be provided from the above selected data are: What is the total number of members in all these groups? How many of these most recent groups have had a past event? How many of these groups are R-Ladies groups? In what countries are these groups located?
  - Write code that reads this [CSV file](https://jumpingrivers.github.io/meetingsR/groups.csv), remove all those records that contain the string, "https://www.meetup.com/" in the 5th column and save the rest in a new CSV file.
  - Add latitude and longitude columns with corresponding values to the new CSV file generated above.
  - Generate a GeoJSON data file from this new CSV file
  - Curate all [PAST SatRday events](https://satrdays.org/events/) in a CSV file on GitHub with latitude and longitude data 
  - Generate a GeoJSON data file from this curated CSV file for satRdays
  - Add hyperlinks to profiles of the Global Leadership Team and Global Team for R-Ladies on [this dashboard](https://r-community.github.io/user-groups/rladies.html)
  - Add missing profiles for R-Ladies Global Team Members on [the dashboard](https://r-community.github.io/user-groups/rladies.html)
  - Design a logo for R Community Explorer


- R-Hub: Use the [cranlogs](https://github.com/r-hub/cranlogs.app) API to obtain summaries of R/package downloads
  - Total R downloads for 2018 and 2019
  - Total R package downloads for 2018 and 2019
  - Total R package downloads Half-yearly (Jan-Jun, Jul-Dec) 2018 and 2019
  - Combine this data and past available data into a CSV or JSON data store

- StackOverflow: Use the [StackOverflow Data Explorer](https://data.stackexchange.com/stackoverflow/queries) to perform  the following queries related to R:
  - Number of StackOverflow questions tagged R in 2018 and 2019
  - Page View count for StackOverflow questions tagged R in 2018 and 2019
  - Answer count for StackOverflow questions tagged R in 2018 and 2019
  - Comment count for StackOverflow questions tagged R in 2018 and 2019
  - Combine this data and past available data into a CSV or JSON data store

Mentors:
- Toby Dylan Hocking, toby.hocking@r-project.org, https://github.com/tdhock
- Benaiah C. Ubah, ubah.ben22@gmail.com, https://github.com/benubah
- Avinash Barnwal, avinashbarnwal123@gmail.com, https://github.com/avinashbarnwal
- John C. Nash, nashjc@uottawa.ca, https://github.com/nashjc
- Vijay Barve, vijay.barve@gmail.com, https://github.com/vijaybarve
- Sunny Dhoke, sunnydhoke22@gmail.com, https://github.com/sunn-e
- Vivek Kumar, kr.vivek.ab@gmail.com, https://github.com/vivekktiwari
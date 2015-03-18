# GSoC proposal for Ruby organization (Sidekiq)

## Student Information
* **Name:** Anton Davydov
* **Email:** antondavydov.o@gmail.com
* **Telephone:** +79686638128
* **Time zone:** Moscow Time Zone (UTC+03:00)
* **Source control username:** https://github.com/davydovanton
* **Twitter:** @anton_davydov ( https://twitter.com/anton_davydov )
* **Home Page:** http://davydovanton.github.io (only russian)
* **Blog:** http://davydovanton.github.io ( if necessary - I can start another blog about my experiences on GSoC )
* **In the case of my disappearance to contact my boss. Contact Information:** name: Dmitry, phone: +79263632464, email: dima@dointeractive.ru
* **Other personal information you think we would find relevant:** I am  a ruby on rails and js developer, student, in my spare time I try to learn something new or write to opensource (for example this year I created 13 PR to rails with documentation updates https://github.com/rails/rails/pulls?q=is%3Apr+is%3Aclosed+author%3Adavydovanton)

## University Information
* **University:** Bauman Moscow State Technical University, http://www.bmstu.ru/en/
* **Major:** Design and manufacture of composite materials
* **Current Year and Expected Graduation date:** I'm the 3rd year student. I'll finish my university in 2016.
* **Degree:** BSc

## Project Proposal Information
### Proposal Title
Sidekiq: Improve Job and Worker Metrics

### Proposal Abstract:
Creating a plugin for displaying full information and statistics about workers and jobs in sidekiq web ui.

## Benefits to Community
Any developer wants to see maximum information about his products and he doesn't want to waste time checking logs on a remote server. Unfortunately current version of web ui doesn't let you find out necessary details. For example you can't see average job runtime or see the chart with passed and failed jobs for each worker. That's why I believe that this project will be of great benefit to me and community.

### Proposal Detailed Description
Sidekiq and sidetiq gems are always included in projects at my work. There are also projects connected with microfinance and credit where sidekiq workers check loans and perform calculations. That's why we need accurate and complete information about everything what's going on with sidekiq workers and jobs. Standard sidekiq web ui didn't work well for us, as required gems weren’t found, that’s why it was decided to write our own variant. I am highly interested in this project as I've seen how the same idea had been implemented in ruby organization.

At this moment I've created simple app prototype which displays two charts containing information about each worker (passed and failed charts). Application also has a table displaying every worker which contains following columns:
![img](https://cloud.githubusercontent.com/assets/1147484/6548107/43312b5a-c5ff-11e4-9e30-5e75a2dcbd6a.jpg)
![img](https://cloud.githubusercontent.com/assets/1147484/6653660/b3e502bc-caab-11e4-8be6-d839f5a7c79c.jpg)
I've also created a  worker page where you can see the part of the log for the current worker
![img](https://cloud.githubusercontent.com/assets/1147484/6493614/df527a92-c2cc-11e4-8b80-31c79c4d5aca.jpg)

Currently I have got a general plan which I'm going to follow:
1. Add option for not default log file url
2. Add custom assets
3. Improve log UI
4. Create a log search
5. Add maximum runtime column to the main table
6. Enable day, week, month, 3 months  data display
7. Realtime chart with more information (worker name, started at, runtime, etc.) like as it is shown on the root page
8. Filtering in realtime chart
9. Code refactoring and adding missing tests
10. Writing basic documentation

I'm open to any ideas and requests which developers would like see in this project within set time-frame.

## Schedule of Deliverables
I expect that the final version of the program will include:
* 4 charts (two static charts for passed and failed jobs and two realtime charts for passed and failed jobs) with detailed description.
* Table with all necessary information about workers
* Possibility of changing time interval for displaying information
* Page for each worker with a worker log
* Test coverage not less than 80%
* Minimum documentation

Staring on April 27, when Google announces the accepted students, the whole available time of GSoC is about 16 weeks. Accordingly, my planned schedule is:

Week 1 - Week 3:  Create a log search
Week 3 - Week 4: Add maximum runtime column to the table
Week 4 - Week 7:  Start my work to enable day, week, month, 3 months data display (any time period flexible display would be perfect)
Week 7 - Week 11: Realtime chart with more information (worker name, started at, runtime) like as it is shown on the root page
Week 11 - Week 14: Filtering in realtime chart
Week 14 - Week 16: Code refactoring and adding missing tests.  Writing basic documentation 
*Note these are approximated schedule. Please allow minor adjustments (within 3 to 4 days) according to the actual project status.*

## Why are you well suited to perform this project?

I'm very bright and I learn quickly and I want to make projects succeed. I act professionally and I take my work seriously. I'm good at working in a team. Besides I have the necessary programming skills.
Apart from mentioned above, I have opensource and production projects experience and I'm really interested in the completion of the project

## Other Schedule Information
I have exam session from June 5 to June 25 that's why I won't be available during this period.

## Links
1. Link to Project idea - https://github.com/rubygsoc/rubygsoc/wiki/Ideas-List#historical-job-metrics
2. My github repository with code - http://github.com/davydovanton/sidekiq-history
3. Testing heroku rails application with my gem - http://sidekiq-history-gem.herokuapp.com/sidekiq/history 
4. My persanal projects on github - https://github.com/davydovanton?tab=repositories
5. If it is necessary - I can show my job code (now it is in private github repositories)

## Post Scriptum
1. The original pattern was taken from this discussion - https://groups.google.com/d/msg/rubygsoc/HpDd-xVuDIk/RjCqQEW8cR0J
2. The text in the markdown can be found here - https://github.com/davydovanton/sidekiq-history/wiki/GSoC-proposal-for-Ruby-organization-(Sidekiq)
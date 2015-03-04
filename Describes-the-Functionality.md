# Plans
## Background:
1. Create `tracking: false` option thanks to which the worker is the story will not be shown on web page

## Frontend:
### On `/history` page
1. Realtime update table
2. show workers information for 1 day, 1 week, 1 month, etc
3. `show only` select with passed, failed, worker names, etc options
4. in table each worker name is link to `/history/worker-id` page

### On page `/history/worker-id`
1. normally decorated stactrace for failed workers
2. All characteristics for current worker
3. `Perform` button for this worker *(Needs discussion)*

# Pages design prototype
![main](https://raw.githubusercontent.com/davydovanton/sidekiq-history/master/images/main-page.jpg)
![worker](https://raw.githubusercontent.com/davydovanton/sidekiq-history/master/images/worker-page.jpg)
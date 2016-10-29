## Features

### Create Jobs:
* New Periodic job
* New On-Demand job
* New Interactive job

### Modify Jobs:
* Update/Replace periodic job(s)
* Update/Replace on-demand job(s)
* Delete periodic jobs(s)
* Delete on-demand jobs(s)
* Modify periodic job schedule
* Change job type

### Job Status:
* Name, version, path
* Job type
* List of job versions (table format with update ts)
* Link to results (csv, xcel, json etc) - table format with run-id, duration and ts
* Success, Failure, In-progress (link)
* Stop/Restart/Start Operations
* Time taken to run the job (start/end time) (average, max, min)
* Logs (file, dir, zip)
* Spark cores consumed
* Run schedule (read-only calendar control past/future)

### Metrics:
#### Service Metrics:
* Total Sparkle nodes
* Sparkle cluster info
  * Sparkle nodes table (address/name, health, size)
* Cassandra cluster info
  * Cassandra nodes table (address/name, health, size)
* Spark Cluster info
  * Spark nodes table (address/name, health, size)

#### Job Metrics:
* Total jobs scheduled
* Total jobs executed
* Total jobs succeeded
* Total jobs failed
* Total jobs in-progress
* Activity charts (all job types, day vs count)
* Activity charts (all job types, day vs time taken)

### Settings:
* Max versions to keep
* Max results to save (for On-demand, interactive)
* Export to S3
* Default landing page

### Admin Settings:
* Invite user(s)
* Remove user(s)
* Max cores for each job
* Stop jobs (all/by-type/by-run-id)
* Toggle Admin rights

### User Profile:
* Name (Admin/Member)
* Email
* Picture/Avatar
* Title
* BU/Org
* Last login
* Change password
* Delete user
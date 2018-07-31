### JSON keys for job definition:

id = String. Required. The unique id of the job

name = String. Required. The name of the job

path = String. Required. The path/folder where the job is located

scheduled_start_time = String. Required. The time at which the job is scheduled to run. Format HH:mm:ss.

check_interval = Number. Optional. Default "60000". When the job waits for another job to finish, the number of seconds to wait until a check if the other job has finished is made.

max_check_intervals = Number. Optional. Default "10". The number of checks to be done when waiting for a dependent job to finish.

depends_on_job = String (Array). Optional. The id's of jobs that the job depends on to be finished before the job can start.

parameters = String. Optional. Parameter(s) that have to be passed to the ETL job.

log_level = String. Optional. Default "Basic". The log level to run the ETL job.

run_reports = Boolean. Optional. Default "false". Indicator if reports should be generated after the ETL job has finished.

reports = String (Array). Optional. The id's of reports to generate after the ETL job has finished.

### Server variables

server.port = String. Optional. Default "9000". Port on which the server is started/listening

folder.logs = String. Optional. Folder where the logs are stored if the folder does not exist, it is created on server startup

jobs.filename = String. Required. File from which the job definitions are read

script.name = String. Required. Script which is invoked for all processes
script.folder = String. Required. Folder where the script is located

env.`<`env variable name`>` = String. Optional. Add generic environment variables that will be passed to the processes. Specify the environment variables as: env.`<`key`>`=`<`value`>` pairs

### Dynamic Date variables

When an ETL job is run and it uses parameters with date values, then you normally do not want to hardcode the date values - date values are typically dynamic. E.g. if you have a parameter [month] that is passed to the job, you need a way of specifying "this month", "next month" or "previous month". So whenever the job runs, it runs for the correct month.

You can specify dynamic date values in the parameters section of the job definition json file. Instead of hardcoding the month like this:

"parameters": {"jobnumber": "12"}

...you can use a dynamic parameter value:

"parameters": {"jobnumber": "${month:-1}"}

The program will calculate in this example the previous month from this and run the ETL job with this value. The second part of the variable (after the colon) defines the offset number from the current date. If you skip the offset number (and the colon) the program will calculate the value for the current date:

"parameters": {"jobnumber": "${month}"}

Possible dynamic values are:

${year}

${month}

${day}

${hour}

${minute}

${week}

Here are some more examples:

${year:2} = two years in the future

${day:1} = tomorrow

${week:-42} = fourtytwo weeks ago







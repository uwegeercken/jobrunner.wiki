JSON keys for job definition:

id = String. Required. The unique id of the job
name = String. Required. The name of the job
path = String. Required. The path/folder where the job is located
scheduled_start_time = String. Required. The time at which the job is scheduled to run. Format HH:mm:ss.

	"check_interval": 3000,

	"max_check_intervals": 5,
	"parameters": {"jobnumber": "1","test": "xx"},
	"log_level": "Minimal",
	"run_reports": true,
	"reports": [
	]
}

`


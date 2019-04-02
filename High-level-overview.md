The core entity in the downloader is the `Job` which represents a download requested by a client.
After a download request is received by the API, a Job with a random id is created in Redis. This job holds all info about this specific download during its lifetime in the downloader.

This job is then pushed in a queue, holding all pending jobs for a specific aggregation, which is consumed by the processor.

The processor tries to download the requested file (3 times before it marks the job as failed permanently) and after reaching a terminating state (`SUCCESS` or `FAILED`) it pushes the job to the Callback queue
which will eventually be consumed by the Notifier. The Notifier performs a callback to the specified URL. If the callback succeeds the job is deleted from Redis and the associated file is deleted after it has been downloaded by the client.
If the callback fails an alert is fired & the job is kept in redis for further investigation.
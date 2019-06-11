# Submission of data (app->backend)

1. The app writes each form instance answers into a JSON file.
1. The JSON file is then packed into a zip file.
1. The zip file is stored in the S3 bucket, /devicezip folder, using the awsXxx credentials.
1. Any media files are stored in the /images folder.
1. The app then triggers the ingestion process by calling GET /processor?action=submit&formID=nnnn&fileName=5174ef3c-f2ba-4a32-a4f6-b2ad7d82d0ce.zip{+device-identifying info}
1. ProcessorServlet checks that the formID exists, and forks to a task (on the default queue) at /app_worker/task?action=processFile&filenName=xxxx{+device-identifying info}
1. TaskServlet tries to fetch and extract the file from the zipfile. If that fails, it will retry 7 times at 20-second intervals.
1. A DeviceFile entity is created in the DS, and the answers are parsed.


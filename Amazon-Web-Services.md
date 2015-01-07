### Install CLI
`pip install awscli`

To interact with AWS on your local environment you will need to set up an AWS account.
###Create AWS Account

1. Sign in at [Amazon AWS](http://aws.amazon.com/)
1. Click on your name in the top right, and select security credentials.
1. Select users.
1. If there are no users create a new user.
1. Click show user security credentials
1. Copy the security credentials into the .ENV
1. Go to the AWS console and create a new bucket.
1. Build a bucket with the same prefix as the BUCKET_PREFIX variable inside the s3.js file.

### uploading data via curl
Before:

1. edit `SchemaController` to assign `userID` from `request.params.userID`
1. remove the call to `userController.checkAuth` from the middleware: `app.use("/api/schema", schemaRouter);`

Then:
```
curl -v -F "file=@0ixqPW8f.csv" -X PUT http://localhost:8000/api/schema/fitbit/0ixqPW8f
```
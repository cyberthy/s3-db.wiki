## AWS S3 Policies

for the methods to work correctly you will need to make sure your IAM user (that is tied to your aws credentials being passed to the s3-db client) has the appropriate permissions, the minimal permissions for your s3 db user needs to be 

```
- ListObject
- PutObject
- GetObject
- DeleteObject
```

Here is an example IAM policy to all all s3 actions to a given bucket.
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::${ACCOUNT_ID}:user/${IAM_USERNAME}"
            },
            "Action": "*",
            "Resource": "arn:aws:s3:::${BUCKET_NAME}/*"
        }
    ]
}
``` 
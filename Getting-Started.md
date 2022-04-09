## Install
```bash
npm install --save @cyberty/s3-db
```


## Setup connection details
You have a choice here when it comes to setting your connection config, you can either use environment variables like this please replace $*** with your own values  
```env
S3_BUCKET_NAME=$bucket-name
S3_ACCESS_KEY=$access-key
S3_SECRET_KEY=$secret-key
S3_DEFAULT_REGION=$region
```
Then in your index.ts
```typescript
connect();
```

<br />
Or you can connect via the connect method like this 

<br />

index.ts
```typescript
  connect({ s3Config: { awsAccessKey: '${ACCESS_KEY}', awsSecretKey: '${SECRET_KEY}', region: '${REGION}', dbBucket: '${BUCKET_NAME}' } });
```
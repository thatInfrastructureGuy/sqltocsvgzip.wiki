# [sqltocsvgzip](https://pkg.go.dev/github.com/thatInfrastructureGuy/sqltocsvgzip)

A library designed to convert **sql data** into a **CSV.GZIP** file and/or **upload to AWS S3**.

### Objective

I worked on a golang library that queries SQL database and uploads the data in csv.gzip format to AWS S3. In this post, I try to describe my reasons behind the creation of the library and the problems I was trying to solve. There might be better tools out there to achieve the same thing. However, at the time of writing, I was not aware of any tool which met my needs. Hence, I took this opportunity to create another open-source project.


### Background

One of the common task developers do is retrieve data from the database and dump it to external storage. AWS S3 is vastly preferred as backend storage because of its cost and availability. Data is often exported in CSV format as it is quite popular and compatible with many programs that data scientists use.

There are a couple of reasons to dump data from the database to AWS S3.
1. If the database is getting too big, archiving the database in a relatively cheap S3 bucket saves money. Developers can then trim the database to keep them performant.
1. As a security measure, data scientists or other teams may not have access to the database. Hence, by storing data in S3 it becomes convenient for other teams to access and analyze data.

##### Creating a Simple Program

We can write simple bash scripts to achieve this.

```
mysql -d database -e 'SELECT * INTO OUTFILE 'orders.csv' FIELDS TERMINATED BY ',' ENCLOSED BY '"' ESCAPED BY '' LINES TERMINATED BY '\n' FROM members;'

aws s3 cp ./orders.csv s3://myBucket/orders.csv
```

This approach works when we have a relatively small amount of data. However, the fallacy of the stability of this script hits us as soon as we try to run this script as a part of the docker container/ Kubernetes job.

1. We start to notice that our pods are getting evicted because of disk pressure. We come to the conclusion that our data has increased exponentially in size over time. Our Kubernetes job cannot run to completion successfully because the pod is running out of disk space.
2. Our S3 data usage starts increasing every day since we are storing uncompressed CSV.
3. Additionally, we are also get charged for high AWS traffic.

##### Compressing the data

We update our script to compress the CSV file before uploading it. Since we are compressing data before uploading, this solution solves issues (2) and (3). However, (1) is still an issue.

```
mysql -d database -e 'SELECT * INTO OUTFILE 'orders.csv' FIELDS TERMINATED BY ',' ENCLOSED BY '"' ESCAPED BY '' LINES TERMINATED BY '\n' FROM members;'

cat orders.csv | gzip | s3cmd put - s3://myBucket/orders.csv.gz
```

##### Outstanding issues

At this point we start noticing various other issues:

1. In order to generate a gzip file, we first need to create CSV file. Even if we delete the CSV file after the gzip file is generated, our container still needs to have storage space to accommodate both the gzip file and CSV file.
1. If we manage to generate a gzip file, without writing CSV file to disk: (Using memory instead)
    1. Our container needs to have storage space to accommodate gzip file.
    1. Our container memory would likely increase in order to keep the CSV file in memory.
1. We could try uploading in batches as a workaround.
    1. Iterate over batches makes a simple query complicated.
    1. Iterating over batches using counters hit application as well as database performance.
    1. Long living SQL connection with retries adds to the complexity.
1. Even if we find a command to stream directly into AWS S3, there would be issues.
    1. We want to make our application work in limited memory. We will not have enough memory to store either CSV or gzip in the memory.
    1. Streaming directly to S3 is a problem as we want to have some retry strategy.
    1. In case of retry, we have to make sure we resume our upload and not restart it.
1. If using AWS Aurora, we can use SQL syntax `INTO S3` which copies data from Aurora over to AWS S3. 
    1. This only works with AWS databases.
    1. This means we have to take care of one additional step when we move data out of Aurora.
    1. We also need to configure IAM policies which depending on your security model may not be allowed. 

##### Goals

These were some of the issues I was facing myself. Hence, at this point, I decided to write the library. Below are some of the goals I wanted this library to achieve:

1. **Basic Goals:**
    1. It should get data from the SQL database, convert it into a CSV file.
    1. It should be able to compress CSV data to gzip
    1. It should be able to upload to AWS S3
1. **Advance Goals:**
    1. It should not write anything to the local disk. 
        * This would enable me to use read-only pod volumes as a podSecurityPolicy.
    1. Given any size of data, it should use consistent memory, CPU, and bandwidth.
        * The aim was not to utilize minimum possible resources. The goal was to ensure that the library would use the same amount of resources depending on given buffer sizes.
        * The resources required will not depend on the total amount of data ingested.
    1. It should have resiliency while uploading
    1. It should utilize concurrency.

##### Achieving Goals

1. **Basic goals:**
    1. `database/sql` package was used in conjunction with [joho/sqltocsv](https://github.com/joho/sqltocsv) to generate csv.
    1. `compress/gzip` package was used to convert CSV to gzip.
    1. [aws-sdk-go](https://github.com/aws/aws-sdk-go/) was used to upload to S3.
1. **Advance goals:**
    1. In order to bypass the local disk, we used 2 additional buffers for CSV and gzip data. We would then upload the gzip buffer to AWS S3.
    1. In order to use consistent resources:
        i. Sql batch of (default value) 4096 rows were used: Each batch would be converted to CSV format and appended to CSV buffer.
        ii. CSV Buffer of (default value) 1 Mb was used: At 1 MB, contents would be converted into gzip format and appended to gzip buffer.
        iii. Gzip Buffer of (default value) 50 Mb was used: Once the gzip buffer reached 50 Mb capacity, we would upload it to S3.
    1. To have resiliency while uploading:
         i. We used AWS multi-part upload strategy: This strategy uploads data in chunks and after completion S3 concatenates the chunks to produce a gzip file.
         ii. We use max-retries of 3: If there is any temporary network issue, we try to retry upload 2 more times.
         iii. If the upload has been canceled, we let AWS know that the upload has been aborted. This makes AWS discard all the uploaded pieces, hence not costing us for partially uploaded data.
    1. In order to use concurrency:
         i. We use golang channel whose max length is set to the number of cores on our machine. ( This potentially increases memory usage by (max_length_of_channel * size of gzip buffer)).
         ii. Gzip buffers are sent to this channel on creation. 
         iii. There are multiple AWS Uploader goroutines listening to this channel. Available goroutines upload the gzipped data to AWS S3.
         iv. We also have since switched to [pgzip](https://github.com/klauspost/pgzip) as a replacement `compress/gzip` library which parallelizes the zipping process.

##### Caveats:

There are certain caveats to using this library. 

1. pgzip spawns the same number of goroutines as the number of cores available on the machine. This does not work with containers as container CPUs are controlled by cgroups which `runtime.GOMAXPROCS(0)` does not take into consideration. This may impact pgzip performance on a pod.
1. Maximum of 10000 part uploads is allowed by AWS. Hence, (50Mb x 10000) 500Gb of gzipped data is supported by default settings. Increase buffer size if you want to reduce parts or have more than 500Gb of gzipped data.

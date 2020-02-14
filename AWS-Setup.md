### Amazon Web Services Used
* [CloudWatch](https://aws.amazon.com/cloudwatch/) for metric logging.
* [S3](https://aws.amazon.com/s3) for storing model checkpoints.

### Account Setup
1. Login to AWS or create an account [here](https://portal.aws.amazon.com/billing/signup#/start).
2. Go to [IAM](https://console.aws.amazon.com/iam)
3. Go to `Access Management`->`Roles`->`Create Role`
4. [Create a new IAM Policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create.html#access_policies_create-start)
5. In the JSON tab paste the following policy document:
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "cloudwatch:PutMetricData",
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "logs:DescribeLogStreams",
                "s3:Get*",
                "s3:List*",
                "s3:Put*",
                "s3:DeleteObject"
            ],
            "Effect": "Allow",
            "Resource": "*"
        }
    ]
}
```

### Session Tokens

1. Download and install the [Amazon Command Line Interface](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv1.html#install-tool-pip)
2. Configure the command line interface. [Find more info](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html). 
    - `aws configure`
    - Specify `text` as the output format
2. Refresh the session token and temp access key/secret, stored in `.creds`
    - `deeprotor refresh-creds`

> Additional documentation can be found at [AWS Configuration and Credential Files](https://docs.aws.amazon.com/cli/latest/userguide/cli-config-files.html).
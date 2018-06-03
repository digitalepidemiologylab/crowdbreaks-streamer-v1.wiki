These are permissions given to the respective IAM users (example given here for crowdbreaks-prd IAM user)

#### EC2
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "ec2:DescribeInstances",
                "ec2:DescribeSecurityGroups",
                "ec2:DescribeSecurityGroupReferences",
                "ec2:DescribeStaleSecurityGroups"
            ],
            "Resource": "*",
            "Effect": "Allow"
        },
        {
            "Action": [
                "ec2:AuthorizeSecurityGroupEgress",
                "ec2:AuthorizeSecurityGroupIngress",
                "ec2:RevokeSecurityGroupEgress",
                "ec2:RevokeSecurityGroupIngress",
                "ec2:StartInstances",
                "ec2:StopInstances",
                "ec2:UpdateSecurityGroupRuleDescriptionsEgress",
                "ec2:UpdateSecurityGroupRuleDescriptionsIngress"
            ],
            "Resource": [
                "arn:aws:ec2:eu-central-1:874942657130:instance/i-0ac0f91e6e8c36f73",
                "arn:aws:ec2:eu-central-1:874942657130:security-group/sg-e74e5b8a"
            ],
            "Effect": "Allow"
        }
    ]
}
```

#### Elasticsearch Service
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Stmt1493725418000",
            "Effect": "Allow",
            "Action": [
                "es:*",
                "cloudwatch:*"
            ],
            "Resource": [
                "arn:aws:es:eu-central-1:874942657130:domain/crowdbreaks-prd-es"
            ]
        },
        {
            "Sid": "Stmt1493725418020",
            "Effect": "Allow",
            "Action": [
                "es:ListDomainNames",
                "es:DescribeElasticsearchDomains"
            ],
            "Resource": [
                "*"
            ]
        }
    ]
}
```

#### S3 Policy (given to all crowdbreaks IAM users)
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowListingOfAllBuckets",
            "Effect": "Allow",
            "Action": [
                "s3:GetBucketLocation",
                "s3:ListAllMyBuckets"
            ],
            "Resource": "arn:aws:s3:::*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::crowdbreaks-dev",
                "arn:aws:s3:::crowdbreaks-stg",
                "arn:aws:s3:::crowdbreaks-prd"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:*"
            ],
            "Resource": [
                "arn:aws:s3:::crowdbreaks-dev/*",
                "arn:aws:s3:::crowdbreaks-stg/*",
                "arn:aws:s3:::crowdbreaks-prd/*"
            ]
        }
    ]
}
```

#### On Bucket Policy
```
{
    "Version": "2012-10-17",
    "Id": "Policy1498481590924",
    "Statement": [
        {
            "Sid": "Stmt1498481586252",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::874942657130:user/crowdbreaks-prd"
            },
            "Action": "s3:*",
            "Resource": "arn:aws:s3:::crowdbreaks-prd"
        }
    ]
}
```

#### Bucket CORS
```
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
<CORSRule>
    <AllowedOrigin>*</AllowedOrigin>
    <AllowedMethod>GET</AllowedMethod>
    <AllowedMethod>PUT</AllowedMethod>
    <AllowedMethod>POST</AllowedMethod>
    <MaxAgeSeconds>3000</MaxAgeSeconds>
    <AllowedHeader>Authorization</AllowedHeader>
</CORSRule>
</CORSConfiguration>
```
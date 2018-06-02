This is summarizing the steps described in more details (in this tutorial)[https://aws.amazon.com/blogs/database/get-started-with-amazon-elasticsearch-service-use-amazon-cognito-for-kibana-access-control/]
1. Create User pool with defaults called `crowdbreaks-prd-kibana`
2. Set domain name and set "Only allow administrators to create users" under "Policies"
3. Create user pool `crowdbreaks_prd_kibana` with allowing access to unauthenticated identities. This will create an Auth and an Unauth role (`Cognito_crowdbreaks_prd_kibanaAuth_Role` and `Cognito_crowdbreaks_prd_kibanaUnauth_Role`), these can be deleted. 
4. Configure ES domain to use Cognito user pool and identity pool. Wait for changes to propagate.
5. Create two different policies for read and full-access:

i) `crowdbreaks-prd-es-full-access`
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "es:ESHttp*"
            ],
            "Resource": "arn:aws:es:eu-central-1:874942657130:domain/crowdbreaks-prd-es/*"
        }
    ]
}
```
ii) `crowdbreaks-prd-es-read-only`
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "es:ESHttpGet",
                "es:ESHttpHead"
            ],
            "Resource": "arn:aws:es:eu-central-1:874942657130:domain/crowdbreaks-prd-es/*"
        }
    ]
}
```
6. Create two different roles (`crowdbreaks-prd-es-cognito-read-only` and `crowdbreaks-prd-es-cognito-full-access`) and attach the respective policies created before. Edit both roles' trust relationships to:
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "cognito-identity.amazonaws.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity"
    }
  ]
}
```
7. Modify the access policy for the crowdbreaks-prd-es Elasticsearch instance to allow the respective roles. Note: The actions defined here to overwrite the roles defined in the roles (so better to specify them explicitly again).
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::874942657130:user/crowdbreaks-prd"
      },
      "Action": "es:*",
      "Resource": "arn:aws:es:eu-central-1:874942657130:domain/crowdbreaks-prd-es/*"
    },
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::874942657130:role/crowdbreaks-prd-es-cognito-full-access"
      },
      "Action": "es:*",
      "Resource": "arn:aws:es:eu-central-1:874942657130:domain/crowdbreaks-prd-es/*"
    },
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::874942657130:role/crowdbreaks-prd-es-cognito-read-only"
      },
      "Action": [
        "es:ESHttpGet",
        "es:ESHttpPost",
        "es:ESHttpHead",
        "es:ESHttpPut"
      ],
      "Resource": "arn:aws:es:eu-central-1:874942657130:domain/crowdbreaks-prd-es/*"
    }
  ]
}
```
The first statement allows signed requests by the crowdbreaks-prd IAM user. Allowing traffic from a specific IP seems to not be allowed when using AWS Cognito. Note that for Kibana to work properly we need to allow post and put actions (the only action we can limit is the delete action). At this point we can not grant different permissions on the level of the Kibana user interface.

8. Disable using default role on the level of the identity pool. Go to identity pool, Edit identity pool, Authentication providers, Cognito and change from 'Use default role' to 'Choose role from token' and role resolution to DENY.

9. Go to the respective user pool. Create a new group 'FullAccess' and 'ReadOnly' and select the respective roles.

10. Create a user and add the user to one of the respective groups and log in at the Kibana endpoint. Now get yourself a cold beer 🍺 because that was a terrible amount of work. 
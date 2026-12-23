# Week 1: A private file store on AWS S3

## What I built
I created an S3 bucket, uploaded a text file and verified
that the file was private. I also turned on two-step
sign-in security and set a budget alert.

## Who can read the file
Only identities with permission, such as me when signed
in to my account. A stranger with the link can't.

## Practice: a read-only policy
I wrote this as an exercise (not yet attached to anyone):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::bedan-notes/*"
    }
  ]
}
```

## What I learned
- The order of policies doesn't matter.
- Anything not allowed is denied.
- An explicit Deny beats an Allow.
- AWS resources must be identified exactly.

As of version 0.27.0, this module (`terraform-aws-s3-log-storage`) is a convenient wrapper around [terraform-aws-s3-bucket](https://github.com/cloudposse/terraform-aws-s3-bucket) with defaults and options geared toward long-term storage of logs. If there are features you want and cannot find in this module, it is probably best to use the `s3-bucket` module instead. However, if the changes are specifically relevant to ordinary log storage uses, you can open a feature request or PR with an enhancement and we will consider it.

## Upgrading

When upgrading from a version before v0.27.0 to v0.27.0 or later, there is a SIGNIFICANT RISK OF TOTAL DATA LOSS due to the changes in how the AWS Terraform provider handles S3 buckets. By default, it will delete the old bucket (and all the data in it) and create a new one. If this happens, all the data will be lost, even if it was backed up in Glacier. Therefore, we highly recommend following the detailed upgrade instructions we have provided.

- [Upgrade to v0.27.0](https://github.com/cloudposse/terraform-aws-s3-log-storage/wiki/Upgrading-to-v0.27.0-(POTENTIAL-DATA-LOSS))
- [Upgrade to v0.28.0](https://github.com/cloudposse/terraform-aws-s3-log-storage/wiki/Upgrading-to-v0.28.0-and-AWS-provider-v4-(POTENTIAL-DATA-LOSS))

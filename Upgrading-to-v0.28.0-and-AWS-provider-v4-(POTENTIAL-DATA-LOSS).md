## Contraindication

If you are currently setting `versioning_mfa_delete_enabled = true` when using this module, you should not upgrade. We are not going to support this option any longer, because with AWS v4 it requires supplying an MFA token for every operation. This is not compatible with automation and we do not want to try to make it work. 


## If you have not already upgraded to version 0.27.0 of this module

There is a **significant risk of data loss** when upgrading from a version of this module earlier than 0.27.0 to version 0.27.0 or later. Please follow the [version 0.27.0 upgrade instructions](https://github.com/cloudposse/terraform-aws-s3-log-storage/wiki/Upgrading-to-v0.27.0-(POTENTIAL-DATA-LOSS)) to avoid data loss.

If you are upgrading from a version prior to 0.27.0 to version 0.28.0 or later, you can do that in one upgrade step, but still please follow the [Preparation](https://github.com/cloudposse/terraform-aws-s3-log-storage/wiki/Upgrading-to-v0.27.0-(POTENTIAL-DATA-LOSS)#preparation) and [Migration](https://github.com/cloudposse/terraform-aws-s3-log-storage/wiki/Upgrading-to-v0.27.0-(POTENTIAL-DATA-LOSS)#migration) steps for version 0.27.0 and then proceed to the Migration steps described below.

## If you want `force_destroy` enabled

No action is needed if you already have `force_destroy = false` (or have left `force_destroy` unset) and want to keep it that way.

<details><summary>Click to reveal instructions for allowing destruction of non-empty S3 buckets</summary>

#### The easy way

If you are not concerned about losing your data, the easiest upgrade path is to simply `terraform destroy` your existing S3 bucket, edit your code to reference the current version of this module, add `force_destroy_enabled = true`, and `terraform apply` it. 

#### The safe way

If you have `force_destroy = true`, then an unattended automated upgrade of this module from a version before 0.27.0 to version 0.27.0 or later would destroy your existing S3 bucket, causing COMPLETE LOSS OF ALL THE DATA IN THE BUCKET. In order to prevent unattended automated upgrades from destroying your data, version 0.28.0 adds a new variable, `force_destroy_enabled`, which must be set to `true` in order to allow `force_destroy` to be set to `true`. 

If you want to preserve your data, we recommend the following steps:

1. Update your code to set `force_destroy = false` and `terraform apply` the change. **IMPORTANT:** You must apply the change to your current configuration before starting to upgrade.
2. Update to version 0.27.0 following the [instructions in this Wiki](https://github.com/cloudposse/terraform-aws-s3-log-storage/wiki/Upgrading-to-v0.27.0-(POTENTIAL-DATA-LOSS)).
3. Update to the current version, following the instructions below.
4. (Optional) Update your code, setting `force_destroy = true` and `force_destroy_enabled = true`

</details>

## Upgrading to v0.28.0 and AWS provider v4 (POTENTIAL DATA LOSS)

As explained above, there is a significant risk of data loss when upgrading this module from a version prior to 0.27.0 to version 0.27.0 or later. If you have already upgraded to version 0.27.0, AWS cautions that there may remain a potential for data loss in the upgrade to version 0.28.0 as a consequence of the switch from the AWS v3 provider in version 0.27.0 to the AWS v4 provider in version 0.28.0. We have not observed actual data loss in our _limited_ testing, but below we describe the migration path recommended by AWS. 


### The quick guide

Here we provide a quick guide to the migration procedure for AWS provider v4. The migrations required by the changes in this module's version 0.27.0 are described [in a separate document](https://github.com/cloudposse/terraform-aws-s3-log-storage/wiki/Upgrading-to-v0.27.0-(POTENTIAL-DATA-LOSS)) and must be followed first if they have not been followed already. The fully detailed documentation of the migration procedure for AWS provider v4 is available in [our documentation](https://github.com/cloudposse/terraform-aws-s3-bucket/wiki/Upgrading-to-v0.48.0-and-AWS-provider-version-4.x) of our base [terraform-aws-s3-bucket](https://github.com/cloudposse/terraform-aws-s3-bucket) module (which this module uses) and the [Official AWS provider v4 upgrade guide](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/guides/version-4-upgrade#s3-bucket-refactor).


### Preparation

- Before upgrading, ensure that your current Terraform configuration is up-to-date by running
```
terraform apply -refresh-only
```

- Make a backup of your Terraform state just in case you need to start over for some reason. Backup to a local file with 
```
terraform state pull > backup-of-terraform-state
```

#### If you need to recover from a mistake

Later, if you find you have made mistakes in updating the state, you can restore from the backup and start over. (WARNING: This only restores Terraform's idea of what the state is. If you have made changes to AWS resources, then restoring from backup risks orphaning resources, meaning they will continue to exist and cost money, but Terraform will not see them or manage them. If you have created AWS resources, either delete them manually or use Terraform to delete them before restoring the original state.) First we take a new backup of the current state, just in case, and then restore the old one.
```
terraform state pull > known-bad-terraform-state
terraform state push -force backup-of-terraform-state
```

### Migration

- Run `terraform output` to get the `id` of your S3 bucket
```
$ terraform output | grep bucket_id
bucket_id = "eg-my-log-storage-bucket"
```

- Edit your source to refer to the desired version of this module (0.28.0 or later)
- Run `terraform init -upgrade` and verify that the AWS provider is updated to version 4.2.0 or later
- Run `terraform apply -refresh-only` again to pull in the changes to the way AWS v4 records the state of the bucket. 
- Run `terraform plan`. In the "plan" section, you will get notifications of resources to be created, like
```
  # module.s3_bucket.aws_s3_bucket_accelerate_configuration.default[0] will be created
  + resource "aws_s3_bucket_accelerate_configuration" "default" {
      + bucket = "eg-my-log-storage-bucket"
      + id     = (known after apply)
      + status = "Enabled"
    }

  # module.s3_bucket.aws_s3_bucket_acl.default[0] will be created
...
```

- Note the full "addresses" of all the resources that will be created, and import them. You might be able to use the following command to extract the addresses for convenience:
```
terraform plan | grep 'will be created' | cut -f4 -d' '
```

Then, for each resource, import it. For most resources (the only exception we are aware of at the moment is for canned ACLs), the identifier of the resource to be imported is the ID (a.k.a. name) of the S3 bucket. In our example this is `eg-my-log-storage-bucket`. So....

```
$ terraform import 'module.s3_bucket.aws_s3_bucket_accelerate_configuration.default[0]' 'eg-my-log-storage-bucket'
module.s3_bucket.aws_s3_bucket_accelerate_configuration.default[0]: Importing from ID "eg-my-log-storage-bucket"...
module.s3_bucket.aws_s3_bucket_accelerate_configuration.default[0]: Import prepared!
  Prepared aws_s3_bucket_accelerate_configuration for import
module.s3_bucket.aws_s3_bucket_accelerate_configuration.default[0]: Refreshing state... [id=eg-my-log-storage-bucket]

Import successful!
```

Repeat for each imported resource. If you set an `acl` by name, then the name of the `acl` is part of the identifier. For example, if you set the "log-delivery-write" ACL (which is this module's default), then the plan would look something like this:

```
  # module.s3_log_storage.module.aws_s3_bucket.aws_s3_bucket_acl.default[0] will be created
  + resource "aws_s3_bucket_acl" "default" {
      + acl    = "log-delivery-write"
      + bucket = "eg-my-log-storage-bucket"
      + id     = (known after apply)
```

and the import would look like this:

```
$ terraform import 'module.s3_bucket.aws_s3_bucket_acl.default[0]' 'eg-my-log-storage-bucket,log-delivery-write'
module.s3_bucket.aws_s3_bucket_acl.default[0]: Importing from ID "eg-my-log-storage-bucket,log-delivery-write"...
module.s3_bucket.aws_s3_bucket_acl.default[0]: Import prepared!
  Prepared aws_s3_bucket_acl for import
module.s3_bucket.aws_s3_bucket_acl.default[0]: Refreshing state... [id=eg-my-log-storage-bucket,log-delivery-write]

Import successful!
```

#### Confirmation

After importing the resources above, confirm they have been properly imported by running

```
terraform plan
```

You should get a clean plan:
```
No changes. Your infrastructure matches the configuration.
```

If you do not get a clean plan, import any remaining resources that the plan wants to create. If the plan wants to destroy resources, use your judgement. You may want to start over, starting by restoring the previous state as described above under ["If you need to recover from a mistake](https://github.com/cloudposse/terraform-aws-s3-log-storage/wiki/Upgrading-to-v0.28.0-and-AWS-provider-v4-%28POTENTIAL-DATA-LOSS%29/_edit#if-you-need-to-recover-from-a-mistake).
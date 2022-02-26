# Upgrading to v0.27.0 (WARNING: Potential Data Loss)

We always recommend new deployments use the latest version of our modules. However, if you have an existing deployment, and you want to preserve the data in your S3 bucket, then you will need to take extra steps when upgrading from a version prior to 0.27.0 to version 0.27.0 or later. (If you do not care about preserving your data, simply run `terraform destroy`, update to the latest version of this module, and then run `terraform apply`. Beware that there is a slight but non-zero chance someone else will claim the bucket name you were using before you re-claim it.)

**WARNING:** Failure to run the required `terraform state mv` commands will cause Terraform to delete your existing S3 bucket and create a new one, deleting all the data stored in the bucket in the process. As an extra safety precaution, **we recommend you hard code `force_destroy = false` on your module invocation and `apply` that change** before changing the version number.

Version 0.27.0 is provided as the first of 2 steps to upgrading to AWS provider v4 support. You can upgrade to 0.27.0 and then later to 0.28.0, or upgrade directly to 0.28.0 all at once. Both the upgrade to 0.27.0 and from 0.27.0 to 0.28.0 require manual intervention in the form of running several `terraform state mv` commands in order to avoid losing data. 

### Contraindication

If you are currently setting `versioning_mfa_delete_enabled = true` when using this module, you should not upgrade. We are not going to support this option any longer, because with AWS v4 it requires supplying an MFA token for every operation. This is not compatible with automation and we do not want to try to make it work. 

### Preparation

- Before upgrading, ensure that your current Terraform configuration is up-to-date by running
```
terraform apply -refresh-only
```

- Edit your code to hard code `force_destroy = false` on this module to reduce the chance of accidental data loss. (If your S3 bucket is deleted, **the data is permanently lost, even if you had copies stored in Glacier**.) Update your configuration with

```
terraform apply
```

**Warning:** If you do not apply the `force_destroy = false` first, in a separate step, it will not be in place to prevent later steps from deleting the S3 bucket. Instead, Terraform will delete the old bucket and apply the change to the new bucket. 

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

- Update your module version reference to 0.27.0
- Run `terraform plan`. We expect the plan summary to be:
```
Plan: 5 to add, 0 to change, 5 to destroy.
```
- These items need to be moved so that your S3 bucket is not actually destroyed and recreated (losing all its data in the process). Review the plan and find the addresses of times to be destroyed and created, then use `terraform state mv` to move the would-be-deleted resources to the would-be-created addresses. The commands below work if your component directly includes this module using `module "s3_log_storage" {`. If you include this module indirectly, or have given it another name, you will need to adjust the commands accordingly, replacing "module.s3_log_storage" with whatever prefix is listed in the Terraform plan. 

```
terraform state mv 'module.s3_log_storage.aws_s3_bucket.default[0]' 'module.s3_log_storage.module.aws_s3_bucket.aws_s3_bucket.default[0]'
terraform state mv 'module.s3_log_storage.aws_s3_bucket_policy.default[0]' 'module.s3_log_storage.module.aws_s3_bucket.aws_s3_bucket_policy.default[0]'
terraform state mv 'module.s3_log_storage.aws_s3_bucket_ownership_controls.default[0]' 'module.s3_log_storage.module.aws_s3_bucket.aws_s3_bucket_ownership_controls.default[0]'
terraform state mv 'module.s3_log_storage.aws_s3_bucket_public_access_block.default[0]' 'module.s3_log_storage.module.aws_s3_bucket.aws_s3_bucket_public_access_block.default[0]'
terraform state mv 'module.s3_log_storage.time_sleep.wait_for_aws_s3_bucket_settings[0]' 'module.s3_log_storage.module.aws_s3_bucket.time_sleep.wait_for_aws_s3_bucket_settings[0]'

```

### Confirmation

After moving the resources in the Terraform state, confirm that everything is where it should be by running `terraform plan` again. It will likely say:

```
Note: Objects have changed outside of Terraform
```

and show some trivial changes, like adding an empty `tags` map to the bucket's `lifecycle_rule` or white space changes to the bucket's policy. These can be safely ignored. The important thing to look for is that it should say:

```
No changes. Your infrastructure matches the configuration.
```

If it does, you are done. Congratulations! 

- We recommend leaving `force_destroy = false` in place, even if you only added it for this upgrade. If you want to set it to true, because you are not worried about losing the data, set it as part of the upgrade to v0.28.0, because you will also need to add the new `force_destroy_enabled = true`.
- You probably want to run `terraform apply -refresh-only` to record the trivial changes so that your next plan shows no outside changes.

### Troubleshooting notes

If something goes wrong, for the most part we cannot give you much helpful advice, not knowing what happened. We can, however, point out one important oddity of Terraform that might help. The output of `terraform plan` will be suppressed if the only changes the provider detects are, in its opinion, non-functional changes, like white space in an IAM policy or the order of items in a set. However, if it detects a meaningful change, like changing some parameter from `true` to `false`, the plan will show all the non-functional changes as well. So if you get to the confirmation step and see a lot of changes, be aware that changes to things like the bucket policy may just be formatting changes, and focus on the changes that are clearly of consequence first. For example, here is the output of a plan that indicated a problem:

```
Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  ~ update in-place
 <= read (data resources)

Terraform will perform the following actions:

  # module.s3_log_storage.module.aws_s3_bucket.data.aws_iam_policy_document.aggregated_policy[0] will be read during apply
  # (config refers to values not yet known)
 <= data "aws_iam_policy_document" "aggregated_policy"  {
      + id            = (known after apply)
      + json          = (known after apply)
      + override_json = (known after apply)
    }

  # module.s3_log_storage.module.aws_s3_bucket.data.aws_iam_policy_document.bucket_policy[0] will be read during apply
  # (config refers to values not yet known)
 <= data "aws_iam_policy_document" "bucket_policy"  {
      + id   = (known after apply)
      + json = (known after apply)

      + statement {
          + actions   = [
              + "s3:*",
            ]
          + effect    = "Deny"
          + resources = [
              + "arn:aws:s3:::eg-test-s3-log-storage-nuru",
              + "arn:aws:s3:::eg-test-s3-log-storage-nuru/*",
            ]
          + sid       = "ForceSSLOnlyAccess"

          + condition {
              + test     = "Bool"
              + values   = [
                  + "false",
                ]
              + variable = "aws:SecureTransport"
            }

          + principals {
              + identifiers = [
                  + "*",
                ]
              + type        = "*"
            }
        }
    }

  # module.s3_log_storage.module.aws_s3_bucket.aws_s3_bucket.default[0] will be updated in-place
  ~ resource "aws_s3_bucket" "default" {
        id                          = "eg-test-s3-log-storage-nuru"
        tags                        = {
            "Attributes" = "nuru"
            "Name"       = "eg-test-s3-log-storage-nuru"
            "Namespace"  = "eg"
            "Stage"      = "test"
        }
        # (10 unchanged attributes hidden)

      ~ lifecycle_rule {
            id                                     = "eg-test-s3-log-storage-nuru"
            tags                                   = {}
            # (2 unchanged attributes hidden)



          - noncurrent_version_transition {
              - days          = 30 -> null
              - storage_class = "GLACIER" -> null
            }
          + noncurrent_version_transition {
              + days          = 3
              + storage_class = "GLACIER"
            }

            # (4 unchanged blocks hidden)
        }


        # (2 unchanged blocks hidden)
    }

  # module.s3_log_storage.module.aws_s3_bucket.aws_s3_bucket_policy.default[0] will be updated in-place
  ~ resource "aws_s3_bucket_policy" "default" {
        id     = "eg-test-s3-log-storage-nuru"
      ~ policy = jsonencode(
            {
              - Statement = [
                  - {
                      - Action    = "s3:*"
                      - Condition = {
                          - Bool = {
                              - aws:SecureTransport = [
                                  - "false",
                                ]
                            }
                        }
                      - Effect    = "Deny"
                      - Principal = "*"
                      - Resource  = [
                          - "arn:aws:s3:::eg-test-s3-log-storage-nuru/*",
                          - "arn:aws:s3:::eg-test-s3-log-storage-nuru",
                        ]
                      - Sid       = "ForceSSLOnlyAccess"
                    },
                ]
              - Version   = "2012-10-17"
            }
        ) -> (known after apply)
        # (1 unchanged attribute hidden)
    }

Plan: 0 to add, 2 to change, 0 to destroy.
```

When confronted with output like that, it is tempting to focus on the big change, which is deleting (and replacing) one of the bucket policy statements. However, the important change is buried:

```
          - noncurrent_version_transition {
              - days          = 30 -> null
              - storage_class = "GLACIER" -> null
            }
          + noncurrent_version_transition {
              + days          = 3
              + storage_class = "GLACIER"
            }
```

In the test run that generated this plan, a stray keystroke in an open editor window changed `noncurrent_version_transition_days` from 30 to 3. All of the rest of the plan output is of no operational consequence. Once the 3 was restore to 30, the subsequent plan showed "No changes". 
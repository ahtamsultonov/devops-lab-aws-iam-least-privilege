# Submission

Fork URL: [!-- paste the URL of your fork here --](https://github.com/ahtamsultonov/devops-lab-aws-iam-least-privilege)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste your 7-row table from the "become Sam" part: action, your prediction, what actually happened.

**Your answer:**

# ACTION                        PREDICTION      RESULT      DETAILS
1. Open EC2 Instance            Allowed         Allower     Sam can see the instances, read-only
2. Launch an instance           Denied          Denied      `ec2:RunInstances` not allowed
3. Open the S3 bucket list      Denied          Denied      No `s3:ListAllMyBuckets`, S3 shows the welcome page
4. Open the uploads bucket      Allowed         Allowed     `uploads-test.txt` is visible
5. Upload and download a file   Allowed         Allowed     `uploaded-by-sam.txt` uploaded and downloaded
6. Open the finance bucket      Denied          Denied      Insufficient permissions to list objects
7. Open IAM Users               Denied          Denied      `iam:ListUsers` not allowed

### Q2. Paste the full AccessDenied error Sam got when launching an instance. Which part tells you *why* the action was denied? Rewrite it in your own words.

**Your answer:**

Instance launch failed
You are not authorized to perform this operation. User: arn:aws:iam::686699774218:user/sam-intern-akhtam is not authorized to perform: ec2:RunInstances on resource: arn:aws:ec2:us-east-1:686699774218:instance/* because no identity-based policy allows the ec2:RunInstances action. Encoded authorization failure message: TUWfcAudxdXny8uynj9hJ2irAaFs3KPXLEOn8rQgz6MCixNkX0U7jLPU10tKsgll-jXUhr-PeZngeQCAoZ4FRIZE5Q1CdETEG6K0xKk_Mp1iaIFx4rFWlcf-f7OeD9AaWe5Lo6g8iDFgvYYmH7N4kKWwjXPjxQdk-S3bYvJ62oESp4q3PWwZM7spnb8vjk_2OX6H-e8Lzx9sldTTgY77mdWim_qEQj-ptg-ExmQktrg1myCA08k75PprxUDuxvznEJ8owmQa7Wc4OYiauGBmFMhqOAxMGVUJu1sv59wZpz_kPfkjCy2A4iAwDs9KyCgkI8gdlj1wki-3MXMr4lmz4vyGcpruEeqn5mSGtaIoQeNxfLLDo6j92gq_qMFM74NgO_DKY9z1Cr4EpPEF3fSPM-weU9pYsinS-sAjCp7dVX8JAAYx72QVVb__hsH3OaWwdxcq7q7nEC_wkBoRHH_N_5ZsCwwzowGiwBiTh4DOGAm8xYCaxrkB_66Zh6lez8GQ30vP8yqOc_79LZf1OkdYXFXV06MuM2y5dbt0cTlcmF_tkTgaeECdd-wfsYIAAIBVDzgQvrcEgrpfhAm2tTfWwdtqD5Eb7qt8TKSQ6xi_UuT1JAnDSld-52RdU4B_guHUE85a2LYqJOGMeJjv2nWnY8tZ-5UNOSrDHWrkMQAu-eGId9iG5agqIG-CRZRvJa_dbqJn5wuzmahCTzAf2qdXAQ1MgxxrgqUpT6lkkywU8mHGnTV7p4XhnLq-EvukiCmkFmvkVms2pxEPvrEDNIcBsm6a1u34lROIndYuo4CTX7KGJhI0kaXHpXy2XjahIyigKUT6_j32

The why is in "because no identity-based policy allows the ec2:RunInstances action". 

In my understanding, neither Sam nor his group has a policy that allows them to launch EC2 instances. He only has ec2:Describe* permissions, which means he can view information but cannot create servers. Any action that is not explicitly allowed is denied by default.

### Q3. You found Sam's leaked key at 14:05. List, in order, the first four things you would do and explain why you deactivate before you delete.

**Your answer:**

In my understanding, I should first deactivate the access key immediately to prevent anyone from using it. Then I should check when it was last used and review CloudTrail to see whether any actions were performed with it. Once investigated, I can delete the key. If Sam still needs CLI access, he should use CloudShell or aws login instead of a permanent access key.

I should also remove the .env file from GitHub, including its commit history, add it to .gitignore, and inform Sam.

Deactivating the key blocks access immediately but can be reversed if I disable the wrong one. The key still exists, so I can investigate it using its ID and last-used information. Once deleted, it cannot be recovered. In this case, the last-used status showed Never, meaning there was no recorded use of the key.

### Q4. **Tear down.** Paste the output of `./teardown-check.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Akhtam@AkhtamSultonov:~/devops-lab-aws-iam-least-privilege$ ./teardown-check.sh
Checking account 686699774218, handle akhtam
PASS  IAM user sam-intern-akhtam is deleted
PASS  IAM group Clippy-Developers-akhtam is deleted
PASS  customer managed policy ClippyDeveloperPolicy-akhtam is deleted
PASS  no S3 bucket clippy-uploads-akhtam-NNNN is left
PASS  no S3 bucket clippy-finance-akhtam-NNNN is left

TEARDOWN VERIFIED (5/5) in account 686699774218
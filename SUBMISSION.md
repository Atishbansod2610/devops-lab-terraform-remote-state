# Submission

Fork URL: https://github.com/Atishbansod2610/devops-lab-terraform-remote-state

## Files to commit

- [ ] `terraform/` with your `.tf` files (no state, no `.terraform/`)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the error of the second `terraform apply` while the first held the lock. What was written in S3 to cause it (`.tflock`), and what do you do if the process holding the lock crashed (`terraform force-unlock`) and what could go wrong?

**Your answer:**

The second terraform apply failed because the first Terraform process was already holding the state lock.
The error was:
Error: Error acquiring the state lock
Error message: operation error S3: PutObject,
response error StatusCode: 412,
api error PreconditionFailed
Lock Info:
  ID:        f2938bc2-3efb-6a54-a2a3-bc82e283747
  Operation: OperationTypeApply
  Who:       atish@Administrator
  Version:   1.17.3
  I simulated this by forcefully terminating the Terraform process using kill -9. I then ran terraform plan, which showed the stale lock ID:
ca40ebc6-f7ff-a2b0-efc7-877c8fdc5096
I recovered it using:
terraform -chdir=terraform force-unlock ca40ebc6-f7ff-a2b0-efc7-877c8fdc5096
Terraform confirmed that the state was successfully unlocked. I recovered it using:  terraform -chdir=terraform force-unlock ca40ebc6-f7ff-a2b0-efc7-877c8fdc5096
Terraform confirmed that the state was successfully unlocked.

### Q2. Paste `aws s3api list-object-versions` for your state key. Which version would you restore after a bad apply and how did you do it? What did `terraform plan` say afterwards?

**Your answer:**

I used the following command to list the versions of my Terraform state:
aws s3api list-object-versions \
  --bucket clippy-tfstate-atish-686699774218 \
  --prefix clippy/staging/terraform.tfstate \
  --query 'Versions[].[Key,VersionId,LastModified,IsLatest]' \
  --output table
Later on i have downloaded the older version/state of it. Then i have uploaded that it as the current state. That created a new s3 version without the previous versions. 
I changed cache_ttl in terraform/main.tf from "3" back to "300" and ran: terraform -chdir=terraform plan. Then at the final version i changed the parameter 300. 

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

atish@Administrator:~/devops-lab-terraform-remote-state$ ./verify.sh
Your handle (from your IAM user name): atish
== Your code ==
PASS  terraform fmt -check is clean
PASS  a backend "s3" block exists
PASS  the backend uses the bucket clippy-tfstate-atish-686699774218
PASS  the backend uses native locking (use_lockfile = true), not DynamoDB
PASS  the backend has encrypt = true and a key
PASS  no state file, .terraform/ or tfvars committed
PASS  no AWS keys in the repository
== The state bucket ==
PASS  the bucket clippy-tfstate-atish-686699774218 exists
PASS  versioning is Enabled
PASS  default encryption is on
PASS  all four public access block options are on
PASS  the state object clippy/staging/terraform.tfstate exists in the bucket
PASS  the state has at least 3 versions (initial migration, the bad apply, your rollback)
PASS  no stale lock is left (clippy/staging/terraform.tfstate.tflock)
== Terraform and the real world ==
PASS  no local state file: terraform/terraform.tfstate is absent or empty
PASS  the remote state tracks the three parameters
PASS  the three real parameters hold the values in the code (the bad apply is undone)
PASS  terraform plan finds nothing to change

ALL CHECKS PASSED (18/18)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

atish@Administrator:~/devops-lab-terraform-remote-state$ ./verify-teardown.sh
Checking account 686699774218
Your handle: atish
PASS  no parameters under /clippy/atish/staging
PASS  the state bucket clippy-tfstate-atish-686699774218 is gone
PASS  no .terraform/ directory or state file left in terraform/

TEARDOWN VERIFIED (3/3) in account 686699774218

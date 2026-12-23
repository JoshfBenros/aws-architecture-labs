# S3 access controls and IAM

[All labs](../../README.md#hands-on-labs) · **Lab 003** · Hands-on · Auditor permissions pending validation

I tested two different questions. Could someone read a file just by opening its S3 URL? Could I let an auditor read the same kind of file without giving them permission to delete it?

## 1. Opening an object URL

![Initial and final S3 tests returned AccessDenied. A separate capture shows the file contents, with the caller unknown.](diagrams/01-object-access.png)

[Edit this diagram in draw.io](diagrams/01-object-access.drawio)

I uploaded a small text file to a bucket in `us-east-2` with [SSE-S3 encryption](screenshots/encryption.png). I copied the object URL into a browser, then enabled all four bucket-level Block Public Access settings and repeated the check.

| Evidence | What I observed |
| --- | --- |
| [Bucket setting off](screenshots/block-public-access-off.png) | The [initial request](screenshots/initial-response.png) returned `AccessDenied`. |
| [Separate browser capture](screenshots/object-content.png) | The browser displayed the text. I did not capture the caller or the policy that allowed the read. |
| [Bucket setting on](screenshots/block-public-access-on.png) | The [final request](screenshots/final-response.png) returned `AccessDenied`. |

**What changed my understanding.** Turning off a public access block does not grant read permission. A request still needs an applicable allow, and stricter account settings can still apply. The two denials alone cannot establish which setting caused either response.

## 2. Giving an auditor read access

![Proposed IAM policy allows the auditor to read one S3 object. Deletion should be denied if no other grants apply.](diagrams/02-auditor-policy.png)

[Edit this diagram in draw.io](diagrams/02-auditor-policy.drawio)

In a separate IAM exercise, I created an administrator and an auditor. When I reviewed the screenshots, I found that the [dashboard error](screenshots/iam-dashboard.png) was for `iam:GetAccountSummary`. That tells me nothing about the auditor’s S3 access. The delete screenshot stopped at the confirmation prompt, before S3 returned a result.

### Repeatable test plan

I wrote this [example identity policy](policies/auditor-read-object.json) for the retest. It grants only `s3:GetObject` on one key. It has not been deployed. Replace `REPLACE-WITH-LAB-BUCKET` with the private test bucket name before use.

Use a disposable `lab/hello.txt` object with SSE-S3, keep Block Public Access enabled and test in the same account. Give the auditor only the example policy. Check for other grants or explicit denies. Use the exact object key because the policy does not grant bucket listing.

| Caller | Action | Expected result | Observed result |
| --- | --- | --- | --- |
| Lab administrator | Read the file | Allowed | Pending |
| Auditor | Read the file | Allowed | Pending |
| Auditor | Delete the disposable file | Denied | Pending |
| Anonymous client | Read the file using an unsigned request | Denied | Pending |

**How I would verify it.** Confirm the active identity before each signed request. Record the action, response code and whether the file still exists after the delete attempt. If the auditor can read the file but the console cannot list the bucket, check `s3:ListBucket` separately.

## Cleanup checklist

Remove the test policy and temporary identities after the retest. Delete the disposable object, any versions and the lab bucket. Check for remaining resources and charges.

The screenshots are cropped extracts from the original exercises. They omit account details, request identifiers and login information.

[AWS architecture icons](https://aws.amazon.com/architecture/icons/) · [Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) · [S3 permissions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-with-s3-policy-actions.html) · [IAM evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

# Lab 001 · Processing CSV uploads with S3 and Lambda

**Status** · Design only. No AWS resources deployed.

**Question** · How can a function write a report to the same bucket that receives its input without triggering itself again?

A team uploads a CSV of fictional inventory records. A Lambda function should count the data rows, skip the header and write a summary CSV. Both files stay in one private S3 bucket.

### Test plan

| Case | Object key | What to check |
| --- | --- | --- |
| A | `incoming/inventory.csv` | Does the inventory upload start processing? |
| B | `reports/summary.csv` | Does saving the report start another run? |
| C | `incoming/notes.txt` | Does an unrelated file start processing? |

### Prediction

Which cases would trigger Lambda if every newly created object in the bucket qualified? Which should trigger it in the finished design? Explain how the two sets differ.

### Evidence to collect

- Use a small CSV with a header and three fictional records. Check the reported count.
- Compare the object key in each invocation log with the test cases above.
- Confirm the report does not start another run. Test the proposed filter before enabling report writes.
- Record the observed results, remove the lab resources and check for remaining charges.

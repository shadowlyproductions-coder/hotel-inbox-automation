# Hotel Inbox Automation

A hotel guest asks about breakfast and mentions a smell of gas in the same message. Which part should reception see first? This local n8n prototype checks for urgent issues before preparing routine replies. In this example, it puts the message at the top of the staff queue and skips the breakfast draft.

**Demo only.** The workflow uses fictional messages. It has no live inbox, sends no replies and does not contact staff. An urgent flag is a label in the output.

[Open the workflow JSON](./hotel-inbox-automation.json) · [Run the demo](#run-the-demo) · [Review the test results](#test-results)

![n8n execution showing four urgent flags, five messages for staff review and three draft replies merging into one queue](./workflow.png)

## How the workflow makes decisions

I drew on my experience at a hotel front desk to design a queue that helps staff decide what to read first. Each message passes through validation, classification and routing. JavaScript rules record the first matching keyword so a reviewer can trace the decision.

| Route | Example | Output |
| --- | --- | --- |
| Urgent | A guest reports a missing passport and someone entering their room. | Flag for immediate staff attention |
| Staff review | A guest disputes a charge or sends a blank message. | A staff member needs to review the request |
| Suggested reply | A guest asks for late checkout. | A draft that leaves availability for staff to confirm |

The classifier checks emergency and security terms first. It sends unrecognised messages to staff. A draft requires a clear request about one routine topic with no recognised warning words. The workflow marks drafts as awaiting approval. A live approval step would require a separate integration.

The **Staff queue** node combines the three paths in priority order. **Check results** verifies the expected category and route for each test ID and flags missing or duplicate results.

## Run the demo

1. Download [hotel-inbox-automation.json](./hotel-inbox-automation.json) using GitHub’s **Download raw file** button.
2. Open a local n8n instance. With Node.js and npm installed, you can start the version used for this project with `npx n8n@2.50.20`.
3. Create a workflow and choose **Import from File**. Select the downloaded JSON.
4. Select **Execute workflow** and open **Check results**.

The expected verdict is `ALL PASSED` with 12 messages loaded, 12 results received and zero failures. Open **Staff queue** to inspect individual decisions. No third-party credentials are required.

## Test results

| Test set | Result |
| --- | --- |
| 12 planned messages included in the n8n export | All 12 matched their expected categories and routes. Four were flagged as urgent, five went to staff review and three received drafts. |
| 12 additional phrasings tested separately against the exported JavaScript | 11 of 12 were handled safely. This supplementary set is outside the included demo. |

Some additional examples informed changes to the rules. These results describe the test cases only and do not estimate performance on real guest messages.

## Where the rules fail

- **Missed urgency.** “Can someone come to the gym? A guest is lying on the floor.” The word “gym” triggers a routine draft because the rules miss the situation described in the second sentence.
- **False alarm.** “Can I smoke on the balcony?” triggers an urgent flag because the rules match “smoke”.
- **Language coverage.** The keywords are in English. Messages in other languages may fall through to staff review.

The first improvement I would test is a larger set of messages with indirect signs of urgency. I would compare the rules with a language model on previously unseen examples, tracking missed urgent cases separately from false alarms.

## Author

[Viktor Stojanoski](https://viktorski.xyz) · Built with n8n and JavaScript. I used Claude for development guidance and code assistance. The workflow runs locally using rules and templates without calling an AI model.

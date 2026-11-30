# Ladder — learning where automation should stop

[Back to portfolio](../README.md)

I wanted to reduce ticket-preparation work. Ladder combined another technician's fine-tuned circuit-health and diagnostic script with the team's relatively standardized troubleshooting progression.

**A fellow technician's fine-tuned script determines if circuit is unhealthy and offers diagnosis;  Otherwise, Ladder follows the troubleshooting progression based on recorded past repairs.**

**Clean remaining end(s) → swap the BDF-side optic → swap the other end → FIP/OX1 pathway inspection.**

This was implemented planning logic, not an automatic repair or a universal troubleshooting procedure.

## My attempt to adapt it

A new influx of tickets lacked clear guidance for every situation. Technicians developed individual preferences, while random ticket ownership did not reliably identify who would actually do the work.

I used interactive HTML comparisons, per-ticket notes, ticket groupings and repeated bulk runs to try to accommodate those differences.

![Saved comparison showing the reviewer’s interpretation of cleaning with additional inspection](images/ladder-method-review.png)

![Saved review about assisting technicians rather than enforcing a repair sequence](images/ladder-assist-review.png)

![Saved review considering missing readings as a reason for no proposal](images/ladder-missing-data-review.png)

![Chronological crops of three saved bulk comparison reports](images/ladder-bulk-attempts.png)

*Later batches had poorer agreement despite revisions. These are different batches and comparison labels—not a controlled diagnostic-accuracy score.*

## What I learned

In practice, the results became less accurate for my intended use. I could not continue tailoring the tool without overstepping technicians' workflows, so I stopped rather than impose a process they had not agreed to follow.

My contribution was defining the problem, integrating the existing health reader, designing and using the reviews, challenging the results, and recognizing the limit. Metamate 3 assisted implementation and revisions.

*Images are new captures of saved review HTML, cropped and opaque-redacted—not original screenshots from the testing sessions. Saved text and labels are retained; captions, theme styling and answer-box sizing were adjusted for viewing. No operational source is included.*

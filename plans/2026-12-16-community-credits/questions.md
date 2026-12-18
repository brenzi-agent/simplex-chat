# Questions

Open: Q3, Q43, Q44 and Q45. Each answered question is a decision in [2-decisions.md](2-decisions.md).
Q43 to Q45 were found in the review of D45; the plan follows their recommendations until they are answered.

## Q3. May users send credits to each other?

Open. Gifts are step 6 of the order of work (3-spec.md §8), so steps 1 to 5 do not wait for the answer.

- **A. No.** Credits leave a wallet only as payments to services; step 6 is dropped.
- **B. Yes, as gifts in a chat.** Step 6 is built as D18 to D20 decide:
  a gift takes the newest credits, holds up to the whole balance, and is accepted or declined by the recipient.

The recommendation follows the research that the owner commissioned for this question.

## Q43. When every instance of a TEE service stops at once, how does the service continue?

The service key of a TEE service is generated inside a TEE, and the key of the bot's chat database is held with it
(D45, 3-spec.md §1.3). Q44 decides when every instance can stop at once.

- **A. At a new address with a new key.** The keys and the chat database end with the instances.
  SimpleX Chat Ltd lists the new key at the mint and certifies it offline, and users connect again
  through the new address.
- **B. At its address, from a recovery copy.** The instances keep a copy of both keys, encrypted to a key
  that SimpleX Chat Ltd holds offline. SimpleX Chat Ltd can then read the bot's chats, which the TEE header
  states that the server's operator cannot.

Recommendation: A.

## Q44. How does a TEE service keep its keys when a host restarts?

A host restarts for a firmware update or after a failure, and the memory of its instance is lost.

- **A. Two or more instances on separate bare-metal hosts.** A restarted instance receives both keys
  from a running one after its evidence verifies, as a new release does. A second host is paid for,
  and Q43 applies only when every host stops at once.
- **B. One instance, its keys sealed to its host's processor.** A key that the SEV-SNP firmware derives
  from the processor and the release opens them after a restart of the same host; a new release receives them
  from the running one. Q43 applies when that host is lost or replaced.

Recommendation: A.

## Q45. Does a contact without a TEE certificate show a TEE header?

A service whose certificate states TEE evidence is paid only while its evidence names the certificate's key (D45).
Part 1 also shows the header of a contact that sends evidence without such a certificate (product surface 7).

- **A. Yes, without the key check.** Its evidence verifies by AMD's signatures, a SimpleX release statement
  and this chat's security code; the header names the release. Part 1 stays as approved.
- **B. No.** Only a contact whose certificate states TEE evidence has a header, and other contacts' evidence
  is ignored. Product surface 7 changes.

Recommendation: A.

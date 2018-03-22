Our system, in operation, will have 2 phases: Lottery(see Terminology, 2) definition and announcement;
it will also have a way for returning Users(see Terminology, 1) to view their Lottery progress(VP).
During customer meetings and user story creation, further requirements dealing with statistical tracking arose.
***
1. a
    1. The system should accept User Input(see Terminology, 3).
    2. The system should have its own scheduling system.
    3. The system should send out Tweets per User Input, through User's Twitter account.
***
* P2.1: The system, once the entry period is finished, should obtain tweet statistics according to _Entry Conditions_.
* P2.2: Gathering list of legitimate entries, the system should pick a winner.
* P2.3: Once the winner is decided, they shall be informed via mention in a congratulatory tweet through User's Twitter account.
* P2.4: The User is informed via e-mail.
***
* VP.1: Users should be identified by [Twitter account, e-mail address] pairs.
* VP.2: Users should be able to change either of the identifiers with a 2-step verification process.
* VP.3: The system should verify each log-in attempt with a Twitter direct message.
* VP.4: First-time Users should provide their e-mail addresses for identification.
* VP.5: The system, once logged-in, should provide User a list of their Lotteries so far, with fields [Start Date, End Date, Prize, Winner].
* VP.6: The system should offer an option to the User to cancel the ongoing Lotteries.
* VP.7: When a Lottery is cancelled, the system should announce that on User's behalf.
***
* AR.1: There should be a class of users, called Professional Users(see Terminology, 1i), with more features available to them.
* AR.2: Professional Users shall be able to create lotteries on behalf of _other_ Twitter accounts but not their own.
* AR.3: Professional lotteries created this way should require a 2-step verification from both parties.
* AR.4: Professional lotteries should offer a live tracking of retweets, follows from that tweet and follows in general during the lottery duration.
* AR.5: Professional lotteries should also offer a statistic of follower count change for 1 and 3 days from the end of the lottery.
***
Terminology:
1. User: People or organizations, represented by a specific Twitter account, holding lotteries for their own Twitter accounts via our system.
    1. Professional User: People or organizations, represented by a specific Twitter account, holding lotteries for third party Twitter accounts via our system.
2. Lottery: Any marketing activity via Twitter that offers a prize upon its completion, with a specific set of entry conditions; aka _raffle_.
2. User Input: Specific values (or default values if available) for
    * Start and end date [default: current day and 1 week later];
    * Prize [no default value];
    * Entry condition [default: like, retweet, follow];
    * Pre-advertisement, beginning, ending, winner announcements.
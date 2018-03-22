Our system, in operation, will have 2 phases: Lottery(see Terminology, 2) definition and announcement;
it will also have a way for returning Users(see Terminology, 1) to view their Lottery progress(VP).
During customer meetings and user story creation, further requirements dealing with statistical tracking arose.
***
1. Users shall be able to create Lotteries.
    1. The system shall require all 4 categories of User Input(see Terminology, 3).
    2. The system shall authentically tweet on behalf of User's Twitter account.
    3. The system shall tweet automatically, without further User interaction.
    4. The system shall retweet the Lottery tweet per _Reminder_(see Terminology, 3.5).
2. The system shall manage the ending of the Lottery.
    1. The system should Tweet the _ending message_ at the _end date_(see Terminology, 3.4, 3.1).
    2. The system should obtain the list of Twitter users that meet the _Entry Conditions_.
    2. System's own Twitter account should be excluded from the list.
    2. The system shall randomly pick a number of winners from the entrant list. 
    2. The system should inform the winners via mentions through the User's account.
    2. The system should inform the User via their registered e-mail of the ending and the winners.
3. The system should manage in-system User accounts.
    1. Users should be identified by [Twitter account, e-mail address] pairs.
    2. Users shall change either of the identifiers with a 2-step verification process.
    3. The system should verify each log-in attempt with a Twitter direct message.
    4. First-time Users should provide their e-mail addresses for identification.
    5. The User shall view a list of their Lotteries so far, with fields [Start Date, End Date, Prize, Winner].
    5. The User can search previous Lotteries by [Start Date].
    6. The User can cancel the ongoing Lotteries.
    7. The system shall announce cancelled Lotteries on User's behalf.
4. The system shall differentiate between standard Users and Professional Users(see Terminology, 1i).
    1. Professional Users shall be able to create lotteries on behalf of _other_ Twitter accounts that authorize the User; but not their own.
    2. Professional Lotteries created this way should require a 2-step verification from both the User and the Twitter account.
    3. The system shall track Professional Lottery tweet and Twitter account statistics, on an hourly basis, for the lottery duration.
        1. The system shall track the number of retweets of the Lottery tweet.
        2. The system shall track the number of follows from the Lottery tweet.
        3. The system shall track the number of follows in general.
    4. Professional Lotteries shall measure follower count change for 1 and 3 days from the end of the lottery.
5. The system shall manage payment options for Professional Users.
***
Terminology:
1. User: People or organizations, represented by a specific Twitter account, holding lotteries for their own Twitter accounts via our system.
    1. Professional User: People or organizations, represented by a specific Twitter account, holding lotteries for third party Twitter accounts via our system.
2. Lottery: Any marketing activity via Twitter that offers a prize upon its completion, with a specific set of entry conditions; aka. _raffle_.
2. User Input: Specific values (or default values if available) for
    1. Start and end date [default: current day and 1 week later];
    1. Prize and number of winners [default: null and 1];
    1. Entry condition [default: like, retweet, follow];
    1. Pre-advertisement, beginning, ending, winner announcement messages;
    1. Reminder period [default: every other day].
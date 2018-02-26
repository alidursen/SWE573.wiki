2018-02-26:

We know some tasks we expect our system to perform: It'll track one certain tweet (per lottery) and get a list of users that satisfy some criteria in relation to said tweet. At maximum, 
1. it'll fetch those who retweeted the tweet, ([GET statuses/retweeters/ids](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-statuses-retweeters-ids))
2. then from that list, will check who is following the account, ([GET friendships/lookup](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/get-friendships-lookup))
3. then from that sublist, will check who liked the tweet. ([GET favorites/list](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-favorites-list))
* Of course -it should be obvious- our system needs to be able to tweet on behalf of our users.
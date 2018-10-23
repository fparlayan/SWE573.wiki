## Configure the authorization.

`ConfigurationBuilder cb = new ConfigurationBuilder();
        cb.setDebugEnabled(true)
                .setOAuthConsumerKey("YourConsumerKey")
                .setOAuthConsumerSecret("YourConsumerSecret")
                .setOAuthAccessToken("YourAccesToken")
                .setOAuthAccessTokenSecret("YourAccesTokenSecret");`


## Get connection to twitter stream API

`TwitterStream twitterStream = new TwitterStreamFactory(cb.build()).getInstance();`

## Add listener to stream object

`twitterStream.addListener(new StatusListener() {

            @Override
            public void onStatus(Status status) {
                // This method will be populated when a tweet comes.
            }

            @Override
            public void onDeletionNotice(StatusDeletionNotice statusDeletionNotice) {

            }

            @Override
            public void onTrackLimitationNotice(int i) {

            }

            @Override
            public void onScrubGeo(long l, long l1) {

            }

            @Override
            public void onStallWarning(StallWarning stallWarning) {

            }

            @Override
            public void onException(Exception e) {

            }
        });`

## Start tracking tweets for keywords

`FilterQuery tweetFilterQuery = new FilterQuery();
        tweetFilterQuery.track(String.valueOf(YourKeywordListForTweets));`
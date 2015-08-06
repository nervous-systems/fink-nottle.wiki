All functions have identical behaviour:

 - The returned channel, if not supplied, will have a buffer size of 100, which is maximum number of items returned in a single response.  This isn't configurable in the SNS API.
 - Consuming values will result in subsequent fetches, with the values placed in order on the output channel
 - `:maximum` can be used as a convenient alternative to `async/take`

# Example

```clojure
(async/into []
  (sns.channeled/list-subscriptions!
    creds
    {:chan (async/chan 100 (map :protocol))}))
;; => ["lambda" "application" "sns" ...]
```


# [list-platform-applications!](http://docs.aws.amazon.com/sns/latest/APIReference/API_ListPlatformApplications.html)

```clojure
(list-platform-applications! creds
  & [{:keys [maximimum chan close?]}])
```

# [list-endpoints-by-platform-application!](http://docs.aws.amazon.com/sns/latest/APIReference/API_ListEndpointsByPlatformApplication.html)

```clojure
(list-endpoints-by-platform-application! creds arn
  & [{:keys [maximimum chan close?]}])
```

# [list-subscriptions!](http://docs.aws.amazon.com/sns/latest/APIReference/API_ListSubscriptions.html)

```clojure
(list-subscriptions! creds
  & [{:keys [maximimum chan close?]}])
```

# [list-subscriptions-by-topic!](http://docs.aws.amazon.com/sns/latest/APIReference/API_ListSubscriptionsByTopic.html)

```clojure
(list-subscriptions-by-topic! creds arn
  & [{:keys [maximimum chan close?]}])
```

# receive!

```clojure
(receive! creds queue-url
  & [{:keys [maximum wait-seconds visibility-timeout attrs meta]
      :or {maximum 10 wait-seconds 20}
     {:keys [chan close?]}])
```

 - Returned channel contains a stream of messages from `queue-url`
 - As values are consumed, further long-poll HTTP requests are issued transparently
 - The returned channel, if not supplied, will have a buffer of `maximum`
 - The upper limits on `:maximum` (10) and `:wait-seconds` (20) are the defaults
 - If the channel is closed, processing will cease

# batching-sends

```clojure
(batching-sends creds queue-url
  & [{:keys [period-ms threshold in-chan error-chan close?]
      :or {period-ms 200 threshold 10 close? true}}])
```

- Returns a map having keys `:in-chan`, `:error-chan`
- The in channel accepts maps, as per [[sqs/send-message!|sqs#send-message]]
- Before 0.4.7, by default neither channel was buffered - failure to consume a value from `:error-chan` would suspend the processing of values written to `:in-chan`. As of 0.4.7, the `:error-chan` uses a dropping buffer (of 10 items) by default, to avoid suspending reads from `:in-chan` when an error occurs and is not consumed.
- `:period-ms` is the maximum amount of time to wait after a put on `:in-chan` before submitting the pending batch
- `:threshold` (limit is 10, the default) is the size at which to immediately submit the current batch

# batching-deletes

```clojure
(batching-deletes creds queue-url
  & [{:keys [period-ms threshold in-chan error-chan close?]
      :or {period-ms 200 threshold 10 close? true}}])
```

- Identical behaviour to [[batching-sends|sqs.channeled#batching-sends]]
- Accepts message maps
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
- The in channel accepts maps, as per [[sqs/send-message!|fink-nottle.sqs#send-message]]
- By default, neither channel is buffered
- Failure to consume a value from `:error-chan` will suspend the processing of values written to `:in-chan`.  Use a buffered error channel (or actually handle errors) if this behaviour is undesirable.
- `:period-ms` is the maximum amount of time to wait after a put on `:in-chan` before submitting the pending batch
- `:threshold` (limit is 10, the default) is the size at which to immediately submit the current batch

# batching-deletes

```clojure
(batching-deletes creds queue-url
  & [{:keys [period-ms threshold in-chan error-chan close?]
      :or {period-ms 200 threshold 10 close? true}}])
```

- Identical behaviour to [[batching-sends|fink-nottle.sqs.channeled#batching-sends]]
- Accepts message maps
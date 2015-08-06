# Common SQS Functions

## [create-queue!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_CreateQueue.html)

```clojure
(create-queue! creds queue-name & [{:keys [attrs]} {:keys [chan close?]}])
```
  - Channel contains queue URL

### Examples

```clojure
(sqs/create-queue! creds "the-test-queue" {:attrs {:delay-seconds 5}})
;; => "https://sqs.us-east-1.amazonaws.com/151963828411/the-test-queue"

(sqs/get-queue-attribute!
  creds
  "https://sqs.us-east-1.amazonaws.com/151963828411/the-test-queue"
  :delay-seconds)
;; => 5
```

## [send-message!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessage.html)
```clojure
(send-message! creds queue-url
  & [{:keys [attrs delay-seconds body]} {:keys [chan close?]}])

```

 - See [[sqs.channeled/batching-sends|fink-nottle.sqs.channeled#batching-sends]]

### Examples

```clojure
(sqs/send-message! creds url
  {:body "Hello"
   :attrs {:byte-array (byte-array [1 2 3])
           :number 5
           :text "hello"}})
;; => {:id "d05882e7-7f97-4e7d-a1d1-79cc036d231f"
;;     :body-md5 "8b1a9953c4611296a827abf8c47804d7"}
```

## [receive-message!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ReceiveMessage.html)

```clojure
(receive-message! creds queue-url
  & [{:keys [maximum wait-seconds visibility-timeout attrs meta]}
     {:keys [chan close?]}])
```

 - Channel contains a sequence of message maps
 - Defaults to returning `:all` attributes.  Per SQS, `:attrs` is either `:all`, or a sequence of attribute names
 - `:meta` is either `:all`, or a sequence of SQS-level message attributes.
 - See [[sqs.channeled/receive!|fink-nottle.sqs.channeled#receive]]

### Examples

```clojure
(sqs/receive-message! creds url {:meta :all})
;; => ({:body "Hello",
;;      :body-md5 "8b1a9953c4611296a827abf8c47804d7",
;;      :id "d05882e7-7f97-4e7d-a1d1-79cc036d231f",
;;      :receipt-handle ...,
;;      :attrs {:byte-array [1, 2, 3], :number 5N, :text "hello"},
;;      :meta {:sender-id "AIDAJMOESM4MN6COCY62Y",
;;             :approximate-first-receive-timestamp 1438898790773,
;;             :approximate-receive-count 3,
;;             :sent-timestamp 1438898784046}})
```

## [delete-message!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessage.html)
```clojure
(delete-message!
  creds queue-url receipt-handle & [opts {:keys [chan close?]}])
```

- See [[sqs.channeled/batching-deletes|fink-nottle.sqs.channeled#batching-deletes]] and [[processed!|fink-nottle.sqs#processed]]

# Utilities

## queue-size!

```clojure
(queue-size! creds queue-url & [{:keys [chan close?]}])
```
 - Retrieves `:approximate-number-of-messages` attribute

## queue-arn!

```clojure
(queue-arn! creds queue-url & [{:keys [chan close?]}])
```

 - Retrieves `:queue-arn` attribute

## processed!

```clojure
(processed! creds queue-url message & [{:keys [chan close]}])
```

 - Calls [[delete-message!|fink-nottle.sqs#delete-message]], but accepts a
   message map, rather than a direct receipt handle.

## get-queue-attribute!

```clojure
(get-queue-attribute! creds queue-url attr & [{:keys [chan close]}])
```

 - Calls [[get-queue-attributes!|fink-nottle.sqs#get-queue-attributes]], returning a single value
 - Attribute names are kebab-skewered versions of SQS API names, e.g. `:appromixate-number-of-messages-not-visible`, etc.


# Remaining SQS API

## [change-message-visibility!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibility.html)

```clojure
(change-message-visibility!
  creds queue-url receipt-handle visibility-timeout
  & [opts {:keys [chan close?]}])
```
## [change-message-visibility-batch!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibilityBatch.html)

```clojure
(change-message-visibility-batch! creds queue-url messages
  & [opts {:keys [chan close?]}])
```

## [list-dead-letter-source-queues!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ListDeadLetterSourceQueues.html)
```clojure
(list-dead-letter-source-queues!
  creds queue-url & [opts {:keys [chan close?]}])
```


## [delete-message-batch!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessageBatch.html)
```clojure
(delete-message-batch!
  creds queue-url messages
  & [opts {:keys [chan close?]}])
```

- See [[sqs.channeled/batching-deletes|fink-nottle.sqs.channeled#batching-deletes]]

## [delete-queue!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteQueue.html)
```clojure
(delete-queue! creds queue-url & [opts {:keys [chan close?]}])
```

## [get-queue-attributes!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html)
```clojure
(get-queue-attributes!
  creds queue-url attrs
  & [opts {:keys [chan close?]}])
```
 - `:attrs` is `:all`, or a vector of attribute names

## [set-queue-attributes!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SetQueueAttributes.html)

```clojure
(set-queue-attributes!
  creds queue-url name value
  & [opts {:keys [chan close?]}])
```

- AFAICT, SQS only allows setting a single attribute at a time, post-creation.  `fink-nottle.sqs/set-queue-attribute!` is a more honest alias for this function.

## [get-queue-url!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueUrl.html)
```clojure
(get-queue-url! creds queue-name
  & [{:keys [queue-owner-aws-account-id]} {:keys [chan close?]}])
```

## [list-queues!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ListQueues.html)
```clojure
(list-queues! creds & [{:keys [queue-name-prefix]} {:keys [chan close?]}])
```
 - Channel contains a vector of queue names

## [purge-queue!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_PurgeQueue.html)
```clojure
(purge-queue! creds queue-url & [opts {:keys [chan close?]}])
```

## [add-permission!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_AddPermission.html)
```clojure
(add-permission! creds queue-url
  & [{:keys [accounts actions label]} {:keys [chan close?]}])
```

## [remove-permission!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_RemovePermission.html)
```clojure
(remove-permission! creds queue-url label & [opts {:keys [chan close?]}])
```


## [send-message-batch!](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessageBatch.html)

```clojure
(send-message-batch! creds queue-url messages
  & [{:keys [generate-ids]} {:keys [chan close?]}])
```

 - See [[sqs.channeled/batching-sends|fink-nottle.sqs.channeled#batching-sends]]


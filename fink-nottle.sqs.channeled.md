# receive!

```clojure
(receive! creds queue-url
  & [{:keys [maximum wait-seconds visibility-timeout attrs]}
     {:keys [chan close?]}])
````

# batching-sends!

```clojure
(batching-sends creds queue-url
  & [{:keys [period-ms threshold chan close?]
      :or {period-ms 200 threshold 10 close? true}}])
```

# batching-deletes!

```clojure
(batching-deletes creds queue-url
  & [{:keys [period-ms threshold chan close?]
      :or {period-ms 200 threshold 10 close? true}}])
```
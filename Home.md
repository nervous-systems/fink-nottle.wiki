The general signature for functions which correspond directly to their SNS/SQS counerparts is:

```clojure
(operation-name! creds top-level-arg ... &
  [op-args {:keys [chan close?] :or {close? true} :as req-args}])
```

- `creds`, as per [Eulalie](https://github.com/nervous-systems/eulalie), is a map describing either root account credentials, or credentials identifying an IAM/instance-specific role.  A more in-depth explanation of the options is available [on the eulalie.creds page of the Eulalie wiki](https://github.com/nervous-systems/eulalie/wiki/eulalie.creds).  In the simplest case (default region, no IAM role, etc.) `creds` will contain values for `:access-key` & `:secret-key`.
- Each function then accepts zero or more operation-specific arguments
(e.g. table name, key specification, etc.)
- `op-args` is an optional map of service/operation-specific arguments which
haven't been elevated into positional arguments.
- `chan` and `close?` are valid for `req-args`

If using the library with Clojure, blocking/double-bang versions of each
[[fink-nottle.sqs]] & [[fink-nottle.sns]] function are available.

# Namespaces

 - [[fink-nottle.sqs]]
 - [[fink-nottle.sqs.channeled]]
 - [[fink-nottle.sqs.tagged]]

 - [[fink-nottle.sns]]
 - [[fink-nottle.sns.channeled]]

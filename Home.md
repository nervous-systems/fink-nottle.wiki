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
[[fink-nottle.sqs|sqs]] & [[fink-nottle.sns|sns]] function are available.

# Namespaces

 - [[fink-nottle.sqs|sqs]]
 - [[fink-nottle.sqs.channeled|sqs.channeled]]
 - [[fink-nottle.sqs.tagged|sqs.tagged]]
 - [[fink-nottle.sns|sns]]
 - [[fink-nottle.sns.channeled|sns.channeled]]
 - [[fink-nottle.sns.consume|sns.consume]]

# Notes

## Errors

All of the basic SQS/SNS functions return a channel containing no values, or a
single value.  In the event of an error, the channel will contain an
`ExceptionInfo` instance, wrapped around a map with `:type` and `:message` keys.

The `:type` values associated with errors are keywords obtained directly from
the remote API, e.g. `:empty-batch-request`, etc.

## SQS Message Attribute Types

 - In Clojure, byte arrays map back and forth with binary message attributes.  In Clojurescript/Node, [Buffer](https://nodejs.org/api/buffer.html) instances are currently used.
 - Numerical message attributes will be retrieved as either `BigDecimal` or `BigInteger` in Clojure.  In Node/Clojurescript, [bignumber.js](https://github.com/MikeMcl/bignumber.js/)
is used for wrapping retrieved numerical attributes.  To adjust for the
awkwardness of comparing these with their input values, Javascript `Number`
instances are used for integer values having <= 15 digits of precision.  I'm
open-minded about other approaches


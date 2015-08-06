This namespace houses functionality useful to applications intending to verify incoming SNS messages (e.g. via exposed HTTP endpoints).  It's covered in the blog post [Pushing Events Over Websockets with SNS & Elastic Beanstalk](https://nervous.io/clojure/async/sns/eb/docker/2015/06/22/sns-beanstalk-chat/)

Currently this namespace is Clojure-only, as it involves a bunch of wacky host-specific stuff.

# stream->message

```clojure
(stream->message x & [{:keys [encoding] :or {encoding "UTF-8"}}])
```

 - Turns `x`, which is passed to `io/reader`, into a message map suitable for further processing

# string->message

```clojure
(string->message x)
```

 - Converts the given JSON string into a message map suitable for further processing

# verify-message!

```clojure
(verify-message! message region & [key-cache])
```

 - Returns a channel which will contain a single truth value, indicating whether the given message map (as returned by, e.g. `stream->message`) is a valid communication from SNS, within the supplied region.
 - If `key-cache` is supplied, certificates will be reused whenever possible, rather than hitting the network

# make-key-cache

```clojure
(make-key-cache!)
```
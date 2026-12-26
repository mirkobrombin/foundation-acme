# acme

Certificates from Let's Encrypt and other authorities that speak ACME for Foundation programs, after RFC
8555.

- `LetsEncrypt`, `Practice` and `At` make a `Config`. Set `Agrees` once whoever runs the program has
  agreed to the terms, whose address `Terms` tells.
- `Open` enters with the key of an account, and makes the account when there is none with it.
- `Order` asks for a certificate for some hosts and returns an `Order` with a `Proof` for each. Answer
  `Content` under `Path` on port 80 of the host, or put `Text` into a `TXT` record called `Record`.
  Names such as `*.example.org` need the record.
- `Check` tells the authority that the proofs are in place and waits for its checks. `Finish` returns the
  certificate for a key of the server, and `Revoke` takes one back.
- `Look` finds an order again by its `Address`, such as after a restart.
- A `Problem` holds the kind, the reason, the host and the seconds to wait.

`OutsideID` and `OutsideKey` are for authorities that want an account made on their website first. The
proof within TLS, called `tls-alpn-01`, is not known here.

## Use

```
dependency acme ^0.1.0 registry foundation
dependency pubkey ^0.1.1 registry foundation
```

```foundation
import acme
import pubkey

task ordered($account pubkey.PrivateKey) Option<acme.Order> {
    var config = acme.Practice()
    config.Agrees = true
    const opening = acme.Open(config, account)
    const opened = $opening.wait()
    const client = opened else {
        return .None
    }
    const ordering = client.Handle.Order(["example.org", "www.example.org"])
    const made = $ordering.wait()
    const order = made else {
        return .None
    }
    // Now show each proof, call `Check` and then `Finish`.
    .Some(order)
}
```

The package needs OpenSSL 3.2 or later on Linux. Its tests run against a small authority of their own.

## License

MIT OR Apache-2.0.

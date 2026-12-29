# caddy-tls-format

This packages contains three log field filters to log TLS version, cipher suites and curves in a
more readable form.

## Installation

```sh
xcaddy build --with github.com/ueffel/caddy-tls-format
```

## Usage

See [caddy log filter documentation](https://caddyserver.com/docs/caddyfile/directives/log#filter).
There will be two new filters to use:

### tls_version

```caddy-d
<field> tls_version [prefix]
```

* **field** Probably the only sensible field to use here is: `request>tls>version`
* **prefix** string that is added before the TLS version string.

### tls_cipher

```caddy-d
<field> tls_cipher
```

* **field** Probably the only sensible field to use here is: `request>tls>cipher_suite`

### tls_curve

```caddy-d
<field> tls_curve
```

* **field** Probably the only sensible field to use here is: `request>tls>curve` (since Caddy v2.12)

## Example configuration

The following example configuration uses the [Log Transform
Encoder](https://github.com/caddyserver/transform-encoder)

```caddy-d
format filter {
    wrap transform "\"{request>method} {request>uri} {request>proto}\" {request>tls>version}/{request>tls>cipher_suite}/{request>tls>curve}"
    fields {
        request>tls>version tls_version TLSv
        request>tls>cipher_suite tls_cipher
        request>tls>curve tls_curve
    }
}
```

Log output (with and without HTTPS):

```plain
"GET / HTTP/2.0" TLSv1.3/TLS_AES_128_GCM_SHA256/X25519MLKEM768
"GET / HTTP/1.1" -/-/-
```

> For reference the configuration and output without filters:
>
> ```caddy-d
> format transform "\"{requst>method} {request>uri} {request>proto}\" {request>tls>version}/{request>tls>cipher_suite}/{request>tls>curve}"
> ```
>
> Log output:
>
> ```plain
> "GET / HTTP/2.0" 772/4865/4588
> "GET / HTTP/1.1" -/-/-
> ```

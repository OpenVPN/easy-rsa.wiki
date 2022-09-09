## `renew` Why ?

    Because a certificate expired but nothing else changed.

## `renew` How ?

1. Upgrade to EasyRSA Version 3.1.1 - URL Not Available.
2. Use `renew <commonName>`

    This will leave **two** certificate for `<commonName>`.

3. Use `revoke-renewed <commonName> [reason]`

### `revoke-renewed` cannot find certificates for `<commonName>` ?

If an earlier version of `easyrsa` has been used to renewed a certificate:

11. Use `rewind-renew <serialNumber>`

    This will save the files stored by `serialNumber` back to a file named by `<commonName>`.

12. Use `revoke-renewed <commonName> [reason]`

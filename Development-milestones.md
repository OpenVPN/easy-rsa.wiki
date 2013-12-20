This is a quick dev-planning page for estimated version targets for various features.

* Support keypair/request generation with user-specified symmetric ciphers (AES, 3DES, etc)
  * Proposed milestone: v3.1
  * Today's behavior allows for 3DES and no encryption only during `gen-req`
  * This feature is related to separating key/request generation

* Separate key/request generation
  * Proposed milestone: v3.1
  * This feature will allow a new request to be generated from an existing private key
  * It may be useful to allow direct keypair generation as well without the request
  * A possible benefit/use is to allow DN changes in the request without mandating a new key

* Additional passphrase input support
  * Proposed milestone: v3.1
  * This feature will allow the passphrase to be supplied by a variety of methods supported by OpenSSL
  * OpenSSL supports: interactive, env-var, file, and pipe methods
  * Multiple operations can be batched better without interactive password prompts
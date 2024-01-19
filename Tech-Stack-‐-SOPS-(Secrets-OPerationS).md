# What is SOPS

[SOPS](https://github.com/getsops/sops) (Secrets OPerationS) is a tool for safely encrypting, decrypting, and managing secrets in files. It plays a crucial role in ensuring the protection of sensitive information within configuration files, especially when integrated with version control systems like Git. Confidential information is never retained in plain text. SOPS File: A file that has been encrypted by SOPS. It can be in YAML, JSON, ENV, INI and BINARY formats.

# Encryption / Decryption process

SOPS works by encrypting the contents of a file using one or more master keys. These master keys can be managed by various key management services such as:
* AWS KMS
* GCP KMS 
* Azure Key Vault 
* PGP key 
* Age key 

When a user needs to access or edit the secrets, SOPS decrypts the file using the appropriate master key, allows the user to make changes, and then re-encrypts the file with the same key.


The file [keys.enc.yaml](https://github.com/tarasglek/chatcraft.org/blob/643435039291f75ab3229ac12c5e9d4a5e921546/sops/keys.enc.yaml#L5-L9) shows the currently encrypting using the age key: 

```yaml
sops:
  kms: []
  gcp_kms: []
  azure_kv: []
  hc_vault: []
  age:
    - recipient: age10046dq0uszmlxjlzh9eycahjdf8gu0glwpxcpgu668zvqx9z24msr5ch3n
      enc: |
        -----BEGIN AGE ENCRYPTED FILE-----
        YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IFgyNTUxOSBSbmx0ODgxN3hkejlXRzln
        aXVIY1BNMG5JYWZYNXVWakpkV2NacDFiaFRvCklPNVBwV3hRZHBNc3dhZmt6R1Fn
        TmcyYVpBNGlCdzk5RnVXb3ZkbmVVV28KLS0tIGVydWgvbE9vNTR0OWV3QmpZLzB1
        SnIrcm9HYW5MQVZaR1UvRHBpLzdraHMKF63sw08pXQngHh3blbbjUpELyeXm9k3t
        jKOiX/cyr+Kjk3PmdWzCUqrUwZqaxSobZwUyEa5GM+wlztJLyR02wQ==
        -----END AGE ENCRYPTED FILE-----
```

## Encryption

When you create a file using SOPS, it automatically employs the encryption method of your choice to encrypt the file before saving it to your storage. This entire process occurs without any manual intervention. Consequently, if you attempt to open the file using a different text editor, you won’t be able to access its content due to the encryption.


## Decryption

When you open an encrypted file with SOPS, it takes care of both decrypting the file and presenting its contents to you. 

# Mainly Used Flags

* -e, --encrypt: Encrypts a file.
* -d, --decrypt: Decrypts an encrypted file.
* -i, --in-place: Encrypt or decrypt a file in place, modifying the original file.
* --rotate: Re-encrypts an encrypted file with new keys as specified in the `.sops.yaml` configuration file.

# SSH Keys vs Age Keys

## SSH Keys

* Public and private key-pair
* SSH keys are primarily used for authenticating users to servers over SSH (Secure Shell) protocol.
* They are widely used for secure remote login, secure file transfer (SCP, SFTP), and other secure network services.
* SSH keys come in different types, such as RSA, ECDSA, and Ed25519, each with its own security properties and key lengths.
* SSH keys are part of a broader SSH protocol that includes features like port forwarding, tunneling, and more.

## Age Keys

* Public and private key-pair
* Age keys are designed specifically for file encryption, with a focus on simplicity and modern cryptography.
* Age uses streamlined, secure cryptographic primitives like X25519 for key exchange and ChaCha20-Poly1305 for encryption.
* Age is not a protocol for remote authentication or login; it's a tool for encrypting and decrypting files.
* Age keys are meant to be easier to use than PGP, with a simpler user experience and less complexity.

When a file is encrypted with age using multiple recipients' public keys, each recipient can decrypt the file using their own private key. Here's how it works
Encryption
When encrypting a file with age, you can specify multiple recipients by providing multiple public keys. The encryption process will include a separate encrypted copy of the file's encryption key for each recipient. This means that the file contains multiple "headers," one for each recipient, and each header can only be decrypted by the corresponding private key.
Decryption
When a recipient wants to decrypt the file, they use their private key to decrypt their specific header to retrieve the file's encryption key. Once they have the file's encryption key, they can decrypt the rest of the file to access the secrets.

The file [keys.enc.yaml](https://github.com/tarasglek/chatcraft.org/blob/643435039291f75ab3229ac12c5e9d4a5e921546/sops/keys.enc.yaml#L10-L18) shows the recipients' public age keys:

```yaml
  age:
    - recipient: age10046dq0uszmlxjlzh9eycahjdf8gu0glwpxcpgu668zvqx9z24msr5ch3n
      enc: |
        -----BEGIN AGE ENCRYPTED FILE-----
        YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IFgyNTUxOSBSbmx0ODgxN3hkejlXRzln
        aXVIY1BNMG5JYWZYNXVWakpkV2NacDFiaFRvCklPNVBwV3hRZHBNc3dhZmt6R1Fn
        TmcyYVpBNGlCdzk5RnVXb3ZkbmVVV28KLS0tIGVydWgvbE9vNTR0OWV3QmpZLzB1
        SnIrcm9HYW5MQVZaR1UvRHBpLzdraHMKF63sw08pXQngHh3blbbjUpELyeXm9k3t
        jKOiX/cyr+Kjk3PmdWzCUqrUwZqaxSobZwUyEa5GM+wlztJLyR02wQ==
        -----END AGE ENCRYPTED FILE-----
    - recipient: age19j4d6v9j7rx5fs629fu387qz4zmlpsqjexa4s08tkfrrmfdl5cwqjlaupd
      enc: |
        -----BEGIN AGE ENCRYPTED FILE-----
        YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IFgyNTUxOSBic0I3WWVhTWVxL09mbGdV
        cUw4UFVCUzkvcll5ZXg4dUo0WjlFUEtKcXh3Cko4bnl4ck85WVZpb3NZVXUrbGFi
        cldwNkhlejFqV1l3OWIwVDYwaE95aXcKLS0tIDhMaWQ3N2xNQnlyRzVUb1BKd2Rs
        d2F1UVR3VngwT3d5Y0ZEY0ptaHBhelkKGCXPioUY7bRkTOAUEPUqUzkUBoGvIb53
        ytUckVSr/w+wbOLC6CCccitVPFRFQQXnzs+m8mfl+RVi+wam8i1Uuw==
        -----END AGE ENCRYPTED FILE-----
    - recipient: age1vclfejz2548kv59h0pv8rnfuu2ynqqa23gw30jgf2kjzxcpw9qaqh7cjnm
      enc: |
        -----BEGIN AGE ENCRYPTED FILE-----
        YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IFgyNTUxOSBNdVR2K2hMWkprZ3hLV3hD
        WVdZTjZ3K2EvMzc4Q2hCSnZQVXU5VnpuRG1rCmwwNk9MY1RDVnBvQWVqSGlLRDFa
        Qnc3YkxkeVBqUWNnM0RHYnVaTGE2eE0KLS0tIG44elkrWms2RVhzdlJvUGJ3Vy9S
        RHQ5TzN1bzlJdkp2a2dtRVJnUXUydzAKXwRp1PLditjvHeg++TH5ovh+6c2Yz0XZ
        m93N4mP4S3FBamQHv0rtbGY+YR9YkQbmYhYU/neG09bJjn2Qp/YoTw==
        -----END AGE ENCRYPTED FILE-----
```

## ssh-to-age

SSH keys can be used with age (via `ssh-to-age`) to encrypt data with sops, leveraging existing SSH infrastructure for a different purpose (file encryption). The actual encryption and decryption of the file are performed by age when you use age keys with sops.

# Using SOPS in ChatCraft
Check out this guide [Working with Secrets using sops](https://github.com/tarasglek/chatcraft.org/blob/main/README.sops.md) for the process.

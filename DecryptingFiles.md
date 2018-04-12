Decrypting Files
================

To decrypt a message, create a new `Decryptor` object. Add to its ring the secret key of each expected message recipient, and the public key of each expected message signer. Then run the `decrypt()` method of the `Decryptor` -- this will attempt to decrypt the message using one of the secret keys on the ring flagged as `forDecryption` (and that has its passphrase supplied), and verify the message using one of the keys on the ring flagged as `forVerification`. See [[KeyRings]] for examples of how to load keys and manipulate their usage flags.

Note that you can reuse `Decryptor` objects (including sharing the same `Decryptor` among multiple threads) -- just be careful with [[MultiThreading]].

The following examples will all use a `Decryptor` configured with Alice's secret key and Bob's public key (so as to decrypt messages for Alice, and verify that they have been signed by either Alice or Bob):
```java
Decryptor decryptor = new Decryptor(
    new Key(new File("/path/to/alice-sec.gpg"), "password123"),
    new Key(new File("/path/to/bob-pub.gpg"))
);
```

Note that you need to first [[supply the passphrase|KeyRings#Setting Passphrases]] for a secret key before using it to sign or decrypt a message. In the above example, the passphrase `password123` was supplied to the `Key` constructor for Alice's key (which will be used as the passphrase for all of that key's subkeys).

If you attempt to decrypt a message that was not encrypted for a secret key on the `Decryptor` object's ring (or is on the ring, but without a passphrase supplied or not flagged as `forVerification`), a `DecryptionException` will be raised with an exception message "no suitable decryption key found".

Decrypting Files
----------------

You can decrypt a file by supplying the existing "ciphertext" (encrypted) version of the file as one `java.io.File` object, and the desired location of the "plaintext" (decrypted) version of the file as a second `java.io.File` object. If the second file already exists, it will be overwritten (and you'll get an `IOException` if you try to use the same location for both the plaintext and ciphertext files). For example, this decrypts "path/to/ciphertext.txt.gpg" to "path/to/plaintext.txt":
```java
decryptor.decrypt(
    new File("path/to/ciphertext.txt.gpg"),
    new File("path/to/plaintext.txt")
);
```
This is equivalent to the following GnuPG command:
```shell
gpg --decrypt --output path/to/plaintext.txt path/to/ciphertext.txt.gpg
```

The file extensions aren't important -- you could simply name the plaintext file "path/to/foo" and ciphertext "path/to/bar". Typically an extension of `.gpg` (like `foo.txt.gpg`) is used to indicate a file decrypted as a PGP message, and an extension of `.asc` (like `foo.txt.asc`) to indicate a file decrypted as a PGP message and encoded with ASCII Armor (although sometimes these extensions are used interchangeably, or other file-naming conventions are used).

ASCII Armor
-----------

ASCII Armor Base64-encodes a PGP message so that it's safe to copy and paste as text into email messages or other files or applications. Despite its name, it doesn't provide any additional security properties (its "armor" protects PGP messages from inadvertent corruption when embedded in other files, rather than "armoring" against decryption or deliberate modification by third parties). ASCII Armor also conveniently declares what kind of data is encoded within its armor via a header and footer like this (making it easier to figure out what you've been given when someone gives you a `.gpg` or `.asc` file):
```
-----BEGIN PGP MESSAGE-----
Version: GnuPG v1

jA0EAwMCRPdXu3qZeLBgySHwRvh2vWI8YHXCNDwHDzkMr6ZoR9iZFDM8gaWyIz1T
x/o=
=AqCM
-----END PGP MESSAGE-----
```

JPGPJ reads armored key files and encrypted messages transparently, so you don't need to do anything special to decrypt a PGP message encoded with ASCII Armor.

Decrypting Streams
------------------

You can decrypt directly from a `java.io.InputStream` to a `java.io.OutputStream`. The `Decryptor` does not call `close()` on the `InputStream` nor `flush()` or `close()` on the `OutputStream` (so you should, if appropriate).
```java
InputStream input = new URL("http://example.com/ciphertext.txt.gpg").openStream();

URLConnection post = new URL(
    "http://example.com/plaintext.txt").openConnection();
post.setDoOutput(true);
InputStream output = post.getOutputStream();

decryptor.decrypt(input, output);
input.close();
output.close();
```
This is equivalent to the following GnuPG command:
```shell
curl http://example.com/ciphertext.txt.gpg |
    gpg --decrypt |
    curl --data-binary @- http://example.com/plaintext.txt
```

Original File Metadata
----------------------

PGP allows some optional metadata to be supplied with a message, such as the original file's name, last-modified date, and line-ending normalization. You can safely ignore this metadata, but it may be useful for certain use cases -- if you trust the message signer to have supplied legitimate values for the metadata (and even if you do trust the signer, it's still a good idea to validate the metadata contains reasonable values, like the message's modified date isn't from the future, or that the filename doesn't include any slashes, etc).

The following example uses the metadata extracted from the decrypted message to set the decrypted file's last-modified date and name:
```java
File plaintext = new File("path/to/plaintext.txt");
FileMetadata metadata = decryptor.decrypt(
    new File("path/to/ciphertext.txt.gpg"),
    plaintext
);

if (metadata.getLastModified() > 0 &&
        metadata.getLastModified() < System.currentTimeMilis())
    plaintext.setLastModified(metadata.getLastModified());

if (metadata.getName().length() > 0 &&
        Pattern.matches("[\\w\\.\\-]+", metadata.getName())) {
    File renamed = new File("path/to", metdata.getName());
    if (!renamed.exists())
        plaintext.renameTo(renamed);
}
```

Decrypting Without Verification
-------------------------------

When decrypting a message, a `Decryptor` will also attempt to verify that the message has been signed by at least one of the keys on its ring flagged as `forVerification`. By default, all keys on a `Decryptor` object's ring will be flagged as `forVerification`.

### No verification

To avoid verifying a message entirely, set the `Decryptor` object's `verificationRequired` property to `false`:
```java
decryptor.setVerificationRequired(false);
decryptor.decrypt(
    new File("path/to/ciphertext.txt.gpg"),
    new File("path/to/plaintext.txt")
);
```
This is equivalent to the following GnuPG command:
```shell
gpg --decrypt --skip-verify \
    --output path/to/plaintext.txt path/to/ciphertext.txt.gpg
```

If you do not explicitly set the `Decryptor` object's `verificationRequired` property to `false` and the message was not signed, or was not signed with a key on the `Decryptor` object's ring flagged as `forVerification`, a `VerificationException` will be raised with an exception message "content not signed with a required key".

### Limiting the verification keys

To allow only a subset of keys on a ring to be used for verification, you must explicitly turn off the `forVerification` flags of the keys for which you don't want to use for verification:
```java
Decryptor decryptor = new Decryptor(
    new Key(new File("/path/to/alice-sec.gpg"), "password123"),
    new Key(new File("/path/to/bob-pub.gpg"))
);
for (Key key: decryptor.getRing().findAll("alice"))
    for (Subkey subkey: key.getSubkeys())
        subkey.setForVerification(false);
decryptor.decrypt(
    new File("path/to/ciphertext.txt.gpg"),
    new File("path/to/plaintext.txt")
);
```
In the above example, we load Alice's secret key and Bob's public key, and then turn off the `forVerification` flag on Alice's subkeys -- so the `Decryptor` will attempt to decrypt files with Alice's key, and verify that they were signed by Bob. In GnuPG, you might accomplish something similar by limiting the keys in your keystore to only Alice's and Bob's (or specifying a custom keyring with `--no-default-keyring --keyring path/to/keyring.gpg`), and marking Alice's key as never trusted.

See [[KeyRings#Setting Usage Flags]] for further details on subkey usage flags.

Compression Options
-------------------

JPGPJ can handle messages compressed with any of the compression options specified in RFC 4880:
* Uncompressed
* ZIP
* ZLIB
* BZip2

Symmetric Decryption
--------------------

If a message has been encrypted with a passphrase (in place of, or in addition to, a key), you can decrypt it using the same passphrase by setting the `symmetricPassphrase` property of a `Decryptor` object. For example, if you were to set up a `Decryptor` without any keys (and turned verification off, since you didn't supply any keys for verification), but provide it with a `symmetricPassphrase`, the `Decryptor` will attempt to use the passphrase to decrypt the message:
```java
Decryptor decryptor = new Decryptor();
decryptor.setVerificationRequired(false);
decryptor.setSymmetricPassphrase("the eagle flies at midnight");
decryptor.decrypt(
    new File("path/to/ciphertext.txt.gpg"),
    new File("path/to/plaintext.txt")
);
```
If you were to set up the `Decryptor` with Alice's secret key and Bob's public key (like most of the examples on this page), and also supply the `Decryptor` with a `symmetricPassphrase`, it will attempt to decrypt the message with Alice's key if the message was encrypted for Alice's key; but if the message was not encrypted with Alice's key, it will attempt to decrypt the message with the provided passphrase (and then verify the message's signature with either Alice's key or Bob's key):
```java
Decryptor decryptor = new Decryptor(
    new Key(new File("/path/to/alice-sec.gpg"), "password123"),
    new Key(new File("/path/to/bob-pub.gpg"))
);
decryptor.setSymmetricPassphrase("the eagle flies at midnight");
decryptor.decrypt(
    new File("path/to/ciphertext.txt.gpg"),
    new File("path/to/plaintext.txt")
);
```

Supported Decryption Algorithms
-------------------------------

JPGPJ can handle any of the encryption algorithms specified in RFC 4880:
* Unencrypted
* IDEA
* TripleDES
* CAST5
* Blowfish
* AES128
* AES192
* AES256
* Twofish

Plus the Camellia family (RFC 5581):
* Camellia128
* Camellia192
* Camellia256

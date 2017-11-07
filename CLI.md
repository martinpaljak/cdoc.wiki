**NOTE: replace `cdoc` with `cdoc.exe` on Windows and `java -jar cdoc.jar` on Unix.**

# Usage
CDOC utility tries to do the _"right thing"_ (DWIM) most of the time. That is, if given a bunch of .cdoc files as arguments, it will try decrypt them. If given a bunch of usual files as arguments, encrypts them.

**Recipients**

Argument to `-r` option is interpreted as:
- a file containing a certificate (either PEM or DER format) of the recipient, if the file exist
- an Estonian ID code, if it matches the pattern
- without specifying a recipient, the certificate from the connected card is used
- if all of above fails, encryption fails.

**Decryption keys**
- You need to have a connected EstEID card to decrypt, by default
- Specify `-k` with a path to a software key to enforce decryption with the key.

**Output or multiple files**
- If encrypting just a single file, an encrypted file with the same name will be created next to it
- Alternatively specify `-o` as a path to a non-existing file to write the encrypted file to
- `-o` can also point to a writable directory for decrypting the files elsewhere than the `$CWD`
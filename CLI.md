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


### Decrypt a .cdoc file
 * Decrypt a file
        cdoc -d <file>


## Encrypt files
 * Specify recipients with `-r`

        cdoc -r 38207162722

 * Encrypt a file to yourself and Martin, with ID-code 38207162722
 
        cdoc -e <file> -r 38207162722

 * Encrypt two files to two persons, writing the output to somefile.cdoc

        cdoc file1.txt file2.txt 38207162722 38207162766 -o somefile.cdoc
 
 * If all arguments are existing files or valid ID-codes, they are used as intended.

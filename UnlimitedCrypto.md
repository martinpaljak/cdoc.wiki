## Note about Oracle JDK
 * Requires "Unlimited Strength Jurisdiction Policy Files"
 * Download for Java 1.8: http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html

After downloading and unpacking, installing looks something like:

```shell
cd /Library/Java/JavaVirtualMachines/jdk1.8.0_151.jdk/Contents/Home/jre/lib/security/
cp ~/Downloads/UnlimitedJCEPolicyJDK8/* .
```

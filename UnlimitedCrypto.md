## Oracle Java 1.8, before Update 151
 * Requires "Unlimited Strength Jurisdiction Policy Files"
 * Download for Java 1.8: http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html

After downloading and unpacking, installing looks something like (OSX):

```shell
cd /Library/Java/JavaVirtualMachines/jdk1.8.0_151.jdk/Contents/Home/jre/lib/security/
cp ~/Downloads/UnlimitedJCEPolicyJDK8/* .
```

## Oracle Java 1.8 update 151 and later
* Set `crypto.policy=unlimited` in `$JAVA_HOME/lib/security/java.security`
* The utility tries to do that itself. Run with `sudo` in case of access issues.

## Oracle Java 9
* Policy should be enabled by default.

## OpenJDK 1.8
* Everything should work by default
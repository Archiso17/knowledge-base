# List aliases

![Pasted image 20260514165020](../assets/pasted-image-20260514165020.png)
```bash
keytool -list -v \ -keystore /opt/jboss/standalone/data/example.jceks \ -storetype JCEKS \ -storepass cs-secret
```

![Pasted image 20260514165056](../assets/pasted-image-20260514165056.png)
```bash

# List aliases 
$JBOSS_HOME/bin/elytron-tool.sh credential-store \ --location /opt/jboss/standalone/data/example.jceks \ --password cs-secret \ --aliases
```

![Pasted image 20260514165148](../assets/pasted-image-20260514165148.png)
```java
import java.security.KeyStore; import javax.crypto.SecretKey; import java.io.FileInputStream; KeyStore ks = KeyStore.getInstance("JCEKS"); ks.load(new FileInputStream("example.jceks"), "cs-secret".toCharArray()); // The entry password == the store password for Elytron stores SecretKey key = (SecretKey) ks.getKey( "keystorepw", "cs-secret".toCharArray() ); System.out.println(new String(key.getEncoded()));
	
```
----
A few important nuances:

**What "decode" actually means here:** The `.jceks` format uses 3DES symmetric encryption. The store passphrase (`cs-secret` in your case) is the decryption key. Without it, the file is opaque — there's no practical way to brute-force a JCEKS store because the iteration count is high and JDK doesn't expose raw bytes easily.

**Where the file lives on your AlmaLinux server:**

```
$JBOSS_HOME/standalone/data/example.jceks
```

The path resolves from `jboss.server.data.dir` which defaults to `standalone/data/`.

**If you lost the passphrase,** the only recovery path is to delete the store, recreate it with a new passphrase, and re-add all aliases. This is why storing the store passphrase itself securely (in a secrets manager, HSM, or at minimum a root-only file) is important.

**For your production/UAT Elytron setup,** Method 2 (`elytron-tool.sh`) is the right tool day-to-day. Method 3 is useful if you ever need to migrate credential stores between environments programmatically.

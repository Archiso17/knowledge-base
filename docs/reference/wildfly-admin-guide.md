# Add the socket binding

This document is a guide to the setup, administration, and configuration of WildFly.

Before continuing, you should know how to download, install and run WildFly. For more information on these steps, refer here: [Getting Started Guide](https://docs.wildfly.org/27/Getting_Started_Guide.html).

The examples in this guide are largely expressed as XML configuration file excerpts, or by using a representation of the de-typed management model.

WildFly can be booted in two different modes. A *managed domain* allows you to run and manage a multi-server topology. Alternatively, you can run a *standalone server* instance.

For many use cases, the centralized management capability available via a managed domain is not necessary. For these use cases, a WildFly instance can be run as a "standalone server". A standalone server instance is an independent process, much like an JBoss Application Server 3, 4, 5, or 6 instance is. Standalone instances can be launched via the `standalone.sh` or `standalone.bat` launch scripts.

If more than one standalone instance is launched and multi-server management is desired, it is the user’s responsibility to coordinate management across the servers. For example, to deploy an application across all of the standalone servers, the user would need to individually deploy the application on each server.

It is perfectly possible to launch multiple standalone server instances and have them form an HA cluster, just like it was possible with JBoss Application Server 3, 4, 5 and 6.

One of the primary new features of WildFly is the ability to manage multiple WildFly instances from a single control point. A collection of such servers is referred to as the members of a "domain" with a single Domain Controller process acting as the central management control point. All of the WildFly instances in the domain share a common management policy, with the Domain Controller acting to ensure that each server is configured according to that policy. Domains can span multiple physical (or virtual) machines, with all WildFly instances on a given host under the control of a special Host Controller process. One Host Controller instance is configured to act as the central Domain Controller. The Host Controller on each host interacts with the Domain Controller to control the lifecycle of the application server instances running on its host and to assist the Domain Controller in managing them.

When you launch a WildFly managed domain on a host (via the `domain.sh` or `domain.bat` launch scripts) your intent is to launch a Host Controller and usually at least one WildFly instance. On one of the hosts the Host Controller should be configured to act as the Domain Controller. See [Domain Setup](#Domain_Setup) for details.

The following is an example managed domain topology:

Each "Host" box in the above diagram represents a physical or virtual host. A physical host can contain zero, one or more server instances.

When the domain.sh or domain.bat script is run on a host, a process known as a Host Controller is launched. The Host Controller is solely concerned with server management; it does not itself handle application server workloads. The Host Controller is responsible for starting and stopping the individual application server processes that run on its host, and interacts with the Domain Controller to help manage them.

Each Host Controller by default reads its configuration from the `domain/configuration/host.xml` file located in the unzipped WildFly installation on its host’s filesystem. The `host.xml` file contains configuration information that is specific to the particular host. Primarily:

- the listing of the names of the actual WildFly instances that are meant to run off of this installation.
- configuration of how the Host Controller is to contact the Domain Controller to register itself and access the domain configuration. This may either be configuration of how to find and contact a remote Domain Controller, or a configuration telling the Host Controller to itself act as the Domain Controller.
- configuration of items that are specific to the local physical installation. For example, named interface definitions declared in `domain.xml` (see below) can be mapped to an actual machine-specific IP address in `host.xml`. Abstract path names in `domain.xml` can be mapped to actual filesystem paths in `host.xml`.

One Host Controller instance is configured to act as the central management point for the entire domain, i.e. to be the Domain Controller. The primary responsibility of the Domain Controller is to maintain the domain’s central management policy, to ensure all Host Controllers are aware of its current contents, and to assist the Host Controllers in ensuring any running application server instances are configured in accordance with this policy. This central management policy is stored by default in the `domain/configuration/domain.xml` file in the unzipped WildFly installation on Domain Controller’s host’s filesystem.

A `domain.xml` file must be located in the `domain/configuration` directory of an installation that’s meant to run the Domain Controller. It does not need to be present in installations that are not meant to run a Domain Controller; i.e. those whose Host Controller is configured to contact a remote Domain Controller. The presence of a `domain.xml` file on such a server does no harm.

The `domain.xml` file includes, among other things, the configuration of the various "profiles" that WildFly instances in the domain can be configured to run. A profile configuration includes the detailed configuration of the various subsystems that comprise that profile (e.g. an embedded JBoss Web instance is a subsystem; a JBoss TS transaction manager is a subsystem, etc). The domain configuration also includes the definition of groups of sockets that those subsystems may open. The domain configuration also includes the definition of "server groups":

A server group is set of server instances that will be managed and configured as one. In a managed domain each application server instance is a member of a server group. (Even if the group only has a single server, the server is still a member of a group.) It is the responsibility of the Domain Controller and the Host Controllers to ensure that all servers in a server group have a consistent configuration. They should all be configured with the same profile and they should have the same deployment content deployed.

The domain can have multiple server groups. The above diagram shows two server groups, "ServerGroupA" and "ServerGroupB". Different server groups can be configured with different profiles and deployments; for example in a domain with different tiers of servers providing different services. Different server groups can also run the same profile and have the same deployments; for example to support rolling application upgrade scenarios where a complete service outage is avoided by first upgrading the application on one server group and then upgrading a second server group.

An example server group definition is as follows:

```xml
<server-group name="main-server-group" profile="default">
    <socket-binding-group ref="standard-sockets"/>
    <deployments>
        <deployment name="foo.war_v1" runtime-name="foo.war" />
        <deployment name="bar.ear" runtime-name="bar.ear" />
    </deployments>
</server-group>
```

A server-group configuration includes the following required attributes:

- name — the name of the server group
- profile — the name of the profile the servers in the group should run

In addition, the following optional elements are available:

- socket-binding-group — specifies the name of the default socket binding group to use on servers in the group. Can be overridden on a per-server basis in `host.xml`. If not provided in the `server-group` element, it must be provided for each server in `host.xml`.
- deployments — the deployment content that should be deployed on the servers in the group.
- deployment-overlays — the overlays and their associated deployments.
- system-properties — system properties that should be set on all servers in the group
- jvm — default jvm settings for all servers in the group. The Host Controller will merge these settings with any provided in `host.xml` to derive the settings to use to launch the server’s JVM. See [JVM settings](#JVM_settings) for further details.

Each "Server" in the above diagram represents an actual application server instance. The server runs in a separate JVM process from the Host Controller. The Host Controller is responsible for launching that process. (In a managed domain the end user cannot directly launch a server process from the command line.)

The Host Controller synthesizes the server’s configuration by combining elements from the domain wide configuration (from `domain.xml` ) and the host-specific configuration (from `host.xml` ).

Which use cases are appropriate for managed domain and which are appropriate for standalone servers? A managed domain is all about coordinated multi-server management — with it WildFly provides a central point through which users can manage multiple servers, with rich capabilities to keep those servers' configurations consistent and the ability to roll out configuration changes (including deployments) to the servers in a coordinated fashion.

It’s important to understand that the choice between a managed domain and standalone servers is all about how your servers are managed, not what capabilities they have to service end user requests. This distinction is particularly important when it comes to high availability clusters. It’s important to understand that HA functionality is orthogonal to running standalone servers or a managed domain. That is, a group of standalone servers can be configured to form an HA cluster. The domain and standalone modes determine how the servers are managed, not what capabilities they provide.

So, given all that:

- A single server installation gains nothing from running in a managed domain, so running a standalone server is a better choice.
- For multi-server production environments, the choice of running a managed domain versus standalone servers comes down to whether the user wants to use the centralized management capabilities a managed domain provides. Some enterprises have developed their own sophisticated multi-server management capabilities and are comfortable coordinating changes across a number of independent WildFly instances. For these enterprises, a multi-server architecture comprised of individual standalone servers is a good option.
- Running a standalone server is better suited for most development scenarios. Any individual server configuration that can be achieved in a managed domain can also be achieved in a standalone server, so even if the application being developed will eventually run in production on a managed domain installation, much (probably most) development can be done using a standalone server.
- Running a managed domain mode can be helpful in some advanced development scenarios; i.e. those involving interaction between multiple WildFly instances. Developers may find that setting up various servers as members of a domain is an efficient way to launch a multi-server cluster.

For both a managed domain or a standalone server, a number of common configuration concepts apply:

An extension is a module that extends the core capabilities of the server. The WildFly core is very simple and lightweight; most of the capabilities people associate with an application server are provided via extensions. An extension is packaged as a module in the `modules` folder. The user indicates that they want a particular extension to be available by including an `<extension/>` element naming its module in the `domain.xml` or `standalone.xml` file.

```xml
<extensions>
    [...]
    <extension module="org.jboss.as.transactions"/>
    <extension module="org.jboss.as.webservices" />
    <extension module="org.jboss.as.weld" />
    [...]
    <extension module="org.wildfly.extension.undertow"/>
</extensions>
```

The most significant part of the configuration in `domain.xml` and `standalone.xml` is the configuration of one (in `standalone.xml`) or more (in `domain.xml`) "profiles". A profile is a named set of subsystem configurations. A subsystem is an added set of capabilities added to the core server by an extension (see "Extensions" above). A subsystem provides servlet handling capabilities; a subsystem provides an Jakarta Enterprise Beans container; a subsystem provides Jakarta Transactions, etc. A profile is a named list of subsystems, along with the details of each subsystem’s configuration. A profile with a large number of subsystems results in a server with a large set of capabilities. A profile with a small, focused set of subsystems will have fewer capabilities but a smaller footprint.

The content of an individual profile configuration looks largely the same in `domain.xml` and `standalone.xml`. The only difference is `standalone.xml` is only allowed to have a single profile element (the profile the server will run), while `domain.xml` can have many profiles, each of which can be mapped to one or more groups of servers.

The contents of individual subsystem configurations look exactly the same between `domain.xml` and `standalone.xml`.

A logical name for a filesystem path. The `domain.xml`, `host.xml` and `standalone.xml` configurations all include a section where paths can be declared. Other sections of the configuration can then reference those paths by their logical name, rather than having to include the full details of the path (which may vary on different machines). For example, the logging subsystem configuration includes a reference to the " \`jboss.server.log.dir\`" path that points to the server’s " \`log\`" directory.

```xml
<file relative-to="jboss.server.log.dir" path="server.log"/>
```

WildFly automatically provides a number of standard paths without any need for the user to configure them in a configuration file:

- `jboss.home`.dir - the root directory of the WildFly distribution
- `user.home` - user’s home directory
- `user.dir` - user’s current working directory
- `java.home` - java installation directory
- `jboss.server.base.dir` - root directory for an individual server instance
- `jboss.server.config.dir` - directory the server will use for configuration file storage
- `jboss.server.data.dir` - directory the server will use for persistent data file storage
- `jboss.server.log.dir` - directory the server will use for log file storage
- `jboss.server.temp.dir` - directory the server will use for temporary file storage
- `jboss.controller.temp.dir` - directory the server will use for temporary file storage
- `jboss.domain.servers.dir` - directory under which a host controller will create the working area for individual server instances (managed domain mode only)

Users can add their own paths or override all except the first 5 of the above by adding a `<path/>` element to their configuration file.

```xml
<path name="example" path="example" relative-to="jboss.server.data.dir"/>
```

The attributes are:

- `name`  — the name of the path.
- `path`  — the actual filesystem path. Treated as an absolute path, unless the 'relative-to' attribute is specified, in which case the value is treated as relative to that path.
- `relative-to`  — (optional) the name of another previously named path, or of one of the standard paths provided by the system.

A `<path/>` element in a `domain.xml` need not include anything more than the `name` attribute; i.e. it need not include any information indicating what the actual filesystem path is:

```xml
<path name="x"/>
```

Such a configuration simply says, "There is a path named 'x' that other parts of the `domain.xml` configuration can reference. The actual filesystem location pointed to by 'x' is host-specific and will be specified in each machine’s `host.xml` file." If this approach is used, there must be a path element in each machine’s `host.xml` that specifies what the actual filesystem path is:

```xml
<path name="x" path="/var/x" />
```

A `<path/>` element in a `standalone.xml` must include the specification of the actual filesystem path.

A logical name for a network interface/IP address/host name to which sockets can be bound. The `domain.xml`, `host.xml` and `standalone.xml` configurations all include a section where interfaces can be declared. Other sections of the configuration can then reference those interfaces by their logical name, rather than having to include the full details of the interface (which may vary on different machines). An interface configuration includes the logical name of the interface as well as information specifying the criteria to use for resolving the actual physical address to use. See [Interfaces and ports](#Interfaces_and_ports) for further details.

An `<interface/>` element in a `domain.xml` need not include anything more than the `name` attribute; i.e. it need not include any information indicating what the actual IP address associated with the name is:

```xml
<interface name="internal"/>
```

Such a configuration simply says, "There is an interface named 'internal' that other parts of the domain.xml configuration can reference. The actual IP address pointed to by 'internal' is host-specific and will be specified in each machine’s host.xml file." If this approach is used, there must be an interface element in each machine’s `host.xml` that specifies the criteria for determining the IP address:

```xml
<interface name="internal">
   <nic name="eth1"/>
</interface>
```

An `<interface/>` element in a `standalone.xml` must include the criteria for determining the IP address.

See [Interface declarations](#interface-declarations) for full details.

A socket binding is a named configuration for a socket.

The `domain.xml` and `standalone.xml` configurations both include a section where named socket configurations can be declared. Other sections of the configuration can then reference those sockets by their logical name, rather than having to include the full details of the socket configuration (which may vary on different machines). See [Socket Binding Groups](#socket-binding-groups) for full details.

System property values can be set in a number of places in `domain.xml`, `host.xml` and `standalone.xml`. The values in `standalone.xml` are set as part of the server boot process. Values in `domain.xml` and `host.xml` are applied to servers when they are launched.

When a system property is configured in `domain.xml` or `host.xml`, the servers it ends up being applied to depends on where it is set. Setting a system property in a child element directly under the `domain.xml` root results in the property being set on all servers. Setting it in a `<system-property/>` element inside a `<server-group/>` element in domain.xml results in the property being set on all servers in the group. Setting it in a child element directly under the `host.xml` root results in the property being set on all servers controlled by that host’s Host Controller. Finally, setting it in a `<system-property/>` element inside a `<server/>` element in `host.xml` result in the property being set on that server. The same property can be configured in multiple locations, with a value in a `<server/>` element taking precedence over a value specified directly under the `host.xml` root element, the value in a `host.xml` taking precedence over anything from `domain.xml`, and a value in a `<server-group/>` element taking precedence over a value specified directly under the `domain.xml` root element.

Scripts are located in the `$JBOSS_HOME/bin` directory. Within this directory you will find script configuration files for standalone and domain startup scripts for each platform. These files can be used to configure your environment without having to edit the scripts themselves. For example, you can configure the `JAVA_OPTS` environment variable to configure the JVM before the container is launched.

- `standalone.conf` invoked from `standalone.sh`
- `standalone.conf.bat` invoked from `standalone.bat`
- `standalone.conf.ps1` invoked from `standalone.ps1`

- `domain.conf` invoked from `domain.sh`
- `domain.conf.bat` invoked from `domain.bat`
- `domain.conf.ps1` invoked from `domain.ps1`

By default, these are in the `$JBOSS_HOME/bin` directory. However, you can set the `STANDALONE_CONF` environment variable for standalone servers or `DOMAIN_CONF` environment variable for domain servers with a value of the absolute path to the file.

Starting with WildFly 23, common configuration files were introduced. These files are invoked from every script in the `$JBOSS_HOME/bin` directory. While these configuration files are not present in the directory by default, they can be added. You can simply just add the `common.conf` configuration file for the script type you want to execute and all scripts in the directory will invoke the configuration script.

- `common.conf` for bash scripts
- `common.conf.bat` for Windows batch scripts
- `common.conf.ps1` for PowerShell scripts

You can also set the `COMMON_CONF` environment variable to have this configuration script live outside the `$JBOSS_HOME/bin` directory.

|  | If you provide a common configuration file it will be invoked before the standalone and domain script configuration files. For example invoking `standalone.sh` first invokes the `common.conf` then later invokes the `standalone.conf`. |
| --- | --- |

When WildFly parses your configuration files at boot, or when you use one of the AS’s [Management Clients](#Management_Clients) you are adding, removing or modifying *management resources* in the AS’s internal management model. A WildFly management resource has the following characteristics:

All WildFly management resources are organized in a tree. The path to the node in the tree for a particular resource is its *address*. Each segment in a resource’s address is a key/value pair:

- The key is the resource’s *type*, in the context of its parent. So, for example, the root resource for a standalone server has children of type `subsystem`, `interface`, `socket-binding`, etc. The resource for the subsystem that provides the AS’s webserver capability has children of type `connector` and `virtual-server`. The resource for the subsystem that provides the AS’s messaging server capability has, among others, children of type `jms-queue` and `jms-topic`.
- The value is the name of a particular resource of the given type, e.g `web` or `messaging` for subsystems or `http` or `https` for web subsystem connectors.

The full address for a resource is the ordered list of key/value pairs that lead from the root of the tree to the resource. Typical notation is to separate the elements in the address with a '/' and to separate the key and the value with an '=':

- `/subsystem=undertow/server=default-server/http-listener=default`
- `/subsystem=messaging/jms-queue=testQueue`
- `/interface=public`

When using the HTTP API, a '/' is used to separate the key and the value instead of an '=':

Querying or modifying the state of a resource is done via an operation. An operation has the following characteristics:

- A string name
- Zero or more named parameters. Each parameter has a string name, and a value of type `org.jboss.dmr.ModelNode` (or, when invoked via the CLI, the text representation of a `ModelNode`; when invoked via the HTTP API, the JSON representation of a `ModelNode`.) Parameters may be optional.
- A return value, which will be of type `org.jboss.dmr.ModelNode` (or, when invoked via the CLI, the text representation of a `ModelNode`; when invoked via the HTTP API, the JSON representation of a `ModelNode`.)

Every resource except the root resource will have an `add` operation and should have a `remove` operation ("should" because in WildFly 27 many do not). The parameters for the `add` operation vary depending on the resource. The `remove` operation has no parameters.

There are also a number of "global" operations that apply to all resources. See [Global operations](#Global_operations) for full details.

The operations a resource supports can themselves be determined by invoking an operation: the `read-operation-names` operation. Once the name of an operation is known, details about its parameters and return value can be determined by invoking the `read-operation-description` operation. For example, to learn the names of the operations exposed by the root resource for a standalone server, and then learn the full details of one of them, via the CLI one would:

```
[standalone@localhost:9990 /] :read-operation-names
{
    "outcome" => "success",
    "result" => [
        "add-namespace",
        "add-schema-location",
        "delete-snapshot",
        "full-replace-deployment",
        "list-snapshots",
        "read-attribute",
        "read-children-names",
        "read-children-resources",
        "read-children-types",
        "read-config-as-xml",
        "read-operation-description",
        "read-operation-names",
        "read-resource",
        "read-resource-description",
        "reload",
        "remove-namespace",
        "remove-schema-location",
        "replace-deployment",
        "shutdown",
        "take-snapshot",
        "upload-deployment-bytes",
        "upload-deployment-stream",
        "upload-deployment-url",
        "validate-address",
        "write-attribute"
    ]
}
[standalone@localhost:9990 /] :read-operation-description(name=upload-deployment-url)
{
    "outcome" => "success",
    "result" => {
        "operation-name" => "upload-deployment-url",
        "description" => "Indicates that the deployment content available at the included URL should be added to the deployment content repository. Note that this operation does not indicate the content should be deployed into the runtime.",
        "request-properties" => {"url" => {
            "type" => STRING,
            "description" => "The URL at which the deployment content is available for upload to the domain's or standalone server's deployment content repository.. Note that the URL must be accessible from the target of the operation (i.e. the Domain Controller or standalone server).",
            "required" => true,
            "min-length" => 1,
            "nillable" => false
        }},
        "reply-properties" => {
            "type" => BYTES,
            "description" => "The hash of managed deployment content that has been uploaded to the domain's or standalone server's deployment content repository.",
            "min-length" => 20,
            "max-length" => 20,
            "nillable" => false
        }
    }
}
```

See [Descriptions](#descriptions) below for more on how to learn about the operations a resource exposes.

Management resources expose information about their state as attributes. Attributes have string name, and a value of type `org.jboss.dmr.ModelNode` (or: for the CLI, the text representation of a `ModelNode`; for HTTP API, the JSON representation of a `ModelNode`.)

Attributes can either be read-only or read-write. Reading and writing attribute values is done via the global `read-attribute` and `write-attribute` operations.

The `read-attribute` operation takes a single parameter "name" whose value is a the name of the attribute. For example, to read the "port" attribute of a socket-binding resource via the CLI:

```
[standalone@localhost:9990 /] /socket-binding-group=standard-sockets/socket-binding=https:read-attribute(name=port)
{
    "outcome" => "success",
    "result" => 8443
}
```

If an attribute is writable, the `write-attribute` operation is used to mutate its state. The operation takes two parameters:

- `name` – the name of the attribute
- `value` – the value of the attribute

For example, to read the "port" attribute of a socket-binding resource via the CLI:

```
[standalone@localhost:9990 /] /socket-binding-group=standard-sockets/socket-binding=https:write-attribute(name=port,value=8444)
{"outcome" => "success"}
```

Attributes can have one of two possible *storage types*:

- **CONFIGURATION** – means the value of the attribute is stored in the persistent configuration; i.e. in the `domain.xml`, `host.xml` or `standalone.xml` file from which the resource’s configuration was read.
- **RUNTIME** – the attribute value is only available from a running server; the value is not stored in the persistent configuration. A metric (e.g. number of requests serviced) is a typical example of a RUNTIME attribute.

The values of all of the attributes a resource exposes can be obtained via the `read-resource` operation, with the "include-runtime" parameter set to "true". For example, from the CLI:

```
[standalone@localhost:9990 /] /subsystem=undertow/server=default-server/http-listener=default:read-resource(include-runtime=true)
{
    "outcome" => "success",
    "result" => {
        "allow-encoded-slash" => false,
        "allow-equals-in-cookie-value" => false,
        "always-set-keep-alive" => true,
        "buffer-pipelined-data" => true,
        "buffer-pool" => "default",
        "bytes-received" => 0L,
        "bytes-sent" => 0L,
        "certificate-forwarding" => false,
        "decode-url" => true,
        "disallowed-methods" => ["TRACE"],
        "enable-http2" => false,
        "enabled" => true,
        "error-count" => 0L,
        "max-buffered-request-size" => 16384,
        "max-connections" => undefined,
        "max-cookies" => 200,
        "max-header-size" => 1048576,
        "max-headers" => 200,
        "max-parameters" => 1000,
        "max-post-size" => 10485760L,
        "max-processing-time" => 0L,
        "no-request-timeout" => undefined,
        "processing-time" => 0L,
        "proxy-address-forwarding" => false,
        "read-timeout" => undefined,
        "receive-buffer" => undefined,
        "record-request-start-time" => false,
        "redirect-socket" => "https",
        "request-count" => 0L,
        "request-parse-timeout" => undefined,
        "resolve-peer-address" => false,
        "send-buffer" => undefined,
        "socket-binding" => "http",
        "tcp-backlog" => undefined,
        "tcp-keep-alive" => undefined,
        "url-charset" => "UTF-8",
        "worker" => "default",
        "write-timeout" => undefined
    }
}
```

Omit the "include-runtime" parameter (or set it to "false") to limit output to those attributes whose values are stored in the persistent configuration:

```
[standalone@localhost:9990 /] /subsystem=undertow/server=default-server/http-listener=default:read-resource(include-runtime=false)
{
    "outcome" => "success",
    "result" => {
        "allow-encoded-slash" => false,
        "allow-equals-in-cookie-value" => false,
        "always-set-keep-alive" => true,
        "buffer-pipelined-data" => true,
        "buffer-pool" => "default",
        "certificate-forwarding" => false,
        "decode-url" => true,
        "disallowed-methods" => ["TRACE"],
        "enable-http2" => false,
        "enabled" => true,
        "max-buffered-request-size" => 16384,
        "max-connections" => undefined,
        "max-cookies" => 200,
        "max-header-size" => 1048576,
        "max-headers" => 200,
        "max-parameters" => 1000,
        "max-post-size" => 10485760L,
        "no-request-timeout" => undefined,
        "proxy-address-forwarding" => false,
        "read-timeout" => undefined,
        "receive-buffer" => undefined,
        "record-request-start-time" => false,
        "redirect-socket" => "https",
        "request-parse-timeout" => undefined,
        "resolve-peer-address" => false,
        "send-buffer" => undefined,
        "socket-binding" => "http",
        "tcp-backlog" => undefined,
        "tcp-keep-alive" => undefined,
        "url-charset" => "UTF-8",
        "worker" => "default",
        "write-timeout" => undefined
    }
}
```

See [Descriptions](#descriptions) below for how to learn more about the attributes a particular resource exposes.

It is possible to override the value of any simple attribute by providing an environment variable with a name that maps to the attribute (and its resource).

Complex attributes (which have their `type` set to `LIST, OBJECT`, or `PROPERTY`) can not be overridden using an environment variable.

If there is an environment variable with such a name, the management resource will use the value of this environment variable when the management resource validates and sets the attribute value. This takes place before the attribute value is resolved (if it contains an expression) or corrected.

|  | This feature is disabled by default. To enable it, the environment variable `WILDFLY_OVERRIDING_ENV_VARS` must be set (its value is not relevant):  `export WILDFLY_OVERRIDING_ENV_VARS=1` |
| --- | --- |

The name of the environment variable is based on the address of the resource and the name of the attribute:

1. take the address of the resource (e.g. `/subsystem=undertow/server=default-server/http-listener=default`)
	- `/subsystem=undertow/server=default-server/http-listener=default`
2. remove the leading slash (`/`)
	- `subsystem=undertow/server=default-server/http-listener=default`
3. append **two underscores** (`__`) and the name of the attribute (e.g. `proxy-address-forwarding`)
	- `subsystem=undertow/server=default-server/http-listener=default__proxy-address-forwarding`
4. Replace all non-alphanumeric characters with an underscore (`_`) and put it in upper case
	- `SUBSYSTEM_UNDERTOW_SERVER_DEFAULT_SERVER_HTTP_LISTENER_DEFAULT__PROXY_ADDRESS_FORWARDING`

If WildFly is started with that environment variable, the value of the `proxy-address-forwarding` attribute on the `/subsystem=undertow/server=default-server/http-listener=default` will be set to the value of the environment variable:

```nowrap
$ WILDFLY_OVERRIDING_ENV_VARS=1 \
  SUBSYSTEM_UNDERTOW_SERVER_DEFAULT_SERVER_HTTP_LISTENER_DEFAULT__PROXY_ADDRESS_FORWARDING=false \
  ./bin/standalone.sh
$ ./bin/jboss-cli.sh -c --command="/subsystem=undertow/server=default-server/http-listener=default:read-attribute(name=proxy-address-forwarding)"
{
    "outcome" => "success",
    "result" => "false"
```

If an attribute value is determined from an environment variable, the next time the configuration is persisted, that value from the environment variable will be persisted. Until an operation triggers such persistence of the configuration file, the configuration file will not reflect the current running configuration.

Management resources may support child resources. The [*types* of children](#address) a resource supports (e.g. `connector` for the web subsystem resource) can be obtained by querying the resource’s description (see [Descriptions](#descriptions) below) or by invoking the `read-children-types` operation. Once you know the legal child types, you can query the names of all children of a given type by using the global `read-children-types` operation. The operation takes a single parameter "child-type" whose value is the type. For example, a resource representing a socket binding group has children. To find the type of those children and the names of resources of that type via the CLI one could:

```yaml
[standalone@localhost:9990 /] /socket-binding-group=standard-sockets:read-children-types
{
    "outcome" => "success",
    "result" => ["socket-binding"]
}
[standalone@localhost:9990 /] /socket-binding-group=standard-sockets:read-children-names(child-type=socket-binding)
{
    "outcome" => "success",
    "result" => [
        "http",
        "https",
        "jmx-connector-registry",
        "jmx-connector-server",
        "jndi",
        "remoting",
        "txn-recovery-environment",
        "txn-status-manager"
    ]
}
```

All resources expose metadata that describes their attributes, operations and child types. This metadata is itself obtained by invoking one or more of the [global operations](#Global_operations) each resource supports. We showed examples of the `read-operation-names`, `read-operation-description`, `read-children-types` and `read-children-names` operations above.

The `read-resource-description` operation can be used to find the details of the attributes and child types associated with a resource. For example, using the CLI:

```yaml
[standalone@localhost:9990 /] /socket-binding-group=standard-sockets:read-resource-description
{
    "outcome" => "success",
    "result" => {
        "description" => "Contains a list of socket configurations.",
        "head-comment-allowed" => true,
        "tail-comment-allowed" => false,
        "attributes" => {
            "name" => {
                "type" => STRING,
                "description" => "The name of the socket binding group.",
                "required" => true,
                "head-comment-allowed" => false,
                "tail-comment-allowed" => false,
                "access-type" => "read-only",
                "storage" => "configuration"
            },
            "default-interface" => {
                "type" => STRING,
                "description" => "Name of an interface that should be used as the interface for any sockets that do not explicitly declare one.",
                "required" => true,
                "head-comment-allowed" => false,
                "tail-comment-allowed" => false,
                "access-type" => "read-write",
                "storage" => "configuration"
            },
            "port-offset" => {
                "type" => INT,
                "description" => "Increment to apply to the base port values defined in the socket bindings to derive the runtime values to use on this server.",
                "required" => false,
                "head-comment-allowed" => true,
                "tail-comment-allowed" => false,
                "access-type" => "read-write",
                "storage" => "configuration"
            }
        },
        "operations" => {},
        "children" => {"socket-binding" => {
            "description" => "The individual socket configurtions.",
            "min-occurs" => 0,
            "model-description" => undefined
        }}
    }
}
```

Note the `"operations" ⇒ }} in the output above. If the command had included the {{operations` parameter (i.e. `/socket-binding-group=standard-sockets:read-resource-description(operations=true)`) the output would have included the description of each operation supported by the resource.

See the [Global operations](#Global_operations) section for details on other parameters supported by the `read-resource-description` operation and all the other globally available operations.

WildFly management resources are conceptually quite similar to Open MBeans. They have the following primary differences:

- WildFly management resources are organized in a tree structure. The order of the key value pairs in a resource’s address is significant, as it defines the resource’s position in the tree. The order of the key properties in a JMX `ObjectName` is not significant.
- In an Open MBean attribute values, operation parameter values and operation return values must either be one of the simple JDK types (String, Boolean, Integer, etc) or implement either the `javax.management.openmbean.CompositeData` interface or the `javax.management.openmbean.TabularData` interface. WildFly management resource attribute values, operation parameter values and operation return values are all of type `org.jboss.dmr.ModelNode`.

As noted above, management resources are organized in a tree structure. The structure of the tree depends on whether you are running a standalone server or a managed domain.

The structure of the managed resource tree is quite close to the structure of the `standalone.xml` configuration file.

- The root resource
	- `extension` – extensions installed in the server
	- `path` – paths available on the server
	- `system-property` – system properties set as part of the configuration (i.e. not on the command line)
	- `core-service=management` – the server’s core management services
	- `core-service=service-container` – resource for the JBoss MSC `ServiceContainer` that’s at the heart of the AS
	- `subsystem` – the subsystems installed on the server. The bulk of the management model will be children of type `subsystem`
	- `interface` – interface configurations
	- `socket-binding-group` – the central resource for the server’s socket bindings
		- `socket-binding` – individual socket binding configurations
	- `deployment` – available deployments on the server

In a managed domain, the structure of the managed resource tree spans the entire domain, covering both the domain wide configuration (e.g. what’s in `domain.xml`, the host specific configuration for each host (e.g. what’s in `host.xml`, and the resources exposed by each running application server. The Host Controller processes in a managed domain provide access to all or part of the overall resource tree. How much is available depends on whether the management client is interacting with the Host Controller that is acting as the Domain Controller. If the Host Controller is the Domain Controller, then the section of the tree for each host is available. If the Host Controller is a secondary Host Controller to a remote Domain Controller, then only the portion of the tree associated with that host is available.

- The root resource for the entire domain. The persistent configuration associated with this resource and its children, except for those of type `host`, is persisted in the `domain.xml` file on the Domain Controller.
	- `extension` – extensions available in the domain
	- `path` – paths available on across the domain
	- `system-property` – system properties set as part of the configuration (i.e. not on the command line) and available across the domain
	- `profile` – sets of subsystem configurations that can be assigned to server groups
		- `subsystem` – configuration of subsystems that are part of the profile
	- `interface` – interface configurations
	- `socket-binding-group` – sets of socket bindings configurations that can be applied to server groups
		- `socket-binding` – individual socket binding configurations
	- `deployment` – deployments available for assignment to server groups
	- deployment-overlay — deployment-overlays content available to overlay deployments in server groups
	- `server-group` – server group configurations
	- host – the individual Host Controllers. Each child of this type represents the root resource for a particular host. The persistent configuration associated with one of these resources or its children is persisted in the host’s `host.xml` file.
		- `path` – paths available on each server on the host
		- `system-property` – system properties to set on each server on the host
		- `core-service=management` – the Host Controller’s core management services
		- `interface` – interface configurations that apply to the Host Controller or servers on the host
		- `jvm` – JVM configurations that can be applied when launching servers
		- `server-config` – configuration describing how the Host Controller should launch a server; what server group configuration to use, and any server-specific overrides of items specified in other resources
		- `server` – the root resource for a running server. Resources from here and below are not directly persisted; the domain-wide and host level resources contain the persistent configuration that drives a server
			- `extension` – extensions installed in the server
			- `path` – paths available on the server
			- `system-property` – system properties set as part of the configuration (i.e. not on the command line)
			- `core-service=management` – the server’s core management services
			- `core-service=service-container` – resource for the JBoss MSC `ServiceContainer` that’s at the heart of the AS
			- `subsystem` – the subsystems installed on the server. The bulk of the management model will be children of type `subsystem`
			- `interface` – interface configurations
			- `socket-binding-group` – the central resource for the server’s socket bindings
				- `socket-binding` – individual socket binding configurations
			- `deployment` – available deployments on the server
			- deployment-overlay — available overlays on the server

WildFly offers three different approaches to configure and manage servers: a web interface, a command line client and a set of XML configuration files. Regardless of the approach you choose, the configuration is always synchronized across the different views and finally persisted to the XML files.

The web interface is a GWT application that uses the HTTP management API to configure a management domain or standalone server.

The HTTP API endpoint is the entry point for management clients that rely on the HTTP protocol to integrate with the management layer. It uses a JSON encoded protocol and a de-typed, RPC style API to describe and execute management operations against a managed domain or standalone server. It’s used by the web console, but offers integration capabilities for a wide range of other clients too.

The HTTP API endpoint is co-located with either the domain controller or a standalone server. By default, it runs on port 9990:

```xml
<management-interfaces>
 [...]
  <http-interface http-authentication-factory="management-http-authentication">
    <http-upgrade enabled="true" sasl-authentication-factory="management-sasl-authentication"/>
    <socket-binding http="management-http"/>
  </http-interface>
<management-interfaces>
```

~(See standalone/configuration/standalone.xml or domain/configuration/host.xml)~

The HTTP API Endpoint serves two different contexts. One for executing management operations and another one that allows you to access the web interface:

- Domain API: [http://<host>:9990/management](http://<host>:9990/management)
- Web Console: [http://<host>:9990/console](http://<host>:9990/console)

The web console is served through the same port as the HTTP management API. It can be accessed by pointing your browser to:

- [http://<host>:9990/console](http://<host>:9990/console)

Default URL

|  | By default the web interface can be accessed here: [http://localhost:9990/console](http://localhost:9990/console). |
| --- | --- |

For the responses returned from the HTTP management interface it is also possible to define custom constant HTTP headers that will be added to any response based on matching a configured prefix against the request path.

As an example it could be desirable to add a HTTP header `X-Help` which points users to the correct location to obtain assistance. The following management operation can be executed within the CLI to activate returning this header on all requests.

```
[standalone@localhost:9990 /]  /core-service=management/management-interface=http-interface: \
    write-attribute(name=constant-headers, value=[{path="/", \
    headers=[{name="X-Help", value="wildfly.org"}]}])
```

The responses to all requests to the HTTP management interface will now include the header `X-Help` with the value `wildfly.org`.

The resulting configuration will look like: -

```xml
<management-interfaces>
  <http-interface http-authentication-factory="management-http-authentication">
    <http-upgrade enabled="true" sasl-authentication-factory="management-sasl-authentication"/>
        <socket-binding http="management-http"/>
        <constant-headers>
            <header-mapping path="/">
                <header name="X-Help" value="wildfly.org"/>
            </header-mapping>
        </constant-headers>
    </http-interface>
</management-interfaces>
```

The example here has illustrated adding a single header for all requests matching the path prefix `/` i.e. every request. More advanced mappings can be defined by specifying a mapping for a more specific path prefix such as `/management`.

If a request matches multiple mappings such as a request to `/management` where mappings for `/` and `/management` have been specified the headers from all of the mappings will be applied to the corresponding request.

Within a single mapping it is also possible to define multiple headers which should be set on the corresponding response.

As the `constant-headers` attribute is set verification will be performed to verify that the HTTP headers specified are only making use of allowed characters as specified in the HTTP specification RFCs.

Additionally as they have special handling within the management interface overriding the following headers is disallowed and attempts to set these will result in an error being reported.

- `Connection`
- `Content-Length`
- `Content-Type`
- `Date`
- `Transfer-Encoding`

The configured headers are set at the very end of processing the request immediately before the response is returned to the client, this will mean any of the configured headers will override the same headers set by the corresponding endpoint.

The Command Line Interface (CLI) is a management tool for a managed domain or standalone server. It allows a user to connect to the domain controller or a standalone server and execute management operations available through the de-typed management model.

Depending on the operating system, the CLI is launched using `jboss-cli.sh` or `jboss-cli.bat` located in the WildFly `bin` directory. For further information on the default directory structure, please consult the " [Getting Started Guide](https://docs.wildfly.org/27/Getting_Started_Guide.html) ".

The first thing to do after the CLI has started is to connect to a managed WildFly instance. This is done using the command *connect*, e.g.

```
./bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server
or 'help' for the list of supported commands.
[disconnected /]
 
[disconnected /] connect
[domain@localhost:9990 /]
 
[domain@localhost:9990 /] quit
Closed connection to localhost:9990
```

`localhost:9990` is the default host and port combination for the WildFly CLI client.

The host and the port of the server can be provided as an optional parameter, if the server is not listening on localhost:9990.

```
./bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server
[disconnected /] connect 192.168.0.10:9990
Connected to standalone controller at 192.168.0.1:9990
```

The:9990 is not required as the CLI will use port 9990 by default. The port needs to be provided if the server is listening on some other port.

To terminate the session type *quit*.

|  | The jboss-cli script accepts a --connect parameter:./jboss-cli.sh --connect |
| --- | --- |

The --controller parameter can be used to specify the host and port of the server:./jboss-cli.sh --connect --controller=192.168.0.1:9990

Help is also available:

In order to list the set of commands that are currently available in the current context use the option *\--commands* (NB: the following examples are not displaying an exhaustive set of CLI commands, more and/or different commands could be available in your running CLI instance):

```
[domain@localhost:9990 /] help --commands
Commands available in the current context:
batch               connection-factory  deployment-overlay  if                  patch               reload              try
cd                  connection-info     echo                jdbc-driver-info    pwd                 rollout-plan        undeploy
clear               data-source         echo-dmr            jms-queue           quit                run-batch           unset
command             deploy              help                jms-topic           read-attribute      set                 version
connect             deployment-info     history             ls                  read-operation      shutdown            xa-data-source
To read a description of a specific command execute 'help <command name>'.
```

The *help* command can print help for any command or operation. For operations, the operation description is formatted as a command help (synopsis, description and options). Some commands (eg: *patch*) expose two levels of documentation. A high level description for the command itself and a dedicated help content for each action (eg: *apply*). The help documentation of each command makes it clear if this two levels are available or not.

Use Tab-completion to discover the set of commands and operations:

```
help <TAB>
```

The list of all commands (enabled or not) is displayed.

Examples

- Display the help of the *patch* command:

```
help patch
```

- Display the help of the *apply* action of the *patch* command:

```
help patch apply
```

- Display the description of the *elytron* *key-store* resource *add* operation formatted as a command help content:

```
help /subsystem=elytron/key-store=?:add
```

In order to efficiently edit commands, the CLI allows you to navigate the words and characters of a command using the keyboard.

- *Alt+B*: Linux, Solaris, HP-UX, Windows.
- *Ctrl+LeftArrow*: Linux, Solaris, HP-UX.
- *Alt+LeftArrow*: Mac OSX.

- *Alt+F*: Linux, Solaris, HP-UX, Windows.
- *Ctrl+RightArrow*: Linux, Solaris, HP-UX.
- *Alt+RightArrow*: Mac OSX.

- *Ctrl+A*: All supported platforms.
- *HOME*: Linux, Solaris, HP-UX, Windows

- *Ctrl+E*: All supported platforms.
- *END*: Linux, Solaris, HP-UX, Windows

- *Ctrl+B* or *LeftArrow*: All supported platforms.

- *Ctrl+F* or *RightArrow*: All supported platforms.

The CLI can also be run in non-interactive mode to support scripts and other types of command line or batch processing. The --command and --commands arguments can be used to pass a command or a list of commands to execute. Additionally a --file argument is supported which enables CLI commands to be provided from a text file.

For example the following command can be used to list all the current deployments

```
$ ./bin/jboss-cli.sh --connect --commands=ls\ deployment
sample.war
business.jar
```

The output can be combined with other shell commands for further processing, for example to find out what.war files are deployed:

```
$ ./bin/jboss-cli.sh --connect --commands=ls\ deployment | grep war
sample.war
```

In order to match a command with its output, you can provide the option --echo-command (or add the XML element <echo-command> to the CLI configuration file) in order to make the CLI to include the prompt  
command + options in the output. With this option enabled, any executed command will be added to the output.

By default CLI command and operation executions are not timely bounded. It means that a command never ending its execution will make the CLI process to be stuck and unresponsive. To protect the CLI from this behavior, one can set a command execution timeout.

In interactive mode, when a timeout occurs, an error message is displayed then the console prompt is made available to type new commands. In non interactive mode (executing a script or a list of commands), when a timeout occurs, an exception is thrown and the CLI execution is stopped. In both modes (interactive and non interactive), when a timeout occurs, the CLI will make a best effort to cancel the associated server side activities.

- Add the XML element *<command-timeout>\\{num seconds}</command-timeout>* to the CLI XML configuration file.
- Add the option - *\-command-timeout=\\{num seconds}* to the CLI command line. This will override any value set in the XML configuration file.

Once the CLI is running, the timeout can be adjusted to cope with the commands to execute. For example a batch command will need a longer timeout than a non batch one. The command *command-timeout* allows to get, set and reset the command timeout.

The command *command-timeout get* displays the current timeout in seconds. A timeout of 0 means no timeout.

```
[standalone@localhost:9990 /] command-timeout get
0
```

The command *command-timeout set* update the timeout value to a number of seconds. If a timeout has been set via configuration (XML file or option), it is overridden by the *set* action.

```
[standalone@localhost:9990 /] command-timeout set 10
```

The command *command-timeout reset \\{config|default}* allows to set the timeout to its configuration value (XML file or option) or default value (0 second). If no configuration value is set, resetting to the configuration value sets the timeout to its default value (0 seconds).

```
[standalone@localhost:9990 /] command-timeout reset config
[standalone@localhost:9990 /] command-timeout reset default
```

The native interface shares the same security configuration as the http interface, however we also support a local authentication mechanism which means that the CLI can authenticate against the local WildFly instance without prompting the user for a username and password. This mechanism only works if the user running the CLI has read access to the standalone/tmp/auth folder or domain/tmp/auth folder under the respective WildFly installation - if the local mechanism fails then the CLI will fallback to prompting for a username and password for a user configured as in [Default HTTP Interface Security](#Default_HTTP_Interface_Security).

Establishing a CLI connection to a remote server will require a username and password by default.

Operation requests allow for low level interaction with the management model. They are different from the high level commands (i.e. *create-jms-queue*) in that they allow you to read and modify the server configuration as if you were editing the XML configuration files directly. The configuration is represented as a tree of addressable resources, where each node in the tree (aka resource) offers a set of operations to execute.

An operation request basically consists of three parts: The *address*, an *operation name* and an optional set of *parameters*.

The formal specification for an operation request is:

```
[/node-type=node-name (/node-type=node-name)*] : operation-name [( [parameter-name=parameter-value (,parameter-name=parameter-value)*] )]
```

For example:

```
/subsystem=logging/root-logger=ROOT:change-root-log-level(level=WARN)
```

Tab Completion

Tab-completion is supported for all commands and options, i.e. node-types and node-names, operation names and parameter names.

In operation Tab-completion, required parameters have a name terminated by the '\*' character. This helps identify which are the parameters that must be set in order to construct a valid operation. Furthermore, Tab-completion does not propose parameters that are alternatives of parameters already present in the operation.

For example:

```
/deployment=myapp:add(<TAB>
!  content*  enabled  runtime-name
```

The parameter *content* is required and completion advertises it with a '\*' character.

```
/deployment=myapp:add-content(content=[{<TAB>
bytes*  hash*  input-stream-index*  target-path*  url*
```

*bytes*, *hash*, *input-stream-index* and *url* are required but also alternatives (only one of them can be set). As soon as one of these parameter has been set, the others are no longer proposed by completion.

```
/deployment=myapp:add-content(content=[{url=myurl,<TAB>
/deployment=myapp:add-content(content=[{url=myurl,target-path
```

*target-path* argument is automatically inlined in the command.

|  | We are also considering adding aliases that are less verbose for the user, and will translate into the corresponding operation requests in the background. |
| --- | --- |

Whitespaces between the separators in the operation request strings are not significant.

Operation requests might not always have the address part or the parameters. E.g.

```
:read-resource
```

which will list all the node types for the current node.

To syntactically disambiguate between the commands and operations, operations require one of the following prefixes:

To execute an operation against the current node, e.g.

```
cd subsystem=logging
:read-resource(recursive="true")
```

To execute an operation against a child node of the current node, e.g.

```
cd subsystem=logging
./root-logger=ROOT:change-root-log-level(level=WARN)
```

To execute an operation against the root node, e.g.

```
/:read-resource
```

The operation types can be distinguished between common operations that exist on any node and specific operations that belong to a particular configuration resource (i.e. subsystem). The common operations are:

- add
- read-attribute
- read-children-names
- read-children-resources
- read-children-types
- read-operation-description
- read-operation-names
- read-resource
- read-resource-description
- remove
- validate-address
- write-attribute

For a list of specific operations (e.g. operations that relate to the logging subsystem) you can always query the model itself. For example, to read the operations supported by the logging subsystem resource on a standalone server:

```
[[standalone@localhost:9990 /] /subsystem=logging:read-operation-names
{
   "outcome" => "success",
   "result" => [
       "add",
       "change-root-log-level",
       "read-attribute",
       "read-children-names",
       "read-children-resources",
       "read-children-types",
       "read-operation-description",
       "read-operation-names",
       "read-resource",
       "read-resource-description",
       "remove-root-logger",
       "root-logger-assign-handler",
       "root-logger-unassign-handler",
       "set-root-logger",
       "validate-address",
       "write-attribute"
   ]
}
```

As you can see, the logging resource offers four additional operations, namely *root-logger-assign-handler*, *root-logger-unassign-handler*, *set-root-logger* and *remove-root-logger*.

Further documentation about a resource or operation can be retrieved through the description:

```
[standalone@localhost:9990 /] /subsystem=logging:read-operation-description(name=change-root-log-level)
{
   "outcome" => "success",
   "result" => {
       "operation-name" => "change-root-log-level",
       "description" => "Change the root logger level.",
       "request-properties" => {"level" => {
           "type" => STRING,
           "description" => "The log level specifying which message levels will be logged by this logger.
                            Message levels lower than this value will be discarded.",
           "required" => true
       }}
   }
}
```

Full model

|  | To see the full model enter `:read-resource(recursive=true)`. |
| --- | --- |

Command (and operation request) history is enabled by default. The history is kept both in-memory and in a file on the disk, i.e. it is preserved between command line sessions. The history file name is.jboss-cli-history and is automatically created in the user’s home directory. When the command line interface is launched this file is read and the in-memory history is initialized with its content.

|  | While in the command line session, you can use the arrow keys to go back and forth in the history of commands and operations. |
| --- | --- |

To manipulate the history you can use the *history* command. If executed without any arguments, it will print all the recorded commands and operations (up to the configured maximum, which defaults to 500) from the in-memory history.

*history* supports three optional arguments:

- *disable* - will disable history expansion (but will not clear the previously recorded history);
- *enabled* - will re-enable history expansion (starting from the last recorded command before the history expansion was disabled);
- *clear* - will clear the in-memory history (but not the file one).

By default the CLI prints operation results using the DMR textual syntax. There are two ways to make the CLI to display JSON:

- *\--output-json* option when launching the CLI.
- *<output-json>* XML element added to *jboss-cli.xml* configuration file.

The CLI outputs results of commands and the prompt in color. To disable this, there are two possible ways to disable it:

- *\--no-color-output* will disable color output;
- Change *<enabled>* to `false` in `jboss-cli.xml`.

The *<color-output>* block is used to configure the colors of the six basic elements that do support it

- Output messages: error, warning and success;
- Required configuration options when using the auto-complete functionality;
- The color of the default prompt;
- The color of the prompt when using `batch` and any of the workflow commands, `if`, `for` and `try`.

```xml
<color-output>
    <enabled>true</enabled>
    <error-color>red</error-color>
    <warn-color>yellow</warn-color>
    <success-color>default</success-color>
    <required-color>magenta</required-color>
    <workflow-color>green</workflow-color>
    <prompt-color>blue</prompt-color>
</color-output>
```

There are eight available colors:

| Black | Magenta |
| --- | --- |
| Blue | Red |
| Cyan | White |
| Green | Yellow |

There is also the possibility of using the *default* color, which is the terminal’s configured foreground color.

In interactive mode, when the content to display is longer than the terminal height, the content is paged. You can navigate the content by using the following keys and mouse events:

- space or PAGE\_DOWN: scroll the content one page down.
- '\\' or PAGE\_UP: scroll the content one page up.
- ';' or up arrow or mouse wheel up: scroll the content one line up.
- ENTER or down arrow or mouse wheel down: scroll the content one line down.
- HOME or 'g': scroll to the top of the content. NB: HOME is only supported for keyboards containing this key.
- END or 'G': scroll to the bottom of the content. NB: END is only supported for keyboards containing this key.
- 'q' or 'Q' or ESC: exit the paging.

NB: When the end of the content is reached (using ENTER, space, …) the paging is automatically exited.

It is possible to search for text when the content is paged. Search is operated with the following keys:

- '/' to display prompt allowing to type some text. Type return to launch the search.  
	You can use up/down arrows to retrieve previously typed text. NB: search history is not persisted when CLI process exits.
- 'n' to jump to the next match if any. If no search text has been typed, then the last entry from the search history is used.
- 'N' to jump to the previous match if any. If no search text has been typed, then the last entry from the search history is used.

There are two possible ways **to disable** the output paging and write the whole output of the commands at once:

- *\--no-output-paging* command line parameter will disable the output paging;
- Add *<output-paging>false<output-paging>* in `jboss-cli.xml`.

|  | On Windows, searching and navigating backward is only supported starting with Windows 10 and Windows Server 2016. |
| --- | --- |

|  | If the CLI process is sent the signal KILL(9) while it is paging, the terminal will stay in alternate mode. This makes the terminal to behave in an unexpected manner (display and mouse events). In order to restore the terminal state call: *tput rmcup*. |
| --- | --- |

The batch mode allows one to group commands and operations and execute them together as an atomic unit. If at least one of the commands or operations fails, all the other successfully executed commands and operations in the batch are rolled back.

Not all of the commands are allowed in the batch. For example, commands like *cd*, *ls*, *help*, etc. are not allowed in the batch since they don’t translate into operation requests. Only the commands that translate into operation requests are allowed in the batch. The batch, actually, is executed as a composite operation request.

The batch mode is entered by executing command *batch*.

```
[standalone@localhost:9990 /] batch
[standalone@localhost:9990 / #] /subsystem=datasources/data-source="java\:\/H2DS":enable
[standalone@localhost:9990 / #] /subsystem=messaging-activemq/server=default/jms-queue=newQueue:add
```

You can execute a batch using the *run-batch* command:

```
[standalone@localhost:9990 / #] run-batch
The batch executed successfully.
```

Exit the batch edit mode without losing your changes:

```
[standalone@localhost:9990 / #] holdback-batch
[standalone@localhost:9990 /]
```

Then activate it later on again:

```
[standalone@localhost:9990 /] batch
Re-activated batch
#1 /subsystem=datasources/data-source=java:/H2DS:\/H2DS:enable
```

There are several other notable batch commands available as well (tab complete to see the list):

- *clear-batch*
- *edit-batch-line* (e.g. *edit-batch line 3 create-jms-topic name=mytopic*)
- *remove-batch-line* (e.g. *remove-batch-line 3*)
- *move-batch-line* (e.g. *move-batch-line 3 1*)
- *discard-batch*

CLI has some operators that are similar to shell operators:

- *\>* To redirect the output of a command/operation to a file:

```
:read-resource > my-file.txt
```

- *\>>* To redirect the output of a command/operation and append it at the end of a file:

```
:read-resource >> my-file.txt
```

- *|* To redirect the output of a command/operation to the *grep* command:

```
:read-resource | grep undefined
```

WildFly is distributed secured by default. The default security mechanism is username / password based making use of HTTP Digest for the authentication process.

The reason for securing the server by default is so that if the management interfaces are accidentally exposed on a public IP address authentication is required to connect - for this reason there is no default user in the distribution.

The user are stored in a properties file called mgmt-users.properties under standalone/configuration and domain/configuration depending on the running mode of the server, these files contain the users username along with a pre-prepared hash of the username along with the name of the realm and the users password.

|  | Although the properties files do not contain the plain text passwords they should still be guarded as the pre-prepared hashes could be used to gain access to any server with the same realm if the same user has used the same password. |
| --- | --- |

To manipulate the files and add users we provide a utility add-user.sh and add-user.bat to add the users and generate the hashes, to add a user you should execute the script and follow the guided process.  
The full details of the add-user utility are described later but for the purpose of accessing the management interface you need to enter the following values: -

- Type of user - This will be a 'Management User' to selection option a.
- Realm - This MUST match the realm name used in the configuration so unless you have changed the configuration to use a different realm name leave this set as 'ManagementRealm'.
- Username - The username of the user you are adding.
- Password - The users password.

Provided the validation passes you will then be asked to confirm you want to add the user and the properties files will be updated.

For the final question, as this is a user that is going to be accessing the admin console just answer 'n' - this option will be described later for adding secondary host controllers that authenticate against a Domain Controller but that is a later topic.

After a new user has been added the server should be restarted or the `load` operation should be executed on the `ManagementRealm` or `ApplicationRealm` resource in the `elytron` subsystem as appropriate.

```
[standalone@localhost:9990 /] /subsystem=elytron/properties-realm=ManagementRealm:load
{"outcome" => "success"}
```

The native interface shares the same security configuration as the http interface, however we also support a local authentication mechanism which means that the CLI can authenticate against the local WildFly instance without prompting the user for a username and password. This mechanism only works if the user running the CLI has read access to the standalone/tmp/auth folder or domain/tmp/auth folder under the respective WildFly installation - if the local mechanism fails then the CLI will fallback to prompting for a username and password for a user configured as in [Default HTTP Interface Security](#Default_HTTP_Interface_Security).

Establishing a CLI connection to a remote server will require a username and password by default.

The Command Line Interface (CLI) is a management tool for a managed domain or standalone server. It allows a user to connect to the domain controller or a standalone server and execute management operations available through the de-typed management model.

Details on how to use the CLI can be found in the [Command Line Interface page](#Command_Line_Interface).

WildFly stores its configuration in centralized XML configuration files, one per server for standalone servers and, for managed domains, one per host with an additional domain wide policy controlled by the Domain Controller. These files are meant to be human-readable and human editable.

|  | The XML configuration files act as a central, authoritative source of configuration. Any configuration changes made via the web interface or the CLI are persisted back to the XML configuration files. If a domain or standalone server is offline, the XML configuration files can be hand edited as well, and any changes will be picked up when the domain or standalone server is next started. However, users are encouraged to use the web interface or the CLI in preference to making offline edits to the configuration files. External changes made to the configuration files while processes are running will not be detected, and may be overwritten. |
| --- | --- |

The XML configuration for a standalone server can be found in the `standalone/configuration` directory. The default configuration file is `standalone/configuration/standalone.xml`.

The `standalone/configuration` directory includes a number of other standard configuration files, e.g. `standalone-full.xml`, `standalone-ha.xml` and `standalone-full-ha.xml` each of which is similar to the default `standalone.xml` file but includes additional subsystems not present in the default configuration. If you prefer to use one of these files as your server configuration, you can specify it with the *\[line-through\]\*c\** or *\-server-config* command line argument:

- `bin/standalone.sh -c=standalone-full.xml`
- `bin/standalone.sh --server-config=standalone-ha.xml`

In a managed domain, the XML files are found in the `domain/configuration` directory. There are two types of configuration files – one per host, and then a single domain-wide file managed by the primary Host Controller, aka the Domain Controller. (For more on the types of processes in a managed domain, see [Operating Modes](#Operating_modes).)

When you start a managed domain process, a Host Controller instance is launched, and it parses its own configuration file to determine its own configuration, how it should integrate with the rest of the domain, any host-specific values for settings in the domain wide configuration (e.g. IP addresses) and what servers it should launch. This information is contained in the host-specific configuration file, the default version of which is `domain/configuration/host.xml`.

Each host will have its own variant `host.xml`, with settings appropriate for its role in the domain. WildFly ships with three standard variants:

| host-primary.xml | A configuration that specifies the Host Controller should become the primary Host Controller, aka the Domain Controller. No servers will be started by this Host Controller, which is a recommended setup for a production Domain Controller. |
| --- | --- |
| host-secondary.xml | A configuration that specifies the Host Controller should not become the primary Host Controller and instead should register with a remote primary Host Controller and be controlled by it. This configuration launches servers, although a user will likely wish to modify how many servers are launched and what server groups they belong to. |
| host.xml | The default host configuration, tailored for an easy out of the box experience experimenting with a managed domain. This configuration specifies the Host Controller should become the primary Host Controller, aka the Domain Controller, but it also launches a couple of servers. |

Which host-specific configuration should be used can be controlled via the \_ *\--host-config\_* command line argument:

```
$ bin/domain.sh --host-config=host-primary.xml
```

Once a Host Controller has processed its host-specific configuration, it knows whether it is configured to act as the Domain Controller. If it is, it must parse the domain wide configuration file, by default located at `domain/configuration/domain.xml`. This file contains the bulk of the settings that should be applied to the servers in the domain when they are launched – among other things, what subsystems they should run with what settings, what sockets should be used, and what deployments should be deployed.

Which domain-wide configuration should be used can be controlled via the \_ *\--domain-config\_* command line argument:

```
$ bin/domain.sh --domain-config=domain-production.xml
```

That argument is only relevant for hosts configured to act as the Domain Controller.

A secondary Host Controller does not usually parse the domain wide configuration file. A secondary Host Controller gets the domain wide configuration from the remote Domain Controller when it registers with it. A secondary Host Controller also will not persist changes to a `domain.xml` file if one is present on the filesystem. For that reason it is recommended that no `domain.xml` be kept on the filesystem of hosts that will only run as secondary Host Controllers.

A secondary Host Controller can be configured to keep a locally persisted copy of the domain wide configuration and then use it on boot (in case the Domain Controller is not available.) See *\--backup and --cached-dc* under [Command line parameters](#Command_line_parameters).

WildFly uses named interface references throughout the configuration. A network interface is declared by specifying a logical name and a selection criteria for the physical interface:

```
[standalone@localhost:9990 /] :read-children-names(child-type=interface)
{
   "outcome" => "success",
   "result" => [
       "management",
       "public"
   ]
}
```

This means the server in question declares two interfaces: One is referred to as " *management* "; the other one " *public* ". The " *management* " interface is used for all components and services that are required by the management layer (i.e. the HTTP Management Endpoint). The " *public* " interface binding is used for any application related network communication (i.e. Web, Messaging, etc). There is nothing special about these names; interfaces can be declared with any name. Other sections of the configuration can then reference those interfaces by their logical name, rather than having to include the full details of the interface (which, on servers in a management domain, may vary on different machines).

The `domain.xml`, `host.xml` and `standalone.xml` configuration files all include a section where interfaces can be declared. If we take a look at the XML declaration it reveals the selection criteria. The criteria is one of two types: either a single element indicating that the interface should be bound to a wildcard address, or a set of one or more characteristics that an interface or address must have in order to be a valid match. The selection criteria in this example are specific IP addresses for each interface:

```xml
<interfaces>
  <interface name="management">
   <inet-address value="127.0.0.1"/>
  </interface>
  <interface name="public">
   <inet-address value="127.0.0.1"/>
  </interface>
</interfaces>
```

Some other examples:

```xml
<interface name="global">
   <!-- Use the wildcard address -->
   <any-address/>
</interface>
 
<interface name="external">
   <nic name="eth0"/>
</interface>
 
<interface name="default">
   <!-- Match any interface/address on the right subnet if it's
        up, supports multicast and isn't point-to-point -->
   <subnet-match value="192.168.0.0/16"/>
   <up/>
   <multicast/>
   <not>
      <point-to-point/>
   </not>
</interface>
```

|  | An interface configuration element is used to provide a single `InetAddress` to parts of the server that reference that interface. If the selection criteria specified for the interface element results in more than one address meeting the criteria, then a warning will be logged and one just one address will be selected and used. Preference will be given to network interfaces that are up, are non-loopback and are not point-to-point. |
| --- | --- |

WildFly supports using the `-b` command line argument to specify the address to assign to interfaces. See [Controlling the Bind Address with -b](#controlling-the-bind-address) for further details.

The socket configuration in WildFly works similarly to the interfaces declarations. Sockets are declared using a logical name, by which they will be referenced throughout the configuration. Socket declarations are grouped under a certain name. This allows you to easily reference a particular socket binding group when configuring server groups in a managed domain. Socket binding groups reference an interface by its logical name:

```xml
<socket-binding-group name="standard-sockets" default-interface="public">
  <socket-binding name="management-http" interface="management" port="${jboss.management.http.port:9990}"/>
  <socket-binding name="management-https" interface="management" port="${jboss.management.https.port:9993}"/>
  <socket-binding name="ajp" port="${jboss.ajp.port:8009}"/>
  <socket-binding name="http" port="${jboss.http.port:8080}"/>
  <socket-binding name="https" port="${jboss.https.port:8443}"/>
  <socket-binding name="txn-recovery-environment" port="4712"/>
  <socket-binding name="txn-status-manager" port="4713"/>
</socket-binding-group>
```

A socket binding includes the following information:

- name — logical name of the socket configuration that should be used elsewhere in the configuration
- port — base port to which a socket based on this configuration should be bound. (Note that servers can be configured to override this base value by applying an increment or decrement to all port values.)
- interface (optional) — logical name (see "Interfaces declarations" above) of the interface to which a socket based on this configuration should be bound. If not defined, the value of the "default-interface" attribute from the enclosing socket binding group will be used.
- multicast-address (optional) — if the socket will be used for multicast, the multicast address to use
- multicast-port (optional) — if the socket will be used for multicast, the multicast port to use
- fixed-port (optional, defaults to false) — if true, declares that the value of port should always be used for the socket and should not be overridden by applying an increment or decrement

WildFly supports the use of both IPv4 and IPv6 addresses. By default, WildFly is configured for use in an IPv4 network and so if you are running in an IPv4 network, no changes are required. If you need to run in an IPv6 network, the changes required are minimal and involve changing the JVM stack and address preferences, and adjusting any interface IP address values specified in the configuration (standalone.xml or domain.xml).

The system properties java.net.preferIPv4Stack and java.net.preferIPv6Addresses are used to configure the JVM for use with IPv4 or IPv6 addresses. With WildFly, in order to run using IPv4 addresses, you need to specify java.net.preferIPv4Stack=true; in order to run with IPv6 addresses, you need to specify java.net.preferIPv4Stack=false (the JVM default) and java.net.preferIPv6Addresses=true. The latter ensures that any hostname to IP address conversions always return IPv6 address variants.

These system properties are conveniently set by the JAVA\_OPTS environment variable, defined in the standalone.conf (or domain.conf) file. For example, to change the IP stack preference from its default of IPv4 to IPv6, edit the standalone.conf (or domain.conf) file and change its default IPv4 setting:

```
if [ "x$JAVA_OPTS" = "x" ]; then
   JAVA_OPTS=" ... -Djava.net.preferIPv4Stack=true ..."
...
```

to an IPv6 suitable setting:

```
if [ "x$JAVA_OPTS" = "x" ]; then
   JAVA_OPTS=" ... -Djava.net.preferIPv4Stack=false -Djava.net.preferIPv6Addresses=true ..."
...
```

To change the IP address literals referenced in standalone.xml (or domain.xml), first visit the interface declarations and ensure that valid IPv6 addresses are being used as interface values. For example, to change the default configuration in which the loopback interface is used as the primary interface, change from the IPv4 loopback address:

```xml
<interfaces>
  <interface name="management">
    <inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
  </interface>
  <interface name="public">
    <inet-address value="${jboss.bind.address:127.0.0.1}"/>
  </interface>
</interfaces>
```

to the IPv6 loopback address:

```xml
<interfaces>
  <interface name="management">
    <inet-address value="${jboss.bind.address.management:[::1]}"/>
  </interface>
  <interface name="public">
    <inet-address value="${jboss.bind.address:[::1]}"/>
  </interface>
</interfaces>
```

Note that when embedding IPv6 address literals in the substitution expression, square brackets surrounding the IP address literal are used to avoid ambiguity. This follows the convention for the use of IPv6 literals in URLs.

Over and above making such changes for the interface definitions, you should also check the rest of your configuration file and adjust IP address literals from IPv4 to IPv6 as required.

For use with the default configuration we supply a utility `add-user` which can be used to manage the properties files for the default realms used to store the users and their roles.

The add-user utility can be used to manage both the users in the `ManagementRealm` and the users in the `ApplicationRealm`, changes made apply to the properties file used both for domain mode and standalone mode.

|  | After you have installed your application server and decided if you are going to run in standalone mode or domain mode you can delete the parent folder for the mode you are not using, the add-user utility will then only be managing the properties file for the mode in use. |
| --- | --- |

The add-user utility is a command line utility however it can be run in both interactive and non-interactive mode. Depending on your platform the script to run the add-user utility is either `add-user.sh` or `add-user.bat` which can be found in \\{ `jboss.home}/bin`.

This guide now contains a couple of examples of this utility in use to accomplish the most common tasks.

Adding users to the properties files is the primary purpose of this utility. Usernames can only contain the following characters in any number and in any order:

- Alphanumeric characters (a-z, A-Z, 0-9)
- Dashes (-), periods (.), commas (,), at (@)
- Escaped backslash ( \\\\ )
- Escaped equals (\\=)

|  | The default name of the realm for management users is `ManagementRealm`, when the utility prompts for the realm name just accept the default unless you have switched to a different realm. |
| --- | --- |

Here we have added a new Management User called `adminUser`, as you can see some of the questions offer default responses so you can just press enter without repeating the default value.

For now just answer `n` or `no` to the final question, adding users to be used by processes is described in more detail in the domain management chapter.

To add a user in non-interactive mode the command `./add-user.sh {username} {password` } can be used.

|  | If you add users using this approach there is a risk that any other user that can view the list of running process may see the arguments including the password of the user being added, there is also the risk that the username / password combination will be cached in the history file of the shell you are currently using. |
| --- | --- |

When adding application users in addition to adding the user with their pre-hashed password it is also now possible to define the roles of the user.

Here a new user called `appUser` has been added, in this case a comma separated list of roles has also been specified.

As with adding a management user just answer `n` or `no` to the final question until you know you are adding a user that will be establishing a connection from one server to another.

To add an application user non-interactively use the command `./add-user.sh -a {username} {password` }.

|  | Non-interactive mode does not support defining a list of users, to associate a user with a set of roles you will need to manually edit the `application-roles.properties` file by hand. |
| --- | --- |

Within the add-user utility it is also possible to update existing users, in interactive mode you will be prompted to confirm if this is your intention.

In non-interactive mode if a user already exists the update is automatic with no confirmation prompt.

|  | On updating a user with roles you will need to re-enter the list of roles assigned to the user. |
| --- | --- |

In non-interactive mode if a user already exists the update is automatic with no confirmation prompt.

There are still a few features to add to the add-user utility such as removing users or adding application users with roles in non-interactive mode, if you are interested in contributing to WildFly development the add-user utility is a good place to start as it is a stand alone utility, however it is a part of the AS build so you can become familiar with the AS development processes without needing to delve straight into the internals of the application server.

WildFly introduces a Role Based Access Control scheme that allows different administrative users to have different sets of permissions to read and update parts of the management tree. This replaces the simple permission scheme used in JBoss AS 7, where anyone who could successfully authenticate to the management security realm would have all permissions.

WildFly ships with two access control "providers", the "simple" provider, and the "rbac" provider. The "simple" provider is the default, and provides a permission scheme equivalent to the JBoss AS 7 behavior where any authenticated administrator has all permissions. The "rbac" provider gives the finer grained permission scheme that is the focus of this section.

The access control configuration is included in the management section of a standalone server’s standalone.xml, or in a new "management" section in a managed domain’s domain.xml. The access control policy is centrally configured in a managed domain.

```xml
<management>
    . . .
    <access-control provider="simple">
        <role-mapping>
            <role name="SuperUser">
                <include>
                    <user name="$local"/>
                </include>
            </role>
        </role-mapping>
    </access-control>
</management>
```

As you can see, the provider is set to "simple" by default. With the "simple" provider, the nested "role-mapping" section is not actually relevant. It’s there to help ensure that if the provider attribute is switched to "rbac" there will be at least one user mapped to a role that can continue to administer the system. This default mapping assigns the "$local" user name to the RBAC role that provides all permissions, the "SuperUser" role. The "$local" user name is the name an administrator will be assigned if he or she uses the CLI on the same system as the WildFly instance and the "local" authentication scheme is enabled.

The access control scheme implemented by the "rbac" provider is based on seven standard roles. A role is a named set of permissions to perform one of the actions: addressing (i.e. looking up) a management resource, reading it, or modifying it. The different roles have constraints applied to their permissions that are used to determine whether the permission is granted.

The seven standard roles are divided into two broad categories, based on whether the role can deal with items that are considered to be "security sensitive". Resources, attributes and operations that may affect administrative security (e.g. security realm resources and attributes that contain passwords) are "security sensitive".

Four roles are not given permissions for "security sensitive" items:

- Monitor – a read-only role. Cannot modify any resource.
- Operator – Monitor permissions, plus can modify runtime state, but cannot modify anything that ends up in the persistent configuration. Could, for example, restart a server.
- Maintainer – Operator permissions, plus can modify the persistent configuration.
- Deployer – like a Maintainer, but with permission to modify persistent configuration constrained to resources that are considered to be "application resources". A deployment is an application resource. The messaging server is not. Items like datasources and Jakarta Messaging destinations are not considered to be application resources by default, but this is [configurable](#application-constraint).

Three roles are granted permissions for security sensitive items:

- SuperUser – has all permissions. Equivalent to a JBoss AS 7 administrator.
- Administrator – has all permissions except cannot read or write resources related to the administrative audit logging system.
- Auditor – can read anything. Can only modify the resources related to the administrative audit logging system.

The Auditor and Administrator roles are meant for organizations that want a separation of responsibilities between those who audit normal administrative actions and those who perform them, with those who perform most actions (Administrator role) not being able to read or alter the auditing configuration.

The following factors are used to determine whether a given role is granted a permission:

- What the requested action is (address, read, write)
- Whether the resource, attribute or operation affects the persistent configuration
- Whether the resource, attribute or operation is related to the administrative audit logging function
- Whether the resource, attribute or operation is configured as security sensitive
- Whether an attribute or operation parameter value has a security vault expression
- Whether a resource is considered to be associated with applications, as opposed to being part of a general container configuration

The first three of these factors are non-configurable; the latter three allow some customization. See " [Configuring constraints](#configuring-constraints) " for details.

As mentioned above, permissions are granted to perform one of three actions, addressing a resource, reading it, and modifying. The latter two actions are fairly self-explanatory. But what is meant by "addressing" a resource?

"Addressing" a resource refers to taking an action that allows the user to determine whether a resource at a given address actually exists. For example, the "read-children-names" operation lets a user determine valid addresses. Trying to read a resource and getting a "Permission denied" error also gives the user a clue that there actually is a resource at the requested address.

Some resources may include sensitive information as part of their address. For example, security realm resources include the realm name as the last element in the address. That realm name is potentially security sensitive; for example it is part of the data used when creating a hash of a user password. Because some addresses may contain security sensitive data, a user needs permission to even "address" a resource. If a user attempts to address a resource and does not have permission, they will not receive a "permission denied" type error. Rather, the system will respond as if the resource does not even exist, e.g. excluding the resource from the result of the "read-children-names" operation or responding with a "No such resource" error instead of "Permission denied" if the user is attempting to read or write the resource.

Another term for "addressing" a resource is "looking up" the resource.

Use the CLI to switch the access-control provider.

|  | Before changing the provider to "rbac", be sure your configuration has a user who will be mapped to one of the RBAC roles, preferably with at least one in the Administrator or SuperUser role. Otherwise your installation will not be manageable except by shutting it down and editing the xml configuration. If you have started with one of the standard xml configurations shipped with WildFly, the "$local" user will be mapped to the "SuperUser" role and the "local" authentication scheme will be enabled. This will allow a user running the CLI on the same system as the WildFly process to have full administrative permissions. Remote CLI users and web-based admin console users will have no permissions. |
| --- | --- |

We recommend [mapping at least one user](#mapping-users-and-groups-to-roles) besides "$local" before switching the provider to "rbac". You can do all of the configuration associated with the "rbac" provider even when the provider is set to "simple"

The management resources related to access control are located in the `core-service=management/access=authorization` portion of the management resource tree. Update the `provider` attribute to change between the "simple" and "rbac" providers. Any update requires a reload or restart to take effect.

```
[standalone@localhost:9990 /] cd core-service=management/access=authorization
[standalone@localhost:9990 access=authorization] :write-attribute(name=provider,value=rbac)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}
[standalone@localhost:9990 access=authorization] reload
```

In a managed domain, the access control configuration is part of the domain wide configuration, so the resource address is the same as above, but the CLI is connected to the Domain Controller:

```
[domain@localhost:9990 /] cd core-service=management/access=authorization
[domain@localhost:9990 access=authorization] :write-attribute(name=provider,value=rbac)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    },
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {
            "outcome" => "success",
            "response-headers" => {
                "operation-requires-reload" => true,
                "process-state" => "reload-required"
            }
        }},
        "server-two" => {"response" => {
            "outcome" => "success",
            "response-headers" => {
                "operation-requires-reload" => true,
                "process-state" => "reload-required"
            }
        }}
    }}}}
}
[domain@localhost:9990 access=authorization] reload --host=primary
```

As with a standalone server, a reload or restart is required for the change to take effect. In this case, all hosts and servers in the domain will need to be reloaded or restarted, starting with the Domain Controller, so be sure to plan well before making this change.

Once the "rbac" access control provider is enabled, only users who are mapped to one of the available roles will have any administrative permissions at all. So, to make RBAC useful, a mapping between individual users or groups of users and the available roles must be performed.

The easiest way to map individual users to roles is to use the web-based admin console.

Navigate to the "Administration" tab and the "Users" subtab. From there individual user mappings can be added, removed, or edited.

The CLI can also be used to map individuals users to roles.

First, if one does not exist, create the parent resource for all mappings for a role. Here we create the resource for the `Administrator` role.

```
[domain@localhost:9990 /] /core-service=management/access=authorization/role-mapping=Administrator:add
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {"outcome" => "success"}},
        "server-two" => {"response" => {"outcome" => "success"}}
    }}}}
}
```

Once this is done, map a user to the role:

```
[domain@localhost:9990 /] /core-service=management/access=authorization/role-mapping=Administrator/include=user-jsmith:add(name=jsmith,type=USER)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {"outcome" => "success"}},
        "server-two" => {"response" => {"outcome" => "success"}}
    }}}}
}
```

Now if user `jsmith` authenticates to any security domain associated with the management interface they are using, he will be mapped to the `Administrator` role.

A "group" is an arbitrary collection of users that may exist in the end user environment. They can be named whatever the end user organization wants and can contain whatever users the end user organization wants. Some of the authentication store types supported by WildFly security realms include the ability to access information about what groups a user is a member of and associate this information with the `Subject` produced when the user is authenticated. This is currently supported for the following authentication store types:

- properties file (via the `<realm_name>-groups.properties` file)
- LDAP (via directory-server-specific configuration)

Groups are convenient when it comes to associating a user with a role, since entire groups can be associated with a role in a single mapping.

The easiest way to map groups to roles is to use the web-based admin console.

Navigate to the "Administration" tab and the "Groups" subtab. From there group mappings can be added, removed, or edited.

The CLI can also be used to map groups to roles. The only difference to individual user mapping is the value of the `type` attribute should be `GROUP` instead of `USER`.

```
[domain@localhost:9990 /] /core-service=management/access=authorization/role-mapping=Administrator/include=group-SeniorAdmins:add(name=SeniorAdmins,type=GROUP)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {"outcome" => "success"}},
        "server-two" => {"response" => {"outcome" => "success"}}
    }}}}
}
```

It’s possible to specify that all authenticated users should be mapped to a particular role. This could be used, for example, to ensure that anyone who can authenticate can at least have `Monitor` privileges.

|  | A user who can authenticate to the management security realm but who does not map to a role will not be able to perform any administrative functions, not even reads. |
| --- | --- |

In the web based admin console, navigate to the "Administration" tab, "Roles" subtab, highlight the relevant role, click the "Edit" button and click on the "Include All" checkbox:

The same change can be made using the CLI:

```
[domain@localhost:9990 /] /core-service=management/access=authorization/role-mapping=Monitor:write-attribute(name=include-all,value=true)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {"outcome" => "success"}},
        "server-two" => {"response" => {"outcome" => "success"}}
    }}}}
}
```

It is also possible to explicitly exclude certain users and groups from a role. Exclusions take precedence over inclusions, including cases where the `include-all` attribute is set to true for a role.

In the admin console, excludes are done in the same screens as includes. In the add dialog, simply change the "Type" pulldown to "Exclude".

In the CLI, excludes are identical to includes, except the resource address has `exclude` instead of `include` as the key for the last address element:

```
[domain@localhost:9990 /] /core-service=management/access=authorization/role-mapping=Monitor/exclude=group-Temps:add(name=Temps,type=GROUP)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {"outcome" => "success"}},
        "server-two" => {"response" => {"outcome" => "success"}}
    }}}}
}
```

It is possible that a given user will be mapped to more than one role. When this occurs, by default the user will be granted the union of the permissions of the two roles. This behavior can be changed **on a global basis** to instead respond to the user request with an error if this situation is detected:

```
[standalone@localhost:9990 /] cd core-service=management/access=authorization
[standalone@localhost:9990 access=authorization] :write-attribute(name=permission-combination-policy,value=rejecting)
{"outcome" => "success"}
```

Note that no reload is required; the change takes immediate effect.

To restore the default behavior, set the value to "permissive":

```
[standalone@localhost:9990 /] cd core-service=management/access=authorization
[standalone@localhost:9990 access=authorization] :write-attribute(name=permission-combination-policy,value=permissive)
{"outcome" => "success"}
```

A managed domain may involve a variety of servers running different configurations and hosting different applications. In such an environment, it is likely that there will be different teams of administrators responsible for different parts of the domain. To allow organizations to grant permissions to only parts of a domain, WildFly’s RBAC scheme allows for the creation of custom "scoped roles". Scoped roles are based on the seven standard roles, but with permissions limited to a portion of the domain – either to a set of server groups or to a set of hosts.

The privileges for a server-group scoped role are constrained to resources associated with one or more server groups. Server groups are often associated with a particular application or set of applications; organizations that have separate teams responsible for different applications may find server-group scoped roles useful.

A server-group scoped role is equivalent to the default role upon which it is based, but with privileges constrained to target resources in the resource trees rooted in the server group resources. The server-group scoped role can be configured to include privileges for the following resources trees logically related to the server group:

- Profile
- Socket Binding Group
- Deployment
- Deployment override
- Server group
- Server config
- Server

Resources in the profile, socket binding group, server config and server portions of the tree that are not logically related to a server group associated with the server-group scoped role will not be addressable by a user in that role. So, in a domain with server groups "a" and "b", a user in a server-group scoped role that grants access to "a" will not be able to address /server-group=b. The system will treat that resource as non-existent for that user.

In addition to these privileges, users in a server-group scoped role will have non-sensitive read privileges (equivalent to the Monitor role) for resources other than those listed above.

The easiest way to create a server-group scoped role is to [use the admin console](#using-the-admin-console-to-create-scoped-roles). But you can also use the CLI to create a server-group scoped role.

```
[domain@localhost:9990 /] /core-service=management/access=authorization/server-group-scoped-role=MainGroupAdmins:add(base-role=Administrator,server-groups=[main-server-group])
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {"outcome" => "success"}},
        "server-two" => {"response" => {"outcome" => "success"}}
    }}}}
}
```

Once the role is created, users or groups can be mapped to it the same as with the seven standard roles.

The privileges for a host-scoped role are constrained to resources associated with one or more hosts. A user with a host-scoped role cannot modify the domain wide configuration. Organizations may use host-scoped roles to give administrators relatively broad administrative rights for a host without granting such rights across the managed domain.

A host-scoped role is equivalent to the default role upon which it is based, but with privileges constrained to target resources in the resource trees rooted in the host resources for one or more specified hosts.

In addition to these privileges, users in a host-scoped role will have non-sensitive read privileges (equivalent to the Monitor role) for domain wide resources (i.e. those not in the /host=\* section of the tree.)

Resources in the /host=\* portion of the tree that are unrelated to the hosts specified for the Host Scoped Role will not be visible to users in that host-scoped role. So, in a domain with hosts "a" and "b", a user in a host-scoped role that grants access to "a" will not be able to address /host=b. The system will treat that resource as non-existent for that user.

The easiest way to create a host-scoped role is to [use the admin console](#using-the-admin-console-to-create-scoped-roles). But you can also use the CLI to create a host scoped role.

```
[domain@localhost:9990 /] /core-service=management/access=authorization/host-scoped-role=DCOperators:add(base-role=Operator,hosts=[primary]}
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {"outcome" => "success"}},
        "server-two" => {"response" => {"outcome" => "success"}}
    }}}}
}
```

Once the role is created, users or groups can be mapped to it the same as with the seven standard roles.

Both server-group and host scoped roles can be added, removed or edited via the admin console. Select "Scoped Roles" from the "Administration" tab, "Roles" subtab:

When adding a new scoped role, use the dialogue’s "Type" pull down to choose between a host scoped role and a server-group scoped role. Then place the names of the relevant hosts or server groups in the "Scope" text are.

The following factors are used to determine whether a given role is granted a permission:

- What the requested action is (address, read, write)
- Whether the resource, attribute or operation affects the persistent configuration
- Whether the resource, attribute or operation is related to the administrative audit logging function
- Whether the resource, attribute or operation is configured as security sensitive
- Whether an attribute or operation parameter value has a security vault expression or an encrypted expression.
- Whether a resource is considered to be associated with applications, as opposed to being part of a general container configuration

The first three of these factors are non-configurable; the latter three allow some customization.

"Sensitivity" constraints are about restricting access to security-sensitive data. Different organizations may have different opinions about what is security sensitive, so WildFly provides configuration options to allow users to tailor these constraints.

The developers of the WildFly core and of any subsystem may annotate resources, attributes or operations with a "sensitivity classification". Classifications are either provided by the core and may be applicable anywhere in the management model, or they are scoped to a particular subsystem. For each classification, there will be a setting declaring whether by default the addressing, read and write actions are considered to be sensitive. If an action is sensitive, only users in the roles able to deal with sensitive data (Administrator, Auditor, SuperUser) will have permissions.

Using the CLI, administrators can see the settings for a classification. For example, there is a core classification called "socket-config" that is applied to elements throughout the model that relate to configuring sockets:

```
[domain@localhost:9990 /] cd core-service=management/access=authorization/constraint=sensitivity-classification/type=core/classification=socket-config
[domain@localhost:9990 classification=socket-config] ls -l
ATTRIBUTE                       VALUE     TYPE
configured-requires-addressable undefined BOOLEAN
configured-requires-read        undefined BOOLEAN
configured-requires-write       undefined BOOLEAN
default-requires-addressable    false     BOOLEAN
default-requires-read           false     BOOLEAN
default-requires-write          true      BOOLEAN
 
CHILD      MIN-OCCURS MAX-OCCURS
applies-to n/a        n/a
```

The various `default-requires-…​` attributes indicate whether a user must be in a role that allows security sensitive actions in order to perform the action. In the `socket-config` example above, `default-requires-write` is true, while the others are false. So, by default modifying a setting involving socket configuration is considered sensitive, while addressing those resources or doing reads is not sensitive.

The `default-requires-…​` attributes are read-only. The `configured-requires-…​` attributes however can be modified to override the default settings with ones appropriate for your organization. For example, if your organization doesn’t regard modifying socket configuration settings to be security sensitive, you can change that setting:

```
[domain@localhost:9990 classification=socket-config] :write-attribute(name=configured-requires-write,value=false)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {"outcome" => "success"}},
        "server-two" => {"response" => {"outcome" => "success"}}
    }}}}
}
```

Administrators can also read the management model to see to which resources, attributes and operations a particular sensitivity classification applies:

```
[domain@localhost:9990 classification=socket-config] :read-children-resources(child-type=applies-to)
{
    "outcome" => "success",
    "result" => {
        "/host=primary" => {
            "address" => "/host=primary",
            "attributes" => [],
            "entire-resource" => false,
            "operations" => ["resolve-internet-address"]
        },
        "/host=primary/core-service=host-environment" => {
            "address" => "/host=primary/core-service=host-environment",
            "attributes" => [
                "host-controller-port",
                "host-controller-address",
                "process-controller-port",
                "process-controller-address"
            ],
            "entire-resource" => false,
            "operations" => []
        },
        "/host=primary/core-service=management/management-interface=http-interface" => {
            "address" => "/host=primary/core-service=management/management-interface=http-interface",
            "attributes" => [
                "port",
                "secure-interface",
                "secure-port",
                "interface"
            ],
            "entire-resource" => false,
            "operations" => []
        },
        "/host=primary/core-service=management/management-interface=native-interface" => {
            "address" => "/host=primary/core-service=management/management-interface=native-interface",
            "attributes" => [
                "port",
                "interface"
            ],
            "entire-resource" => false,
            "operations" => []
        },
        "/host=primary/interface=*" => {
            "address" => "/host=primary/interface=*",
            "attributes" => [],
            "entire-resource" => true,
            "operations" => ["resolve-internet-address"]
        },
        "/host=primary/server-config=*/interface=*" => {
            "address" => "/host=primary/server-config=*/interface=*",
            "attributes" => [],
            "entire-resource" => true,
            "operations" => []
        },
        "/interface=*" => {
            "address" => "/interface=*",
            "attributes" => [],
            "entire-resource" => true,
            "operations" => []
        },
        "/profile=*/subsystem=messaging/hornetq-server=*/broadcast-group=*" => {
            "address" => "/profile=*/subsystem=messaging/hornetq-server=*/broadcast-group=*",
            "attributes" => [
                "group-address",
                "group-port",
                "local-bind-address",
                "local-bind-port"
            ],
            "entire-resource" => false,
            "operations" => []
        },
        "/profile=*/subsystem=messaging/hornetq-server=*/discovery-group=*" => {
            "address" => "/profile=*/subsystem=messaging/hornetq-server=*/discovery-group=*",
            "attributes" => [
                "group-address",
                "group-port",
                "local-bind-address"
            ],
            "entire-resource" => false,
            "operations" => []
        },
        "/profile=*/subsystem=transactions" => {
            "address" => "/profile=*/subsystem=transactions",
            "attributes" => ["process-id-socket-max-ports"],
            "entire-resource" => false,
            "operations" => []
        },
        "/server-group=*" => {
            "address" => "/server-group=*",
            "attributes" => ["socket-binding-port-offset"],
            "entire-resource" => false,
            "operations" => []
        },
        "/socket-binding-group=*" => {
            "address" => "/socket-binding-group=*",
            "attributes" => [],
            "entire-resource" => true,
            "operations" => []
        }
    }
}
```

There will be a separate child for each address to which the classification applies. The `entire-resource` attribute will be true if the classification applies to the entire resource. Otherwise, the `attributes` and `operations` attributes will include the names of attributes or operations to which the classification applies.

[Classifications with broad use](#classifications-with-broad-use)

Several of the core sensitivity classifications are commonly used across the management model and deserve special mention.

| Name | Description |
| --- | --- |
| credential | An attribute whose value is some sort of credential, e.g. a password or a username. By default sensitive for both reads and writes |
| security-domain-ref | An attribute whose value is the name of a security domain. By default sensitive for both reads and writes |
| security-realm-ref | An attribute whose value is the name of a security realm. By default sensitive for both reads and writes |
| socket-binding-ref | An attribute whose value is the name of a socket binding. By default not sensitive for any action |
| socket-config | A resource, attribute or operation that somehow relates to configuring a socket. By default sensitive for writes |

By default any attribute or operation parameter whose value includes a security vault expression will be treated as sensitive, even if no sensitivity classification applies or the classification does not treat the action as sensitive.

This setting can be **globally** changed via the CLI. There is a resource for this configuration:

```
[domain@localhost:9990 /] cd core-service=management/access=authorization/constraint=vault-expression
[domain@localhost:9990 constraint=vault-expression] ls -l
ATTRIBUTE                 VALUE     TYPE
configured-requires-read  undefined BOOLEAN
configured-requires-write undefined BOOLEAN
default-requires-read     true      BOOLEAN
default-requires-write    true      BOOLEAN
```

The various `default-requires-…​` attributes indicate whether a user must be in a role that allows security sensitive actions in order to perform the action. So, by default both reading and writing attributes whose values include vault expressions requires a user to be in one of the roles with sensitive data permissions.

The `default-requires-…​` attributes are read-only. The `configured-requires-…​` attributes however can be modified to override the default settings with settings appropriate for your organization. For example, if your organization doesn’t regard reading vault expressions to be security sensitive, you can change that setting:

```
[domain@localhost:9990 constraint=vault-expression] :write-attribute(name=configured-requires-read,value=false)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {"outcome" => "success"}},
        "server-two" => {"response" => {"outcome" => "success"}}
    }}}}
}
```

|  | This vault-expression constraint overlaps somewhat with the [core "credential" sensitivity classification](#classifications-with-broad-use) in that the most typical uses of a vault expression are in attributes that contain a user name or password, and those will typically be annotated with the "credential" sensitivity classification. So, if you change the settings for the "credential" sensitivity classification you may also need to make a corresponding change to the vault-expression constraint settings, or your change will not have full effect. |
| --- | --- |

Be aware though, that vault expressions can be used in any attribute that supports expressions, not just in credential-type attributes. So it is important to be familiar with where and how your organization uses vault expressions before changing these settings.

The standard [Deployer role](#standard-rbac-roles) has its write permissions limited to resources that are considered to be "application resources"; i.e. conceptually part of an application and not part of the general server configuration. By default, only deployment resources are considered to be application resources. However, different organizations may have different opinions on what qualifies as an application resource, so for resource types that subsystems authors consider *potentially* to be application resources, WildFly provides a configuration option to declare them as such. Such resources will be annotated with an "application classification".

For example, the mail subsystem provides such a classification:

```
[domain@localhost:9990 /] cd /core-service=management/access=authorization/constraint=application-classification/type=mail/classification=mail-session
[domain@localhost:9990 classification=mail-session] ls -l
ATTRIBUTE              VALUE     TYPE
configured-application undefined BOOLEAN
default-application    false     BOOLEAN
 
CHILD      MIN-OCCURS MAX-OCCURS
applies-to n/a        n/a
```

Use `read-resource` or `read-children-resources` to see what resources have this classification applied:

```
[domain@localhost:9990 classification=mail-session] :read-children-resources(child-type=applies-to)
{
    "outcome" => "success",
    "result" => {"/profile=*/subsystem=mail/mail-session=*" => {
        "address" => "/profile=*/subsystem=mail/mail-session=*",
        "attributes" => [],
        "entire-resource" => true,
        "operations" => []
    }}
}
```

This indicates that this classification, intuitively enough, only applies to mail subsystem mail-session resources.

To make resources with this classification writeable by users in the Deployer role, set the `configured-application` attribute to true.

```
[domain@localhost:9990 classification=mail-session] :write-attribute(name=configured-application,value=true)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"main-server-group" => {"host" => {"primary" => {
        "server-one" => {"response" => {"outcome" => "success"}},
        "server-two" => {"response" => {"outcome" => "success"}}
    }}}}
}
```

The subsystems shipped with the full WildFly distribution include the following application classifications:

| Subsystem | Classification |
| --- | --- |
| datasources | data-source |
| datasources | jdbc-driver |
| datasources | xa-data-source |
| logging | logger |
| logging | logging-profile |
| mail | mail-session |
| messaging | jms-queue |
| messaging | jms-topic |
| messaging | queue |
| messaging | security-setting |
| naming | binding |
| resource-adapters | resource-adapter |
| security | security-domain |

In each case the classification applies to the resources you would expect, given its name.

The RBAC scheme will result in reduced permissions for administrators who do not map to the SuperUser role, so this will of course have some impact on their experience when using administrative tools like the admin console and the CLI.

The admin console takes great pains to provide a good user experience even when the user has reduced permissions. Resources the user is not permitted to see will simply not be shown, or if appropriate will be replaced in the UI with an indication that the user is not authorized. Interaction units like "Add" and "Remove" buttons and "Edit" links will be suppressed if the user has no write permissions.

The CLI is a much more unconstrained tool than the admin console is, allowing users to try to execute whatever operations they wish, so it’s more likely that users who attempt to do things for which they lack necessary permissions will receive failure messages. For example, a user in the Monitor role cannot read passwords:

```
[domain@localhost:9990 /] /profile=default/subsystem=datasources/data-source=ExampleDS:read-attribute(name=password)
{
    "outcome" => "failed",
    "result" => undefined,
    "failure-description" => "WFLYCTL0313: Unauthorized to execute operation 'read-attribute' for resource '[
    (\"profile\" => \"default\"),
    (\"subsystem\" => \"datasources\"),
    (\"data-source\" => \"ExampleDS\")
]' -- \"WFLYCTL0332: Permission denied\"",
    "rolled-back" => true
}
```

If the user isn’t even allowed to [address the resource](#addressing-a-resource) then the response would be as if the resource doesn’t exist, even though it actually does:

```
[domain@localhost:9990 /] /profile=default/subsystem=elytron/security-domain=ManagementDomain:read-resource
{
    "outcome" => "failed",
    "failure-description" => "WFLYCTL0216: Management resource '[
    (\"profile\" => \"default\"),
    (\"subsystem\" => \"elytron\"),
    (\"security-domain\" => \"ManagementDomain\")
]' not found",
    "rolled-back" => true
}
```

This prevents unauthorized users fishing for sensitive data in resource addresses by checking for "Permission denied" type failures.

Users who use the `read-resource` operation may ask for data, some of which they are allowed to see and some of which they are not. If this happens, the request will not fail, but inaccessible data will be elided and a response header will be included advising on what was not included. Here we show the effect of a Monitor trying to recursively read the elytron subsystem configuration:

```
[domain@localhost:9990 /] /profile=default/subsystem=elytron:read-resource(recursive=true)
{
    "outcome" => "success",
    "result" => {
        "security-properties" => undefined,
        "security-domain" => undefined,
        "vault" => undefined
    },
    "response-headers" => {"access-control" => [{
        "absolute-address" => [
            ("profile" => "default"),
            ("subsystem" => "elytron")
        ],
        "relative-address" => [],
        "filtered-attributes" => ["security-properties"],
        "filtered-children-types" => ["security-domain"]
    }]}
}
```

The `response-headers` section includes access control data in a list with one element per relevant resource. (In this case there’s just one.) The absolute and relative address of the resource is shown, along with the fact that the value of the `deep-copy-subject-mode` attribute has been filtered (i.e. undefined is shown as the value, which may not be the real value) as well as the fact that child resources of type `security-domain` have been filtered.

metadata

The management model descriptive metadata returned from operations like `read-resource-description` and `read-operation-description` can be configured to include information describing the access control constraints relevant to the resource, This is done by using the `access-control` parameter. The output will be tailored to the caller’s permissions. For example, a user who maps to the Monitor role could ask for information about a resource in the mail subsystem:

```
[domain@localhost:9990 /] cd /profile=default/subsystem=mail/mail-session=default/server=smtp
[domain@localhost:9990 server=smtp] :read-resource-description(access-control=trim-descriptions)
{
    "outcome" => "success",
    "result" => {
        "description" => undefined,
        "access-constraints" => {"application" => {"mail-session" => {"type" => "mail"}}},
        "attributes" => undefined,
        "operations" => undefined,
        "children" => {},
        "access-control" => {
            "default" => {
                "read" => true,
                "write" => false,
                "attributes" => {
                    "outbound-socket-binding-ref" => {
                        "read" => true,
                        "write" => false
                    },
                    "username" => {
                        "read" => false,
                        "write" => false
                    },
                    "tls" => {
                        "read" => true,
                        "write" => false
                    },
                    "ssl" => {
                        "read" => true,
                        "write" => false
                    },
                    "password" => {
                        "read" => false,
                        "write" => false
                    }
                }
            },
            "exceptions" => {}
        }
    }
}
```

Because `trim-descriptions` was used as the value for the `access-control` parameter, the typical "description", "attributes", "operations" and "children" data is largely suppressed. (For more on this, [see below](#access-control-param).) The `access-constraints` field indicates that this resource is annotated with an application constraint. The `access-control` field includes information about the permissions the current caller has for this resource. The `default` section shows the default settings for resources of this type. The `read` and `write` fields directly under `default` show that the caller can, in general, read this resource but cannot write it. The `attributes` section shows the individual attribute settings. Note that Monitor cannot read the `username` and `password` attributes.

There are three valid values for the `access-control` parameter to `read-resource-description` and `read-operation-description`:

- **none** – do not include access control information in the response. This is the default behavior if no parameter is included.
- **trim-descriptions** – remove the normal description details, as shown in the example above
- **combined-descriptions** – include both the normal output and the access control data

Users can learn in which roles they are operating. In the admin console, click on your name in the top right corner; the roles you are in will be shown.

CLI users should use the `whoami` operation with the `verbose` attribute set:

```
[domain@localhost:9990 /] :whoami(verbose=true)
{
    "outcome" => "success",
    "result" => {
        "identity" => {
            "username" => "aadams",
            "realm" => "ManagementRealm"
        },
        "mapped-roles" => [
            "Maintainer"
        ]
    }
}
```

If a user maps to the SuperUser role, WildFly also supports letting that user request that they instead map to one or more other roles. This can be useful when doing demos, or when the SuperUser is changing the RBAC configuration and wants to see what effect the changes have from the perspective of a user in another role. This capability is only available to the SuperUser role, so it can only be used to narrow a user’s permissions, not to potentially increase them.

With the CLI, run-as capability is on a per-request basis. It is done by using the "roles" operation header, the value of which can be the name of a single role or a bracket-enclosed, comma-delimited list of role names.

Example with a low level operation:

```
[standalone@localhost:9990 /] :whoami(verbose=true){roles=[Operator,Auditor]}
{
    "outcome" => "success",
    "result" => {
        "identity" => {
            "username" => "$local",
            "realm" => "ManagementRealm"
        },
        "mapped-roles" => [
            "Auditor",
            "Operator"
        ]
    }
}
```

Example with a CLI command:

```
[standalone@localhost:9990 /] deploy /tmp/helloworld.war --headers={roles=Monitor}
{"WFLYCTL0062: Composite operation failed and was rolled back. Steps that failed:" => {"Operation step-1" => "WFLYCTL0313: Unauthorized to execute operation 'add' for resource '[(\"deployment\" => \"helloworld.war\")]' -- \"WFLYCTL0332: Permission denied\""}}
[standalone@localhost:9990 /] deploy /tmp/helloworld.war --headers={roles=Maintainer}
```

Here we show the effect of switching to a role that isn’t granted the necessary permission.

Admin console users can change the role in which they operate by clicking on their name in the top right corner and clicking on the "Run as…" link.

Then select the role in which you wish to operate:

The console will need to be restarted in order for the change to take effect.

This "run-as" capability is available even if the "simple" access control provider is used. When the "simple" provider is used, any authenticated administrator is treated the same as if they would map to SuperUser when the "rbac" provider is used.  
However, the "simple" provider actually understands all of the "rbac" provider configuration settings described above, but only makes use of them if the "run-as" capability is used for a request. Otherwise, the SuperUser role has all permissions, so detailed configuration is irrelevant.

Using the run-as capability with the "simple" provider may be useful if an administrator is setting up an rbac provider configuration before switching the provider to rbac to make that configuration take effect. The administrator can then run-as different roles to see the effect of the planned settings.

In a managed domain, deployments are associated with a `server-group` (see [Core management concepts](#Core_management_concepts)). Any server within the server group will then be provided with that deployment.

The domain and host controller components manage the distribution of binaries across network boundaries.

Distributing deployment binaries involves two steps: uploading the deployment to the repository the domain controller will use to distribute its contents, and then assigning the deployment to one or more server groups.

You can do this in one sweep with the CLI:

```
[domain@localhost:9990 /] deploy ~/Desktop/test-application.war
Either --all-server-groups or --server-groups must be specified.

[domain@localhost:9990 /] deploy ~/Desktop/test-application.war --all-server-groups
'test-application.war' deployed successfully.
```

The deployment will be available to the domain controller, assigned to a server group, and deployed on all running servers in that group:

```
[domain@localhost:9990 /] :read-children-names(child-type=deployment)
{
   "outcome" => "success",
   "result" => [
       "mysql-connector-java-5.1.15.jar",
       "test-application.war"
   ]
}

[domain@localhost:9990 /] /server-group=main-server-group/deployment=test-application.war:read-resource(include-runtime)
{
   "outcome" => "success",
   "result" => {
       "enabled" => true,
       "name" => "test-application.war",
       "managed" => true,
       "runtime-name" => "test-application.war"
   }
}
```

If you only want the deployment deployed on servers in some server groups, but not all, use the `--server-groups` parameter instead of `-all-server-groups`:

```
[domain@localhost:9990 /] deploy ~/Desktop/test-application.war --server-groups=main-server-group,another-group
'test-application.war' deployed successfully.
```

If you have a new version of the deployment that you want to deploy replacing an existing one, use the `--force` parameter:

```
[domain@localhost:9990 /] deploy ~/Desktop/test-application.war --all-server-groups --force
'test-application.war' deployed successfully.
```

You can remove binaries from server groups with the `undeploy` command:

```
[domain@localhost:9990 /] undeploy test-application.war --all-relevant-server-groups
Successfully undeployed test-application.war.

[domain@localhost:9990 /] /server-group=main-server-group:read-children-names(child-type=deployment)
{
   "outcome" => "success",
   "result" => []
}
```

If you only want to undeploy from some server groups but not others, use the `-` `server-groups` parameter instead of `-all-relevant-server-groups`.

The CLI `deploy` command supports a number of other parameters that can control behavior. Use the `--help` parameter to learn more:

```
[domain@localhost:9990 /] deploy --help
[...]
```

|  | Managing deployments through the web interface provides an alternate, sometimes simpler approach. |
| --- | --- |

Managed and unmanaged deployments can be 'exploded', i.e. on the filesystem in the form of a directory structure whose structure corresponds to an unzipped version of the archive. An exploded deployment can be convenient to administer if your administrative processes involve inserting or replacing files from a base version in order to create a version tailored for a particular use (for example, copy in a base deployment and then copy in a jboss-web.xml file to tailor a deployment for use in WildFly.) Exploded deployments are also nice in some development scenarios, as you can replace static content (e.g..html,.css) files in the deployment and have the new content visible immediately without requiring a redeploy.

Since unmanaged deployment content is directly in your charge, the following operations only make sense for a managed deployment.

```
[domain@localhost:9990 /] /deployment=exploded.war:add(content=[{empty=true}])
```

This will create an empty exploded deployment to which you’ll be able to add content. The **empty** content parameter is required to check that you really intend to create an empty deployment and not just forget to define the content.

```
[domain@localhost:9990 /] /deployment=kitchensink.ear:explode()
```

This will 'explode' an existing archive deployment to its exploded format. This operation is not recursive so you need to explode the sub-deployment if you want to be able to manipulate the sub-deployment content. You can do this by specifying the sub-deployment archive **path** as a parameter to the explode operation.

```
[domain@localhost:9990 /] /deployment=kitchensink.ear:explode(path=wildfly-kitchensink-ear-web.war)
```

Now you can add or remove content to your exploded deployment. Note that per-default this will overwrite existing contents, you can specify the overwrite parameter to make the operation fail if the content already exists.

```
[domain@localhost:9990 /] /deployment=exploded.war:add-content(content=[{target-path=WEB-INF/classes/org/jboss/as/test/deployment/trivial/ServiceActivatorDeployment.class, input-stream-index=/home/demo/org/jboss/as/test/deployment/trivial/ServiceActivatorDeployment.class}, {target-path=META-INF/MANIFEST.MF, input-stream-index=/home/demo/META-INF/MANIFEST.MF}, {target-path=META-INF/services/org.jboss.msc.service.ServiceActivator, input-stream-index=/home/demo/META-INF/services/org.jboss.msc.service.ServiceActivator}])
```

Each content specifies a source content and the target path to which it will be copied relative to the deployment root. With WildFly 11 you can use **input-stream-index** (which was a convenient way to pass a stream of content) from the CLI by pointing it to a local file.

```
[domain@localhost:9990 /] /deployment=exploded.war:remove-content(paths=[WEB-INF/classes/org/jboss/as/test/deployment/trivial/ServiceActivatorDeployment.class, META-INF/MANIFEST.MF, META-INF/services/org.jboss.msc.service.ServiceActivator])
```

Now you can list the content of an exploded deployment, or just some part of it.

```
[domain@localhost:9990 /] /deployment=kitchensink.ear:browse-content(archive=false, path=wildfly-kitchensink-ear-web.war)
{
    "outcome" => "success",
    "result" => [
        {
            "path" => "META-INF/",
            "directory" => true
        },
        {
            "path" => "META-INF/MANIFEST.MF",
            "directory" => false,
            "file-size" => 128L
        },
        {
            "path" => "WEB-INF/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/templates/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/classes/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/classes/org/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/classes/org/jboss/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/classes/org/jboss/as/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/classes/org/jboss/as/quickstarts/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/classes/org/jboss/as/quickstarts/kitchensink_ear/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/classes/org/jboss/as/quickstarts/kitchensink_ear/controller/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/classes/org/jboss/as/quickstarts/kitchensink_ear/rest/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/classes/org/jboss/as/quickstarts/kitchensink_ear/util/",
            "directory" => true
        },
        {
            "path" => "resources/",
            "directory" => true
        },
        {
            "path" => "resources/css/",
            "directory" => true
        },
        {
            "path" => "resources/gfx/",
            "directory" => true
        },
        {
            "path" => "WEB-INF/templates/default.xhtml",
            "directory" => false,
            "file-size" => 2113L
        },
        {
            "path" => "WEB-INF/faces-config.xml",
            "directory" => false,
            "file-size" => 1365L
        },
        {
            "path" => "WEB-INF/classes/org/jboss/as/quickstarts/kitchensink_ear/controller/MemberController.class",
            "directory" => false,
            "file-size" => 2750L
        },
        {
            "path" => "WEB-INF/classes/org/jboss/as/quickstarts/kitchensink_ear/rest/MemberResourceRESTService.class",
            "directory" => false,
            "file-size" => 6363L
        },
        {
            "path" => "WEB-INF/classes/org/jboss/as/quickstarts/kitchensink_ear/rest/JaxRsActivator.class",
            "directory" => false,
            "file-size" => 464L
        },
        {
            "path" => "WEB-INF/classes/org/jboss/as/quickstarts/kitchensink_ear/util/WebResources.class",
            "directory" => false,
            "file-size" => 667L
        },
        {
            "path" => "WEB-INF/beans.xml",
            "directory" => false,
            "file-size" => 1262L
        },
        {
            "path" => "index.xhtml",
            "directory" => false,
            "file-size" => 3603L
        },
        {
            "path" => "index.html",
            "directory" => false,
            "file-size" => 949L
        },
        {
            "path" => "resources/css/screen.css",
            "directory" => false,
            "file-size" => 4025L
        },
        {
            "path" => "resources/gfx/headerbkg.png",
            "directory" => false,
            "file-size" => 1147L
        },
        {
            "path" => "resources/gfx/asidebkg.png",
            "directory" => false,
            "file-size" => 1374L
        },
        {
            "path" => "resources/gfx/banner.png",
            "directory" => false,
            "file-size" => 41473L
        },
        {
            "path" => "resources/gfx/bkg-blkheader.png",
            "directory" => false,
            "file-size" => 116L
        },
        {
            "path" => "resources/gfx/rhjb_eap_logo.png",
            "directory" => false,
            "file-size" => 2637L
        },
        {
            "path" => "META-INF/maven/",
            "directory" => true
        },
        {
            "path" => "META-INF/maven/org.wildfly.quickstarts/",
            "directory" => true
        },
        {
            "path" => "META-INF/maven/org.wildfly.quickstarts/wildfly-kitchensink-ear-web/",
            "directory" => true
        },
        {
            "path" => "META-INF/maven/org.wildfly.quickstarts/wildfly-kitchensink-ear-web/pom.xml",
            "directory" => false,
            "file-size" => 4128L
        },
        {
            "path" => "META-INF/maven/org.wildfly.quickstarts/wildfly-kitchensink-ear-web/pom.properties",
            "directory" => false,
            "file-size" => 146L
        }
    ]
}
```

You also have a **read-content** operation but since it returns a binary stream, this is not displayable from the CLI.

```
[domain@localhost:9990 /] /deployment=kitchensink.ear:read-content(path=META-INF/MANIFEST.MF)
{
  "outcome" => "success",
    "result" => {"uuid" => "b373d587-72ee-4b1e-a02a-71fbb0c85d32"},
    "response-headers" => {"attached-streams" => [{
        "uuid" => "b373d587-72ee-4b1e-a02a-71fbb0c85d32",
        "mime-type" => "text/plain"
    }]}
}
```

The management CLI however provides high level commands to display or save binary stream attachments:

```
[domain@localhost:9990 /] attachment display --operation=/deployment=kitchensink.ear:read-content(path=META-INF/MANIFEST.MF)
ATTACHMENT d052340a-abb7-4a66-aa24-4eeeb6b256be:
Manifest-Version: 1.0
Archiver-Version: Plexus Archiver
Built-By: mjurc
Created-By: Apache Maven 3.3.9
Build-Jdk: 1.8.0_91
```

```
[domain@localhost:9990 /] attachment save --operation=/deployment=kitchensink.ear:read-content(path=META-INF/MANIFEST.MF) --file=example
File saved to /home/mjurc/wildfly/build/target/wildfly-11.0.0.Alpha1-SNAPSHOT/example
```

When you deploy content, the domain controller adds two types of entries to the `domain.xml` configuration file, one showing global information about the deployment, and another for each relevant server group showing how it is used by that server group:

```xml
[...]
<deployments>
   <deployment name="test-application.war"
               runtime-name="test-application.war">
       <content sha1="dda9881fa7811b22f1424b4c5acccb13c71202bd"/>
   </deployment>
</deployments>
[...]
<server-groups>
   <server-group name="main-server-group" profile="default">
       [...]
       <deployments>
           <deployment name="test-application.war" runtime-name="test-application.war"/>
       </deployments>
   </server-group>
</server-groups>
[...]
```

~(See domain/configuration/domain.xml)~

Deployments on a standalone server work in a similar way to those on managed domains. The main difference is that there are no server group associations.

The same CLI commands used for managed domains work for standalone servers when deploying and removing an application:

```
[standalone@localhost:9990 /] deploy ~/Desktop/test-application.war
'test-application.war' deployed successfully.

[standalone@localhost:9990 /] undeploy test-application.war
Successfully undeployed test-application.war.
```

Deployment content (for example, war, ear, jar, and sar files) can be placed in the standalone/deployments directory of the WildFly distribution, in order to be automatically deployed into the server runtime. For this to work the `deployment-scanner` subsystem must be present. The scanner periodically checks the contents of the deployments directory and reacts to changes by updating the server.

|  | Users are encouraged to use the WildFly management APIs to upload and deploy deployment content instead of relying on the deployment scanner that periodically scans the directory, particularly if running production systems. |
| --- | --- |

The WildFly filesystem deployment scanner operates in one of two different modes, depending on whether it will directly monitor the deployment content in order to decide to deploy or redeploy it.

Auto-deploy mode:

The scanner will directly monitor the deployment content, automatically deploying new content and redeploying content whose timestamp has changed. This is similiar to the behavior of previous AS releases, although there are differences:

- A change in any file in an exploded deployment triggers redeploy. Because EE 6+ applications do not require deployment descriptors,  
	there is no attempt to monitor deployment descriptors and only redeploy when a deployment descriptor changes.
- The scanner will place marker files in this directory as an indication of the status of its attempts to deploy or undeploy content. These are detailed below.

Manual deploy mode:

The scanner will not attempt to directly monitor the deployment content and decide if or when the end user wishes the content to be deployed. Instead, the scanner relies on a system of marker files, with the user’s addition or removal of a marker file serving as a sort of command telling the scanner to deploy, undeploy or redeploy content.

Auto-deploy mode and manual deploy mode can be independently configured for zipped deployment content and exploded deployment content. This is done via the "auto-deploy" attribute on the deployment-scanner element in the standalone.xml configuration file:

```xml
<deployment-scanner scan-interval="5000" relative-to="jboss.server.base.dir"
   path="deployments" auto-deploy-zipped="true" auto-deploy-exploded="false"/>
```

By default, auto-deploy of zipped content is enabled, and auto-deploy of exploded content is disabled. Manual deploy mode is strongly recommended for exploded content, as exploded content is inherently vulnerable to the scanner trying to auto-deploy partially copied content.

The marker files always have the same name as the deployment content to which they relate, but with an additional file suffix appended. For example, the marker file to indicate the example.war file should be deployed is named example.war.dodeploy. Different marker file suffixes have different meanings.

The relevant marker file types are:

| File | Purpose |
| --- | --- |
| .dodeploy | Placed by the user to indicate that the given content should be deployed into the runtime (or redeployed if already deployed in the runtime.) |
| .skipdeploy | Disables auto-deploy of the content for as long as the file is present. Most useful for allowing updates to exploded content without having the scanner initiate redeploy in the middle of the update. Can be used with zipped content as well, although the scanner will detect in-progress changes to zipped content and wait until changes are complete. |
| .isdeploying | Placed by the deployment scanner service to indicate that it has noticed a.dodeploy file or new or updated auto-deploymode content and is in the process of deploying the content.This marker file will be deleted when the deployment process completes. |
| .deployed | Placed by the deployment scanner service to indicate that the given content has been deployed into the runtime. If an end user deletes this file, the content will be undeployed. |
| .failed | Placed by the deployment scanner service to indicate that the given content failed to deploy into the runtime. The contentof the file will include some information about the cause ofthe failure. Note that with auto-deploy mode, removing this file will make the deployment eligible for deployment again. |
| .isundeploying | Placed by the deployment scanner service to indicate that it has noticed a.deployed file has been deleted and the content is being undeployed. This marker file will be deleted when the undeployment process completes. |
| .undeployed | Placed by the deployment scanner service to indicate that the given content has been undeployed from the runtime. If an end user deletes this file, it has no impact. |
| .pending | Placed by the deployment scanner service to indicate that it has noticed the need to deploy content but has not yet instructed the server to deploy it. This file is created if the scanner detects that some auto-deploy content is still in the process of being copied or if there is some problem that prevents auto-deployment. The scanner will not instruct the server to deploy or undeploy any content (not just the directly affected content) as long as this condition holds. |

All examples assume variable $JBOSS\_HOME points to the root of the WildFly distribution.

1. Add new zipped content and deploy it:
	1. cp target/example.war/ $JBOSS\_HOME/standalone/deployments
	2. (Manual mode only) touch $JBOSS\_HOME/standalone/deployments/example.war.dodeploy
2. Add new unzipped content and deploy it:
	1. cp -r target/example.war/ $JBOSS\_HOME/standalone/deployments
	2. (Manual mode only) touch $JBOSS\_HOME/standalone/deployments/example.war.dodeploy
3. Undeploy currently deployed content:
	1. rm $JBOSS\_HOME/standalone/deployments/example.war.deployed
4. Auto-deploy mode only: Undeploy currently deployed content:
	1. rm $JBOSS\_HOME/standalone/deployments/example.war
5. Replace currently deployed zipped content with a new version and deploy it:
	1. cp target/example.war/ $JBOSS\_HOME/standalone/deployments
	2. (Manual mode only) touch $JBOSS\_HOME/standalone/deployments/example.war.dodeploy
6. Manual mode only: Replace currently deployed unzipped content with a new version and deploy it:
	1. rm $JBOSS\_HOME/standalone/deployments/example.war.deployed
	2. wait for $JBOSS\_HOME/standalone/deployments/example.war.undeployed file to appear
	3. cp -r target/example.war/ $JBOSS\_HOME/standalone/deployments
	4. touch $JBOSS\_HOME/standalone/deployments/example.war.dodeploy
7. Auto-deploy mode only: Replace currently deployed unzipped content with a new version and deploy it:
	1. touch $JBOSS\_HOME/standalone/deployments/example.war.skipdeploy
	2. cp -r target/example.war/ $JBOSS\_HOME/standalone/deployments
	3. rm $JBOSS\_HOME/standalone/deployments/example.war.skipdeploy
8. Manual mode only: Live replace portions of currently deployed unzipped content without redeploying:
	1. cp -r target/example.war/foo.html $JBOSS\_HOME/standalone/deployments/example.war
9. Auto-deploy mode only: Live replace portions of currently deployed unzipped content without redeploying:
	1. touch $JBOSS\_HOME/standalone/deployments/example.war.skipdeploy
	2. cp -r target/example.war/foo.html $JBOSS\_HOME/standalone/deployments/example.war
10. Manual or auto-deploy mode: Redeploy currently deployed content (i.e. bounce it with no content change):
	1. touch $JBOSS\_HOME/standalone/deployments/example.war.dodeploy
11. Auto-deploy mode only: Redeploy currently deployed content (i.e. bounce it with no content change):
	1. touch $JBOSS\_HOME/standalone/deployments/example.war

|  | The above examples use Unix shell commands. Windows equivalents are: cp src dest -→ xcopy /y src dest   cp -r src dest -→ xcopy /e /s /y src dest   rm afile -→ del afile   touch afile -→ echo>> afile |
| --- | --- |

Note that the behavior of 'touch' and 'echo' are different but the differences are not relevant to the usages in the examples above.

WildFly supports two mechanisms for dealing with deployment content – managed and unmanaged deployments.

With a managed deployment the server takes the deployment content and copies it into an internal content repository and thereafter uses that copy of the content, not the original user-provided content. The server is thereafter responsible for the content it uses.

With an unmanaged deployment the user provides the local filesystem path of deployment content, and the server directly uses that content. However, the user is responsible for ensuring that content, e.g. for making sure that no changes are made to it that will negatively impact the functioning of the deployed application.

To help you differentiate managed from unmanaged deployments the deployment model has a runtime boolean attribute 'managed'.

Managed deployments have a number of benefits over unmanaged:

- They can be manipulated by remote management clients, not requiring access to the server filesystem.
- In a managed domain, WildFly/EAP will take responsibility for replicating a copy of the deployment to all hosts/servers in the domain where it is needed. With an unmanaged deployment, it is the user’s responsibility to have the deployment available on the local filesystem on all relevant hosts, at a consistent path.
- The deployment content actually used is stored on the filesystem in the internal content repository, which should help shelter it from unintended changes.

All of the previous examples above illustrate using managed deployments, except for any discussion of deployment scanner handling of exploded deployments. In WildFly 10 and earlier exploded deployments are always unmanaged, this is no longer the case since WildFly 11.

For a managed deployment, the actual file the server uses when creating runtime services is not the file provided to the CLI `deploy` command or to the web console. It is a copy of that file stored in an internal content repository. The repository is located in the `domain/data/content` directory for a managed domain, or in `standalone/data/content` for a standalone server. Actual binaries are stored in a subdirectory:

```
ls domain/data/content/
  |---/47
  |-----95cc29338b5049e238941231b36b3946952991
  |---/dd
  |-----a9881fa7811b22f1424b4c5acccb13c71202bd
```

|  | The location of the content repository and its internal structure is subject to change at any time and should not be relied upon by end users. |
| --- | --- |

The description of a managed deployment in the domain or standalone configuration file includes an attribute recording the SHA1 hash of the deployment content:

```xml
<deployments>
   <deployment name="test-application.war"
               runtime-name="test-application.war">
       <content sha1="dda9881fa7811b22f1424b4c5acccb13c71202bd"/>
   </deployment>
</deployments>
```

The WildFly process calculates and records that hash when the user invokes a management operation (e.g. CLI `deploy` command or using the console) providing deployment content. The user is not expected to calculate the hash.

The sha1 attribute in the content element tells the WildFly process where to find the deployment content in its internal content repository.

In a domain each host will have a copy of the content needed by its servers in its own local content repository. The WildFly domain controller and secondary Host Controller processes take responsibility for ensuring each host has the needed content.

An unmanaged deployment is one where the server directly deploys the content at a path you specify instead of making an internal copy and then deploying the copy.

Initially deploying an unmanaged deployment is much like deploying a managed one, except you tell WildFly that you do not want the deployment to be managed:

```
[standalone@localhost:9990 /] deploy ~/Desktop/test-application.war --unmanaged
'test-application.war' deployed successfully.
```

When you do this, instead of the server making a copy of the content at `/Desktop/test-application.war`, calculating the hash of the content, storing the hash in the configuration file and then installing the copy into the runtime, instead it will convert `/Desktop/test-application.war` to an absolute path, store the path in the configuration file, and then install the original content in the runtime.

You can also use unmanaged deployments in a domain:

```
[domain@localhost:9990 /] deploy /home/example/Desktop/test-application.war --server-group=main-server-group --unmanaged
'test-application.war' deployed successfully.
```

However, before you run this command you must ensure that a copy of the content is present on all machines that have servers in the target server groups, all at the same filesystem path. The domain will not copy the file for you.

Undeploy is no different from a managed undeploy:

```
[standalone@localhost:9990 /] undeploy test-application.war
Successfully undeployed test-application.war.
```

Doing a replacement of the deployment with a new version is a bit different, the server is using the file you want to replace. You should undeploy the deployment, replace the content, and then deploy again. Or you can stop the server, replace the deployment and deploy again.

Deployment overlays are our way of 'overlaying' content into an existing deployment, without physically modifying the contents of the deployment archive. Possible use cases include swapping out deployment descriptors, modifying static web resources to change the branding of an application, or even replacing jar libraries with different versions.

Deployment overlays have a different lifecycle to a deployment. In order to use a deployment overlay, you first create the overlay, using the CLI or the management API. You then add files to the overlay, specifying the deployment paths you want them to overlay. Once you have created the overlay you then have to link it to a deployment name (which is done slightly differently depending on if you are in standalone or domain mode). Once you have created the link any deployment that matches the specified deployment name will have the overlay applied.

When you modify or create an overlay it will not affect existing deployments, they must be redeployed in order to take effect

To create a deployment overlay the CLI provides a high level command to do all the steps specified above in one go. An example command is given below for both standalone and domain mode:

```
deployment-overlay add --name=myOverlay --content=/WEB-INF/web.xml=/myFiles/myWeb.xml,/WEB-INF/ejb-jar.xml=/myFiles/myEjbJar.xml --deployments=test.war,*-admin.war --redeploy-affected
```

```
deployment-overlay add --name=myOverlay --content=/WEB-INF/web.xml=/myFiles/myWeb.xml,/WEB-INF/ejb-jar.xml=/myFiles/myEjbJar.xml --deployments=test.war,*-admin.war --server-groups=main-server-group --redeploy-affected
```

Subsystem configuration reference:author: [user@example.com](mailto:user@example.com):icons: font:source-highlighter: coderay:toc: macro:toclevels: 2

The following chapters will focus on the high level management use cases that are available through the CLI and the web interface. For a detailed description of each subsystem configuration property, please consult the respective component reference.

Schema Location

|  | The configuration schemas can found in `$JBOSS_HOME/docs/schema`. |
| --- | --- |

The EE subsystem provides common functionality in the Jakarta EE platform, such as the EE Concurrency Utilities (JSR 236) and `@Resource` injection. The subsystem is also responsible for managing the lifecycle of Jakarta EE application’s deployments, that is, `.ear` files and configuration of global directories to share common libraries across all deployed applications.

The EE subsystem configuration may be used to:

- customise the deployment of Jakarta EE applications
- create EE Concurrency Utilities instances
- define the default bindings

The subsystem name is ee and this document covers EE subsystem version `5.0`, which XML namespace within WildFly XML configurations is `urn:jboss:domain:ee:5.0`. The path for the subsystem’s XML schema, within WildFly’s distribution, is `docs/schema/jboss-as-ee_5_0.xsd`.

Subsystem XML configuration example with all elements and attributes specified:

```xml
<subsystem xmlns="urn:jboss:domain:ee:5.0">
    <global-modules>
        <module name="org.jboss.logging"
                slot="main"/>
        <module name="org.apache.logging.log4j.api"
                annotations="true"
                meta-inf="true"
                services="false" />
    </global-modules>
    <global-directories>
        <directory name="common-libs" path="libs" relative-to="jboss.server.base.dir"/>
    </global-directories>
    <ear-subdeployments-isolated>true</ear-subdeployments-isolated>
    <spec-descriptor-property-replacement>false</spec-descriptor-property-replacement>
    <jboss-descriptor-property-replacement>false</jboss-descriptor-property-replacement>
    <annotation-property-replacement>false</annotation-property-replacement>
    <concurrent>
        <context-services>
            <context-service
                    name="default"
                    jndi-name="java:jboss/ee/concurrency/context/default"
                    use-transaction-setup-provider="true" />
        </context-services>
        <managed-thread-factories>
            <managed-thread-factory
                    name="default"
                    jndi-name="java:jboss/ee/concurrency/factory/default"
                    context-service="default"
                    priority="1" />
        </managed-thread-factories>
        <managed-executor-services>
            <managed-executor-service
                    name="default"
                    jndi-name="java:jboss/ee/concurrency/executor/default"
                    context-service="default"
                    thread-factory="default"
                    hung-task-threshold="60000"
                    core-threads="5"
                    max-threads="25"
                    keepalive-time="5000"
                    queue-length="1000000"
                    reject-policy="RETRY_ABORT" />
        </managed-executor-services>
        <managed-scheduled-executor-services>
            <managed-scheduled-executor-service
                    name="default"
                    jndi-name="java:jboss/ee/concurrency/scheduler/default"
                    context-service="default"
                    thread-factory="default"
                    hung-task-threshold="60000"
                    core-threads="5"
                    keepalive-time="5000"
                    reject-policy="RETRY_ABORT" />
        </managed-scheduled-executor-services>
    </concurrent>
    <default-bindings
            context-service="java:jboss/ee/concurrency/context/default"
            datasource="java:jboss/datasources/ExampleDS"
            jms-connection-factory="java:jboss/DefaultJMSConnectionFactory"
            managed-executor-service="java:jboss/ee/concurrency/executor/default"
            managed-scheduled-executor-service="java:jboss/ee/concurrency/scheduler/default"
            managed-thread-factory="java:jboss/ee/concurrency/factory/default" />
</subsystem>
```

The EE subsystem configuration allows the customisation of the deployment behaviour for Jakarta EE Applications.

Global modules is a set of JBoss Modules that will be added as dependencies to the JBoss Modules module of every Jakarta EE deployment. Such dependencies allows Jakarta EE deployments to see the classes exported by the global modules.

Each global module is defined through the `module` resource, an example of its XML configuration:

```xml
<global-modules>
  <module name="org.jboss.logging" slot="main"/>
  <module name="org.apache.logging.log4j.api" annotations="true" meta-inf="true" services="false" />
</global-modules>
```

The only mandatory attribute is the JBoss Modules module `name`, the `slot` attribute defaults to `main`, and both define the JBoss Modules module ID to reference.

The optional `annotations` attribute, which defaults to `false`, indicates if a pre-computed annotation index should be imported from META-INF/jandex.idx

The optional `services` attribute indicates if any services exposed in META-INF/services should be made available to the deployments class loader, and defaults to `false`.

The optional `meta-inf` attribute, which defaults to `true`, indicates if the Module’s `META-INF` path should be available to the deployment’s class loader.

Global modules can be used to share common libraries across all deployed applications, but it could be impractical if the name of a shared library changes very often or if there are many libraries you want to share. Both cases will require changes in the underlying module.xml that represents this global module.

The EE subsystem allows the configuration of a global directory, which represents a directory tree scanned automatically to include.jar files and resources as a single additional dependency. This module dependency is added as a system dependency on each deployed application. Basically, with a global directory, you will be relying on WildFly to automate the maintenance and configuration of a JBoss Modules module that represents the jar files and resources of a specific directory.

You can configure a global directory using the following operation:

```xml
[standalone@localhost:9990 /] /subsystem=ee/global-directory=my-common-libs:add(path=lib, relative-to=jboss.home.dir)
```

The following attributes are available on the global-directory resource:

- path: The path of the directory to scan. (Mandatory)
- relative-to: The name of another previously named path, or of one of the standard paths provided by the system. (Optional)

When a `global-directory` is created, the server establishes a JBoss Modules module with one [Path Resource Loader](https://jboss-modules.github.io/jboss-modules/manual/#path-resource-loader) created using 'path' and 'relative-to' attributes and one [Jar Resource loader](https://jboss-modules.github.io/jboss-modules/manual/#jar-resource-loader) for each jar file included in this directory and its subdirectories.

The 'Path Resource Loader' will make available any file as a resource to the application. The 'Jar Resource loader' will make available any class inside of the jar file to the applications.

For example, suppose you have configured one global directory pointing to the following directory tree:

```
/my-common-libs/Z/a-lib.jar
/my-common-libs/A/A/z-lib.jar
/my-common-libs/A/a-lib.jar
/my-common-libs/A/b-lib.jar
/my-common-libs/a-lib.jar
/my-common-libs/A/B/a-lib.jar
/my-common-libs/properties-1.properties
/my-common-libs/A/B/properties-2.properties
```

The JBoss Modules module generated after scanning this global-directory will be equivalent to the following module.xml:

```
<module xmlns="urn:jboss:module:1.9" name="deployment.external.global-directory.my-common-libs">
    <resources>
        <resource-root path="/my-common-libs"/>
        <resource-root path="/my-common-libs/a-lib.jar"/>
        <resource-root path="/my-common-libs/A/a-lib.jar"/>
        <resource-root path="/my-common-libs/A/b-lib.jar"/>
        <resource-root path="/my-common-libs/A/A/z-lib.jar"/>
        <resource-root path="/my-common-libs/A/B/a-lib.jar"/>
        <resource-root path="/my-common-libs/Z/a-lib.jar"/>
    </resources>

    <dependencies>
        <module name="javaee.api"/>
    </dependencies>
</module>
```

The name of the generated module follows the pattern *deployment.external.global-directory.{global-directory-name}* and as such, it can be excluded selectively using your deployment-structure.xml.

All resources will be available from the application class loader. For example, you could access the above property files using the context ClassLoader of your current thread:

```
Thread.currentThread().getContextClassLoader().getResourceAsStream("properties-1.properties");
Thread.currentThread().getContextClassLoader().getResourceAsStream("A/B/properties-2.properties");
```

All classes inside of each jar file will also be available, and the order of how the resource-root are created internally will govern the order of the class loading. The jar resources of the generated module will be created iterating over all jar files found in the directory tree. Each directory is scanned alphabetically starting from the root, and on each level, each subdirectory is also explored alphabetically until visiting all the branch. Files found on each level are also added in alphabetical order.

Notice you should know which classes are exposed on each.jar file and avoid conflicts including the same class twice with incompatible binary change. In those cases, classloading errors are likely to occur. Specifically, you should not add classes that interfere with the classes the server already makes available for your application; the goal of a global directory is not to override and replace existing library versions shipped with the server. It is a facility that will allow moving common frameworks you usually add to your application libs to a common place to facilitate maintenance.

The module created from the shared directory is loaded as soon as the first application is deployed in the server after creating the global-directory. That means, if the server is started/restarted and there are no applications deployed, then the global directory is neither scanned nor the module loaded. Any change in any of the contents of the global-directory will require a server reload to make them available to the deployed applications.

In case of domain mode or distributed environments, it is the user responsibility to make the content of the configured global directory consistent across all the server instances, as well as distribute the jar files that they contain.

A flag indicating whether each of the subdeployments within a `.ear` can access classes belonging to another subdeployment within the same `.ear`. The default value is `false`, which allows the subdeployments to see classes belonging to other subdeployments within the `.ear`.

```xml
<ear-subdeployments-isolated>true</ear-subdeployments-isolated>
```

For example:

```
myapp.ear
|
|--- web.war
|
|--- ejb1.jar
|
|--- ejb2.jar
```

If the `ear-subdeployments-isolated` is set to false, then the classes in `web.war` can access classes belonging to `ejb1.jar` and `ejb2.jar`. Similarly, classes from `ejb1.jar` can access classes from `ejb2.jar` (and vice-versa).

|  | This flag has no effect on the isolated classloader of the `.war` file(s), i.e. irrespective of whether this flag is set to `true` or `false`, the `.war` within a `.ear` will have a isolated classloader, and other subdeployments within that `.ear` will not be able to access classes from that `.war`. This is as per spec. |
| --- | --- |

The EE subsystem configuration includes flags to configure whether system property replacement will be done on XML descriptors and Java Annotations included in Jakarta EE deployments.

|  | System properties etc are resolved in the security context of the application server itself, not the deployment that contains the file. This means that if you are running with a security manager and enable this property, a deployment can potentially access system properties or environment entries that the security manager would have otherwise prevented. |
| --- | --- |

Flag indicating whether system property replacement will be performed on standard Jakarta EE XML descriptors. If not configured this defaults to `true`, however it is set to `false` in the standard configuration files shipped with WildFly.

```xml
<spec-descriptor-property-replacement>false</spec-descriptor-property-replacement>
```

When enabled, properties can be replaced in the following deployment descriptors:

- ejb-jar.xml
- persistence.xml
- application.xml
- web.xml
- permissions.xml

Flag indicating whether system property replacement will be performed on WildFly proprietary XML descriptors, such as `jboss-app.xml`. This defaults to `true`.

```xml
<jboss-descriptor-property-replacement>false</jboss-descriptor-property-replacement>
```

When enabled, properties can be replaced in the following deployment descriptors:

- jboss-ejb3.xml
- jboss-app.xml
- jboss-web.xml
- jboss-permissions.xml
- \*-jms.xml
- \*-ds.xml

Flag indicating whether system property replacement will be performed on Java annotations. The default value is `false`.

```xml
<annotation-property-replacement>false</annotation-property-replacement>
```

EE Concurrency Utilities (JSR 236) were introduced to ease the task of writing multithreaded applications. Instances of these utilities are managed by WildFly, and the related configuration.

The Context Service is a concurrency utility which creates contextual proxies from existent objects. WildFly Context Services are also used to propagate the context from a Jakarta EE application invocation thread, to the threads internally used by the other EE Concurrency Utilities. Context Service instances may be created using the subsystem XML configuration:

```xml
<context-services>
   <context-service
name="default"
jndi-name="java:jboss/ee/concurrency/context/default"
use-transaction-setup-provider="true" />
 </context-services>
```

The `name` attribute is mandatory, and it’s value should be a unique name within all Context Services.

The `jndi-name` attribute is also mandatory, and defines where in the JNDI the Context Service should be placed.

The optional `use-trasaction-setup-provider` attribute indicates if the contextual proxies built by the Context Service should suspend transactions in context, when invoking the proxy objects, and its value defaults to true.

Management clients, such as the WildFly CLI, may also be used to configure Context Service instances. An example to `add` and `remove` one named `other`:

```
/subsystem=ee/context-service=other:add(jndi-name=java\:jboss\/ee\/concurrency\/other)
/subsystem=ee/context-service=other:remove
```

The Managed Thread Factory allows Jakarta EE applications to create new threads. WildFly Managed Thread Factory instances may also, optionally, use a Context Service instance to propagate the Jakarta EE application thread’s context to the new threads. Instance creation is done through the EE subsystem, by editing the subsystem XML configuration:

```xml
<managed-thread-factories>
   <managed-thread-factory
name="default"
jndi-name="java:jboss/ee/concurrency/factory/default"
context-service="default"
priority="1" />
 </managed-thread-factories>
```

The `name` attribute is mandatory, and it’s value should be a unique name within all Managed Thread Factories.

The `jndi-name` attribute is also mandatory, and defines where in the JNDI the Managed Thread Factory should be placed.

The optional `context-service` references an existent Context Service by its `name`. If specified then thread created by the factory will propagate the invocation context, present when creating the thread.

The optional `priority` indicates the priority for new threads created by the factory, and defaults to `5`.

Management clients, such as the WildFly CLI, may also be used to configure Managed Thread Factory instances. An example to `add` and `remove` one named `other`:

```
/subsystem=ee/managed-thread-factory=other:add(jndi-name=java\:jboss\/ee\/factory\/other)
/subsystem=ee/managed-thread-factory=other:remove
```

The Managed Executor Service is the Jakarta EE adaptation of Java SE Executor Service, providing to Jakarta EE applications the functionality of asynchronous task execution. WildFly is responsible to manage the lifecycle of Managed Executor Service instances, which are specified through the EE subsystem XML configuration:

```xml
<managed-executor-services>
    <managed-executor-service
        name="default"
        jndi-name="java:jboss/ee/concurrency/executor/default"
        context-service="default"
        thread-factory="default"
        hung-task-threshold="60000"
        hung-task-termination-period="60000"
        core-threads="5"
        max-threads="25"
        keepalive-time="5000"
        queue-length="1000000"
        reject-policy="RETRY_ABORT" />
</managed-executor-services>
```

The `name` attribute is mandatory, and it’s value should be a unique name within all Managed Executor Services.

The `jndi-name` attribute is also mandatory, and defines where in the JNDI the Managed Executor Service should be placed.

The optional `context-service` references an existent Context Service by its `name`. If specified then the referenced Context Service will capture the invocation context present when submitting a task to the executor, which will then be used when executing the task.

The optional `thread-factory` references an existent Managed Thread Factory by its `name`, to handle the creation of internal threads. If not specified then a Managed Thread Factory with default configuration will be created and used internally.

The mandatory `core-threads` provides the number of threads to keep in the executor’s pool, even if they are idle. If this is not defined or is set to 0, the core pool size will be calculated based on the number of available processors.

The optional `queue-length` indicates the number of tasks that can be stored in the input queue. The default value is `0`, which means the queue capacity is unlimited.

The executor’s task queue is based on the values of the attributes `core-threads` and `queue-length`:

- If `queue-length` is `0`, or `queue-length` is `Integer.MAX_VALUE (2147483647)` and `core-threads` is `0`, direct handoff queuing strategy will be used and a synchronous queue will be created.
- If `queue-length` is `Integer.MAX_VALUE` but `core-threads` is not `0`, an unbounded queue will be used.
- For any other valid value for `queue-length`, a bounded queue wil be created.

The optional `hung-task-threshold` defines a runtime threshold value, in milliseconds, for tasks to be considered hung by the executor. A value of `0` will never consider tasks to be hung.

The optional `hung-task-termination-period` defines the period, in milliseconds, for attempting the termination of hung tasks, by cancelling their execution, and interrupting their executing threads. Please note that the termination of a cancelled hung task is not guaranteed. A value of `0`, which is the default, deactivates the periodic cancellation of hung tasks. Management clients, such as the WildFly CLI, may still be used to manually attempt the termination of hung tasks:

```
/subsystem=ee/managed-executor-service=other:terminate-hung-tasks
```

The optional `long-running-tasks` is a hint to optimize the execution of long running tasks, and defaults to `false`.

The optional `max-threads` defines the the maximum number of threads used by the executor, which defaults to Integer.MAX\_VALUE (2147483647).

The optional `keepalive-time` defines the time, in milliseconds, that an internal thread may be idle. The attribute default value is `60000`.

The optional reject-policy defines the policy to use when a task is rejected by the executor. The attribute value may be the default `ABORT`, which means an exception should be thrown, or `RETRY_ABORT`, which means the executor will try to submit it once more, before throwing an exception.

Management clients, such as the WildFly CLI, may also be used to configure Managed Executor Service instances. An example to `add` and `remove` one named `other`:

```
/subsystem=ee/managed-executor-service=other:add(jndi-name=java\:jboss\/ee\/executor\/other, core-threads=2)
/subsystem=ee/managed-executor-service=other:remove
```

The Managed Scheduled Executor Service is the Jakarta EE adaptation of Java SE Scheduled Executor Service, providing to Jakarta EE applications the functionality of scheduling task execution. WildFly is responsible to manage the lifecycle of Managed Scheduled Executor Service instances, which are specified through the EE subsystem XML configuration:

```xml
<managed-scheduled-executor-services>
    <managed-scheduled-executor-service
        name="default"
        jndi-name="java:jboss/ee/concurrency/scheduler/default"
        context-service="default"
        thread-factory="default"
        hung-task-threshold="60000"
        core-threads="5"
        keepalive-time="5000"
        reject-policy="RETRY_ABORT" />
</managed-scheduled-executor-services>
```

The `name` attribute is mandatory, and it’s value should be a unique name within all Managed Scheduled Executor Services.

The `jndi-name` attribute is also mandatory, and defines where in the JNDI the Managed Scheduled Executor Service should be placed.

The optional `context-service` references an existent Context Service by its `name`. If specified then the referenced Context Service will capture the invocation context present when submitting a task to the executor, which will then be used when executing the task.

The optional `thread-factory` references an existent Managed Thread Factory by its `name`, to handle the creation of internal threads. If not specified then a Managed Thread Factory with default configuration will be created and used internally.

The mandatory `core-threads` provides the number of threads to keep in the executor’s pool, even if they are idle. A value of `0` means there is no limit.

The optional `hung-task-threshold` defines a runtime threshold value, in milliseconds, for tasks to be considered hung by the executor. A value of `0` will never consider tasks to be hung.

The optional `hung-task-termination-period` defines the period, in milliseconds, for attempting the termination of hung tasks, by cancelling their execution, and interrupting their executing threads. Please note that the termination of a cancelled hung task is not guaranteed. A value of `0`, which is the default, deactivates the periodic cancellation of hung tasks. Management clients, such as the WildFly CLI, may still be used to manually attempt the termination of hung tasks:

```
/subsystem=ee/managed-scheduled-executor-service=other:terminate-hung-tasks
```

The optional `long-running-tasks` is a hint to optimize the execution of long running tasks, and defaults to `false`.

The optional `keepalive-time` defines the time, in milliseconds, that an internal thread may be idle. The attribute default value is `60000`.

The optional reject-policy defines the policy to use when a task is rejected by the executor. The attribute value may be the default `ABORT`, which means an exception should be thrown, or `RETRY_ABORT`, which means the executor will try to submit it once more, before throwing an exception.

Management clients, such as the WildFly CLI, may also be used to configure Managed Scheduled Executor Service instances. An example to `add` and `remove` one named `other`:

```
/subsystem=ee/managed-scheduled-executor-service=other:add(jndi-name=java\:jboss\/ee\/scheduler\/other, core-threads=2)
/subsystem=ee/managed-scheduled-executor-service=other:remove
```

The Jakarta EE Specification mandates the existence of a default instance for each of the following resources:

- Context Service
- Datasource
- Jakarta Messaging Connection Factory
- Managed Executor Service
- Managed Scheduled Executor Service
- Managed Thread Factory

The EE subsystem looks up the default instances from JNDI, using the names in the default bindings configuration, before placing those in the standard JNDI names, such as `java:comp/DefaultManagedExecutorService`:

```xml
<default-bindings
context-service="java:jboss/ee/concurrency/context/default"
datasource="java:jboss/datasources/ExampleDS"
jms-connection-factory="java:jboss/DefaultJMSConnectionFactory"
managed-executor-service="java:jboss/ee/concurrency/executor/default"
managed-scheduled-executor-service="java:jboss/ee/concurrency/scheduler/default"
managed-thread-factory="java:jboss/ee/concurrency/factory/default" />
```

Above bindings become application dependencies upon deployment. However in some cases they might not be required or covered by non-default resources. In such case default binding could be:

- rewriten - to point to user configured resource(:write-attribute(name=…,value=…) )
- undefined - if there is no need for runtime dependency(:undefine-attribute(name=…) )

|  | The default bindings are optional, if the jndi name for a default binding is not configured then the related resource will not be available to Jakarta EE applications. |
| --- | --- |

|  | If default EE resources are not required and bindings do not point at them, it is safe to remove or turn off default services. |
| --- | --- |

The Naming subsystem provides the JNDI implementation on WildFly, and its configuration allows to:

- bind entries in global JNDI namespaces
- turn off/on the remote JNDI interface

The subsystem name is naming and this document covers Naming subsystem version `2.0`, which XML namespace within WildFly XML configurations is `urn:jboss:domain:naming:2.0`. The path for the subsystem’s XML schema, within WildFly’s distribution, is `docs/schema/jboss-as-naming_2_0.xsd`.

Subsystem XML configuration example with all elements and attributes specified:

```xml
<subsystem xmlns="urn:jboss:domain:naming:2.0">
    <bindings>
        <simple name="java:global/a" value="100" type="int" />
        <simple name="java:global/jboss.org/docs/url" value="https://docs.jboss.org" type="java.net.URL" />
        <object-factory name="java:global/foo/bar/factory" module="org.foo.bar" class="org.foo.bar.ObjectFactory" />
        <external-context name="java:global/federation/ldap/example" class="javax.naming.directory.InitialDirContext" cache="true">
            <environment>
                <property name="java.naming.factory.initial" value="com.sun.jndi.ldap.LdapCtxFactory" />
                <property name="java.naming.provider.url" value="ldap://ldap.example.com:389" />
                <property name="java.naming.security.authentication" value="simple" />
                <property name="java.naming.security.principal" value="uid=admin,ou=system" />
                <property name="java.naming.security.credentials" value="secret" />
            </environment>
        </external-context>
        <lookup name="java:global/c" lookup="java:global/b" />
    </bindings>
    <remote-naming/>
</subsystem>
```

The Naming subsystem configuration allows binding entries into the following global JNDI namespaces:

- `java:global`
- `java:jboss`
- `java:`

|  | If WildFly is to be used as a Jakarta EE application server, then it’s recommended to opt for `java:global`, since it is a standard (i.e. portable) namespace. |
| --- | --- |

Four different types of bindings are supported:

- Simple
- Object Factory
- External Context
- Lookup

In the subsystem’s XML configuration, global bindings are configured through the `<bindings />` XML element, as an example:

```xml
<bindings>
    <simple name="java:global/a" value="100" type="int" />
    <object-factory name="java:global/foo/bar/factory" module="org.foo.bar" class="org.foo.bar.ObjectFactory" />
    <external-context name="java:global/federation/ldap/example" class="javax.naming.directory.InitialDirContext" cache="true">
        <environment>
            <property name="java.naming.factory.initial" value="com.sun.jndi.ldap.LdapCtxFactory" />
            <property name="java.naming.provider.url" value="ldap://ldap.example.com:389" />
            <property name="java.naming.security.authentication" value="simple" />
            <property name="java.naming.security.principal" value="uid=admin,ou=system" />
            <property name="java.naming.security.credentials" value="secret" />
        </environment>
    </external-context>
    <lookup name="java:global/c" lookup="java:global/b" />
</bindings>
```

A simple binding is a primitive or java.net.URL entry, and it is defined through the `simple` XML element. An example of its XML configuration:

```xml
<simple name="java:global/a" value="100" type="int" />
```

The `name` attribute is mandatory and specifies the target JNDI name for the entry.

The `value` attribute is mandatory and defines the entry’s value.

The optional `type` attribute, which defaults to `java.lang.String`, specifies the type of the entry’s value. Besides java.lang.String, allowed types are all the primitive types and their corresponding object wrapper classes, such as int or java.lang.Integer, and java.net.URL.

Management clients, such as the WildFly CLI, may be used to configure simple bindings. An example to `add` and `remove` the one in the XML example above:

```
/subsystem=naming/binding=java\:global\/a:add(binding-type=simple, type=int, value=100)
/subsystem=naming/binding=java\:global\/a:remove
```

The Naming subsystem configuration allows the binding of `javax.naming.spi.ObjectFactory` entries, through the `object-factory` XML element, for instance:

```xml
<object-factory name="java:global/foo/bar/factory" module="org.foo.bar" class="org.foo.bar.ObjectFactory">
    <environment>
        <property name="p1" value="v1" />
        <property name="p2" value="v2" />
    </environment>
</object-factory>
```

The `name` attribute is mandatory and specifies the target JNDI name for the entry.

The `class` attribute is mandatory and defines the object factory’s Java type.

The `module` attribute is mandatory and specifies the JBoss Module ID where the object factory Java class may be loaded from.

The optional `environment` child element may be used to provide a custom environment to the object factory.

Management clients, such as the WildFly CLI, may be used to configure object factory bindings. An example to `add` and `remove` the one in the XML example above:

```
/subsystem=naming/binding=java\:global\/foo\/bar\/factory:add(binding-type=object-factory, module=org.foo.bar, class=org.foo.bar.ObjectFactory, environment=[p1=v1, p2=v2])
/subsystem=naming/binding=java\:global\/foo\/bar\/factory:remove
```

Federation of external JNDI contexts, such as a LDAP context, are achieved by adding External Context bindings to the global bindings configuration, through the `external-context` XML element. An example of its XML configuration:

```xml
<external-context name="java:global/federation/ldap/example" class="javax.naming.directory.InitialDirContext" cache="true">
    <environment>
        <property name="java.naming.factory.initial" value="com.sun.jndi.ldap.LdapCtxFactory" />
        <property name="java.naming.provider.url" value="ldap://ldap.example.com:389" />
        <property name="java.naming.security.authentication" value="simple" />
        <property name="java.naming.security.principal" value="uid=admin,ou=system" />
        <property name="java.naming.security.credentials" value="secret" />
    </environment>
</external-context>
```

The `name` attribute is mandatory and specifies the target JNDI name for the entry.

The `class` attribute is mandatory and indicates the Java initial naming context type used to create the federated context. Note that such type must have a constructor with a single environment map argument.

The optional `module` attribute specifies the JBoss Module ID where any classes required by the external JNDI context may be loaded from.

The optional `cache` attribute, which value defaults to `false`, indicates if the external context instance should be cached.

The optional `environment` child element may be used to provide the custom environment needed to lookup the external context.

Management clients, such as the WildFly CLI, may be used to configure external context bindings. An example to `add` and `remove` the one in the XML example above:

```
/subsystem=naming/binding=java\:global\/federation\/ldap\/example:add(binding-type=external-context, cache=true, class=javax.naming.directory.InitialDirContext, environment=[java.naming.factory.initial=com.sun.jndi.ldap.LdapCtxFactory, java.naming.provider.url=ldap\:\/\/ldap.example.com\:389, java.naming.security.authentication=simple, java.naming.security.principal=uid\=admin\,ou\=system, java.naming.security.credentials= secret])
 
/subsystem=naming/binding=java\:global\/federation\/ldap\/example:remove
```

Some JNDI providers may fail when their resources are looked up if they do not implement properly the lookup(Name) method. Their errors would look like:

11:31:49,047 ERROR org.jboss.resource.adapter.jms.inflow.JmsActivation (default-threads -1) javax.naming.InvalidNameException: Only support CompoundName namesat com.tibco.tibjms.naming.TibjmsContext.lookup(TibjmsContext.java:504)at javax.naming.InitialContext.lookup(InitialContext.java:421)

To work around their shortcomings, the `org.jboss.as.naming.lookup.by.string` property can be specified in the external-context’s environment to use instead the lookup(String) method (with a performance degradation):

```xml
<property name="org.jboss.as.naming.lookup.by.string" value="true"/>
```

**Binding Aliases**

The Naming subsystem configuration allows the binding of existent entries into additional names, i.e. aliases. Binding aliases are specified through the `lookup` XML element. An example of its XML configuration:

```xml
<lookup name="java:global/c" lookup="java:global/b" />
```

The `name` attribute is mandatory and specifies the target JNDI name for the entry.

The `lookup` attribute is mandatory and indicates the source JNDI name. It can chain lookups on external contexts. For example, having an external context bounded to *java:global/federation/ldap/example*, searching can be done there by setting `lookup` attribute to *java:global/federation/ldap/example/subfolder*.

Management clients, such as the WildFly CLI, may be used to configure binding aliases. An example to `add` and `remove` the one in the XML example above:

```
/subsystem=naming/binding=java\:global\/c:add(binding-type=lookup, lookup=java\:global\/b)
/subsystem=naming/binding=java\:global\/c:remove
```

The Naming subsystem configuration may be used to (de)activate the remote JNDI interface, which allows clients to lookup entries present in a remote WildFly instance.

|  | Only entries within the `java:jboss/exported` context are accessible over remote JNDI. |
| --- | --- |

In the subsystem’s XML configuration, remote JNDI access bindings are configured through the `<remote-naming />` XML element:

```xml
<remote-naming />
```

Management clients, such as the WildFly CLI, may be used to add/remove the remote JNDI interface. An example to `add` and `remove` the one in the XML example above:

```
/subsystem=naming/service=remote-naming:add
/subsystem=naming/service=remote-naming:remove
```

Datasources are configured through the *datasource* subsystem. Declaring a new datasource consists of two separate steps: You would need to provide a JDBC driver and define a datasource that references the driver you installed.

The recommended way to install a JDBC driver into WildFly 27 is to deploy it as a regular JAR deployment. The reason for this is that when you run WildFly in domain mode, deployments are automatically propagated to all servers to which the deployment applies; thus distribution of the driver JAR is one less thing for you to worry about!

Any JDBC 4-compliant driver will automatically be recognized and installed into the system by name and version. A JDBC JAR is identified using the Java service provider mechanism. Such JARs will contain a text a file named `META-INF/services/java.sql.Driver`, which contains the name of the class(es) of the Drivers which exist in that JAR. If your JDBC driver JAR is not JDBC 4-compliant, it can be made deployable in one of a few ways.

**Modify the JAR**

The most straightforward solution is to simply modify the JAR and add the missing file. You can do this from your command shell by:

1. Change to, or create, an empty temporary directory.
2. Create a `META-INF` subdirectory.
3. Create a `META-INF/services` subdirectory.
4. Create a `META-INF/services/java.sql.Driver` file which contains one line - the fully-qualified class name of the JDBC driver.
5. Use the `jar` command-line tool to update the JAR like this:

```
jar \-uf jdbc-driver.jar META-INF/services/java.sql.Driver
```

For a detailed explanation how to deploy JDBC 4 compliant driver jar, please refer to the chapter " [Application Deployment](#application-deployment) ".

The datasource itself is defined within the subsystem *datasources*:

```xml
<subsystem xmlns="urn:jboss:domain:datasources:4.0">
    <datasources>
        <datasource jndi-name="java:jboss/datasources/ExampleDS" pool-name="ExampleDS">
            <connection-url>jdbc:h2:mem:test;DB_CLOSE_DELAY=-1</connection-url>
            <driver>h2</driver>
            <pool>
                <min-pool-size>10</min-pool-size>
                <max-pool-size>20</max-pool-size>
                <prefill>true</prefill>
            </pool>
            <security>
                <user-name>sa</user-name>
                <password>sa</password>
            </security>
        </datasource>
        <xa-datasource jndi-name="java:jboss/datasources/ExampleXADS" pool-name="ExampleXADS">
           <driver>h2</driver>
           <xa-datasource-property name="URL">jdbc:h2:mem:test</xa-datasource-property>
           <xa-pool>
                <min-pool-size>10</min-pool-size>
                <max-pool-size>20</max-pool-size>
                <prefill>true</prefill>
           </xa-pool>
           <security>
                <user-name>sa</user-name>
                <password>sa</password>
           </security>
        </xa-datasource>
        <drivers>
            <driver name="h2" module="com.h2database.h2">
                <xa-datasource-class>org.h2.jdbcx.JdbcDataSource</xa-datasource-class>
            </driver>
        </drivers>
  </datasources>
 
</subsystem>
```

<sub>(See</sub> `standalone/configuration/standalone.xml` <sub>)</sub>

As you can see the datasource references a driver by it’s logical name.

You can easily query the same information through the CLI:

```
[standalone@localhost:9990 /] /subsystem=datasources:read-resource(recursive=true)
{
    "outcome" => "success",
    "result" => {
        "data-source" => {"H2DS" => {
            "connection-url" => "jdbc:h2:mem:test;DB_CLOSE_DELAY=-1",
            "jndi-name" => "java:/H2DS",
            "driver-name" => "h2",
            "pool-name" => "H2DS",
            "use-java-context" => true,
            "enabled" => true,
            "jta" => true,
            "pool-prefill" => true,
            "pool-use-strict-min" => false,
            "user-name" => "sa",
            "password" => "sa",
            "flush-strategy" => "FailingConnectionOnly",
            "background-validation" => false,
            "use-fast-fail" => false,
            "validate-on-match" => false,
            "use-ccm" => true
        }},
        "xa-data-source" => undefined,
        "jdbc-driver" => {"h2" => {
            "driver-name" => "h2",
            "driver-module-name" => "com.h2database.h2",
            "driver-xa-datasource-class-name" => "org.h2.jdbcx.JdbcDataSource"
        }}
    }
}
 
 
[standalone@localhost:9990 /] /subsystem=datasources:installed-drivers-list
{
    "outcome" => "success",
    "result" => [{
        "driver-name" => "h2",
        "datasource-class-info" => [{"org.h2.jdbcx.JdbcDataSource" => {
            "URL" => "java.lang.String",
            "description" => "java.lang.String",
            "loginTimeout" => "int",
            "password" => "java.lang.String",
            "url" => "java.lang.String",
            "user" => "java.lang.String"
        }}],
        "deployment-name" => undefined,
        "driver-module-name" => "com.h2database.h2",
        "module-slot" => "main",
        "driver-xa-datasource-class-name" => "org.h2.jdbcx.JdbcDataSource",
        "driver-class-name" => "org.h2.Driver",
        "driver-major-version" => 1,
        "driver-minor-version" => 3,
        "jdbc-compliant" => true
    }]
}
```

|  | `datasource-class-info` shows connection properties defined in the `(xa-)datasource-class`. |
| --- | --- |

|  | Using the web console or the CLI greatly simplifies the deployment of JDBC drivers and the creation of datasources. |
| --- | --- |

The CLI offers a set of commands to create and modify datasources:

```
[standalone@localhost:9990 /] data-source --help
 
SYNOPSIS
  data-source --help [--properties | --commands] |
              (--name=<resource_id> (--<property>=<value>)*) |
              (<command> --name=<resource_id> (--<parameter>=<value>)*)
              [--headers={<operation_header> (;<operation_header>)*}]
DESCRIPTION
  The command is used to manage resources of type /subsystem=datasources/data-source.
[...]
 
 
[standalone@localhost:9990 /] xa-data-source --help
 
SYNOPSIS
  xa-data-source --help [--properties | --commands] |
                 (--name=<resource_id> (--<property>=<value>)*) |
                 (<command> --name=<resource_id> (--<parameter>=<value>)*)
                 [--headers={<operation_header> (;<operation_header>)*}]
 
DESCRIPTION
  The command is used to manage resources of type /subsystem=datasources/xa-data-source.
 
RESOURCE DESCRIPTION
  A JDBC XA data-source configuration
 
[...]
```

The datasource subsystem is provided by the [IronJacamar](http://www.jboss.org/ironjacamar) project. For a detailed description of the available configuration properties, please consult the project documentation.

The Agroal subsystem allows the definition of datasources. Declaring a new datasource consists of two separate steps: provide a JDBC driver and define a datasource that references the driver you installed.

The Agroal subsystem is provided by the [Agroal](https://agroal.github.io/) project. For a detailed description of the available configuration properties, please consult the project documentation.

If the WildFly configuration does not have Agroal subsystem enabled by default, it can be enabled in the following ways.

```xml
<extensions>
    <extension module="org.wildfly.extension.datasources-agroal"/>
    [...]
</extensions>
<subsystem xmlns="urn:jboss:domain:datasources-agroal:2.0">
    [...]
</subsystem>
```

```
[standalone@localhost:9990  /] /extension=org.wildfly.extension.datasources-agroal:add
{"outcome" => "success"}
[standalone@localhost:9990  /] /subsystem=datasources-agroal:add
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}
```

A driver definition is a reference to a class in a JDBC driver. Multiple definitions can be created on the same JDBC driver for multiple classes in it. Agroal requires an implementation of java.sql.Driver or javax.sql.DataSource for non-XA datasources, while for XA a javax.sql.XADataSource implementation is required.

|  | Agroal will try to load an java.sql.Driver from the specified module if the *class* is not defined |
| --- | --- |

|  | Any installed *driver* provides an operation called *class-info* that lists all the properties available for that particular class, that can be set in the *connection-factory*. |
| --- | --- |

```xml
<subsystem xmlns="urn:jboss:domain:datasources-agroal:2.0">
    [...]
    <drivers>
        <driver name="h2" module="com.h2database.h2" class="org.h2.Driver"/>
    </drivers>
</subsystem>
```

```
[standalone@localhost:9990  /] /subsystem=datasources-agroal/driver=h2:read-resource
{
    "outcome" => "success",
    "result" => {
        "class" => "org.h2.Driver",
        "module" => "com.h2database.h2"
    }
}
```

Agroal provides both XA and non-XA datasources and most of the attributes that define them are common. This definition is mainly split in two logical units: the *connection factory* and the *connection pool*. As the name implies, the *connection factory* has all that is required to create new connections and *connection pool* defines how connections are handled by the pool.

The *connection factory* requires a reference to a *driver* (see [agroal-driver-installation](#)). With a java.sql.Driver the preferred way to 'point' to the database is to specify an *url* attribute while for javax.sql.DataSource and javax.sql.XADataSource the preferred way is to specify *connection-properties*.

|  | Attributes *username* and *password* are provided for basic authentication with the database. Agroal does not allow *username* and *password* to be set as *connection-properties* due to security requirements. |
| --- | --- |

Other features provided by the *connection-factory* definition include the possibility of executing a SQL statement right after the connection has been created and to specify the isolation level of transactions in the database.

```xml
<subsystem xmlns="urn:jboss:domain:datasources-agroal:2.0">
     <datasource [...]>
        [...]
        <connection-factory driver="h2" url="jdbc:h2:tcp://localhost:1701" transaction-isolation="SERIALIZABLE" new-connection-sql="SELECT 1" username="sa" password="<your-password>">
            <connection-properties>
                <property name="aProperty" value="aValue"/>
                <property name="anotherProperty" value="anotherValue"/>
            </connection-properties>
        </connection-factory>
    </datasource>
    [...]
</subsystem>
```

```
---
[standalone@localhost:9990  /] /subsystem=datasources-agroal/datasource=sample:read-resource
{
    "outcome" => "success",
    "result" => {
        "connection-factory" => {
            "driver" => "h2",
            "url" => "jdbc:h2:tcp://localhost:1701",
            "transaction-isolation" => "SERIALIZABLE",
            "new-connection-sql" => "SELECT 1",
            "username" => "sa",
            "password" => "sa",
            "connection-properties" => {
                "aProperty" => "aValue",
                "anotherProperty" => "anotherValue"
            }
        }
        [...]
    }
}
---
```

The main attributes of the *connection-pool* definition are the ones that control it’s size. While the *initial size* attribute is only taken into account while bootstrapping the pool, *min size* and *max size* are always enforced and can be changed at any time without requiring a reload of the server.

Another important attribute of the *connection-pool* is the *blocking timeout* that defines the maximum amount of time a thread will wait for a connection. If that time elapses and still no connection is available an exception is thrown. Keep in mind that the default value is *0*, meaning that a thread will wait forever for a connection to become available. Changing this setting does not require a reload of the server.

The *connection pool* provides other convenient features like background validation of connections on the pool, removal of idle connections from the pool and detection of connections held for too long by one thread. All these features are disabled by default and can be enabled by specifying an interval of time on the corresponding attribute.

|  | There is a set of flush operations that perform many of these features on-demand. These are *flush-all* to close all connections immediately, *flush-graceful* to close all connections under normal operation, *flush-invalid* to remove any invalid connections from the pool and *flush-idle* to remove any connections not being used. |
| --- | --- |

```xml
<subsystem xmlns="urn:jboss:domain:datasources-agroal:2.0">
     <datasource [...]>
        [...]
        <connection-pool max-size="30" min-size="10" initial-size="20" blocking-timeout="1000" background-validation="6000" leak-detection="5000" idle-removal="5"/>
    </datasource>
    [...]
</subsystem>
```

```
---
[standalone@localhost:9990  /] /subsystem=datasources-agroal/datasource=sample:read-resource
{
    "outcome" => "success",
    "result" => {
        "connection-pool" => {
            "max-size" => 30,
            "min-size" => 10,
            "initial-size" => 20,
            "blocking-timeout" => 1000,
            "background-validation" => 6000,
            "leak-detection" => 5000,
            "idle-removal" => 5
        }
        [...]
    }
}
---
```

All datasources in Agroal have a name that’s used to locate them in the WildFly runtime model and are bound to a JNDI name.

The attribute *statistics-enabled* allow the collection of metrics regarding the pool that can be queried in the runtime model

|  | There is also a *reset-statistics* operation provided. |
| --- | --- |

```xml
<subsystem xmlns="urn:jboss:domain:agroal:1.0">
    <xa-datasource name="sample-xa" jndi-name="java:jboss/datasources/ExampleXADS" statistics-enabled="true">
        [...]
    </xa-datasource>
    [...]
</subsystem>
```

```
---
[standalone@localhost:9990  /] /subsystem=datasources-agroal/datasource=sample-xa:read-resource
{
    "outcome" => "success",
    "result" => {
        "jndi-name" => "java:jboss/datasources/ExampleXADS",
        "statistics-enabled" => true
        [...]
    }
}
---
```

The available statistics include the number of created / destroyed connections and the number of connections in use / available in the pool. There are also statistics for the time it takes to create a connection and for how long have threads been blocked waiting for a connection.

```
[standalone@localhost:9990  /] /subsystem=datasources-agroal/datasource=sample:read-resource(include-runtime)
{
    "outcome" => "success",
    "result" => {
        "statistics" => {
            "acquire-count" => 10L,
            "active-count" => 3L,
            "available-count" => 17L,
            "awaiting-count" => 0L,
            "creation-count" => 20L,
            "destroy-count" => 0L,
            "flush-count" => 0L,
            "invalid-count" => 0L,
            "leak-detection-count" => 0L,
            "max-used-count" => 20L,
            "reap-count" => 0L,
            "blocking-time-average-ms" => 0L,
            "blocking-time-max-ms" => 0L,
            "blocking-time-total-ms" => 0L,
            "creation-time-average-ms" => 96L,
            "creation-time-max-ms" => 815L,
            "creation-time-total-ms" => 964L
        }
        [...]
    }
}
```

In addition to all the common attributes, a *datasource* definition may disable the Jakarta Transactions integration.

Deferred enlistment is not supported, meaning that if Jakarta Transactions is enabled a connection must always be obtained within the scope of a transaction. The connection will always be enlisted with that transaction (lazy enlistment is not supported).

|  | The *connectable* attribute allows a non-XA datasource to take part in an XA transaction ('Last Resource Commit Optimization (LRCO)' / 'Commit Markable Resource') |
| --- | --- |

```xml
<subsystem xmlns="urn:jboss:domain:datasources-agroal:2.0">
    <datasource name="sample" jndi-name="java:jboss/datasources/ExampleDS" jta="false" connectable="false" statistics-enabled="true">
        [...]
    </datasource>
    [...]
</subsystem>
```

```
---
[standalone@localhost:9990  /] /subsystem=datasources-agroal/datasource=sample-xa:read-resource
{
    "outcome" => "success",
    "result" => {
        "connectable" => false,
        "jta" => false,
        [...]
    }
}
---
```

At the moment there are no attributes specific to a XADataSource definition.

The subsystem to define default datasources remains "datasources" at the moment.

> The overall server logging configuration is represented by the logging subsystem. It consists of four notable parts: `handler` configurations, `logger`, the `root logger` declarations (aka log categories) and logging profiles. Each logger does reference a handler (or set of handlers). Each handler declares the log format and output:

```xml
<subsystem xmlns="urn:jboss:domain:logging:3.0">
   <console-handler name="CONSOLE" autoflush="true">
       <level name="DEBUG"/>
       <formatter>
           <named-formatter name="COLOR-PATTERN"/>
       </formatter>
   </console-handler>
   <periodic-rotating-file-handler name="FILE" autoflush="true">
       <formatter>
           <named-formatter name="PATTERN"/>
       </formatter>
       <file relative-to="jboss.server.log.dir" path="server.log"/>
       <suffix value=".yyyy-MM-dd"/>
   </periodic-rotating-file-handler>
   <logger category="com.arjuna">
       <level name="WARN"/>
   </logger>
   [...]
   <root-logger>
       <level name="DEBUG"/>
       <handlers>
           <handler name="CONSOLE"/>
           <handler name="FILE"/>
       </handlers>
   </root-logger>
   <formatter name="PATTERN">
       <pattern-formatter pattern="%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n"/>
   </formatter>
   <formatter name="COLOR-PATTERN">
       <pattern-formatter pattern="%K{level}%d{HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n"/>
   </formatter>
</subsystem>
```

The root resource contains two notable attributes `add-logging-api-dependencies` and `use-deployment-logging-config`.

The `add-logging-api-dependencies` controls whether or not the container adds [implicit](https://docs.wildfly.org/27/Implicit_module_dependencies_for_deployments.html#src-557203_safe-id-SW1wbGljaXRtb2R1bGVkZXBlbmRlbmNpZXNmb3JkZXBsb3ltZW50cy1JbXBsaWNpdG1vZHVsZWRlcGVuZGVuY2llc2ZvcmRlcGxveW1lbnRzLVdoaWNoYXJldGhlaW1wbGljaXRtb2R1bGVkZXBlbmRlbmNpZXMlM0Y) logging API dependencies to your deployments. If set to `true`, the default, all the implicit logging API dependencies are added. If set to `false` the dependencies are not added to your deployments.

The `use-deployment-logging-config` controls whether or not your deployment is scanned for [per-deployment logging](#per-deployment-logging). If set to `true`, the default, [per-deployment logging](#per-deployment-logging) is enabled. Set to `false` to disable this feature.

Per-deployment logging allows you to add a logging configuration file to your deployment and have the logging for that deployment configured according to the configuration file. In an EAR the configuration should be in the `META-INF` directory. In a WAR or JAR deployment the configuration file can be in either the `META-INF` or `WEB-INF/classes` directories.

The following configuration files are allowed:

- logging.properties
- jboss-logging.properties

You can also disable this functionality by changing the `use-deployment-logging-config` attribute to `false`.

Logging profiles are like additional logging subsystems. Each logging profile constists of three of the four notable parts listed above: `handler` configurations, `logger` and the `root logger` declarations.

You can assign a logging profile to a deployment via the deployments manifest. Add a `Logging-Profile` entry to the `MANIFEST.MF` file with a value of the logging profile id. For example a logging profile defined on `/subsystem=logging/logging-profile=ejbs` the MANIFEST.MF would look like:

```
Manifest-Version: 1.0
Logging-Profile: ejbs
```

A logging profile can be assigned to any number of deployments. Using a logging profile also allows for runtime changes to the configuration. This is an advantage over the per-deployment logging configuration as the redeploy is not required for logging changes to take affect.

In a managed domain two types of log files do exist: Controller and server logs. The controller components govern the domain as whole. It’s their responsibility to start/stop server instances and execute managed operations throughout the domain. Server logs contain the logging information for a particular server instance. They are co-located with the host the server is running on.

For the sake of simplicity we look at the default setup for managed domain. In this case, both the domain controller components and the servers are located on the same host:

| Process | Log File |
| --- | --- |
| Host Controller | ./domain/log/host-controller.log |
| Process Controller | ./domain/log/process-controller.log |
| "Server One" | ./domain/servers/server-one/log/server.log |
| "Server Two" | ./domain/servers/server-two/log/server.log |
| "Server Three" | ./domain/servers/server-three/log/server.log |

The default log files for a standalone server can be found in the log subdirectory of the distribution:

| Process | Log File |
| --- | --- |
| Server | ./standalone/log/server.log |

Log files can be listed and viewed via management operations. The log files allowed to be viewed are intentionally limited to files that exist in the `jboss.server.log.dir` and are associated with a known file handler. Known file handler types include `file-handler`, `periodic-rotating-file-handler` and `size-rotating-file-handler`. The operations are valid in both standalone and domain modes.

The logging subsystem has a `log-file` resource off the subsystem root resource and off each `logging-profile` resource to list each log file.

```
[standalone@localhost:9990 /] /subsystem=logging:read-children-names(child-type=log-file)
{
    "outcome" => "success",
    "result" => [
        "server.log",
        "server.log.2014-02-12",
        "server.log.2014-02-13"
    ]
}
```

The `read-log-file` operation is available on each `log-file` resource. This operation has 4 optional parameters.

| Name | Description |
| --- | --- |
| encoding | the encoding the file should be read in |
| lines | the number of lines from the file. A value of -1 indicates all lines should be read. |
| skip | the number of lines to skip before reading. |
| tail | true to read from the end of the file up or false to read top down. |

```
[standalone@localhost:9990 /] /subsystem=logging/log-file=server.log:read-log-file
{
    "outcome" => "success",
    "result" => [
        "2014-02-14 14:16:48,781 INFO  [org.jboss.as.server.deployment.scanner] (MSC service thread 1-11) JBAS015012: Started FileSystemDeploymentService for directory /home/jperkins/servers/wildfly-8.0.0.Final/standalone/deployments",
        "2014-02-14 14:16:48,782 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-8) JBAS010400: Bound data source [java:jboss/myDs]",
        "2014-02-14 14:16:48,782 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-15) JBAS010400: Bound data source [java:jboss/datasources/ExampleDS]",
        "2014-02-14 14:16:48,786 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-9) JBAS015876: Starting deployment of \"simple-servlet.war\" (runtime-name: \"simple-servlet.war\")",
        "2014-02-14 14:16:48,978 INFO  [org.jboss.ws.common.management] (MSC service thread 1-10) JBWS022052: Starting JBoss Web Services - Stack CXF Server 4.2.3.Final",
        "2014-02-14 14:16:49,160 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-16) JBAS017534: Registered web context: /simple-servlet",
        "2014-02-14 14:16:49,189 INFO  [org.jboss.as.server] (Controller Boot Thread) JBAS018559: Deployed \"simple-servlet.war\" (runtime-name : \"simple-servlet.war\")",
        "2014-02-14 14:16:49,224 INFO  [org.jboss.as] (Controller Boot Thread) JBAS015961: Http management interface listening on http://127.0.0.1:9990/management",
        "2014-02-14 14:16:49,224 INFO  [org.jboss.as] (Controller Boot Thread) JBAS015951: Admin console listening on http://127.0.0.1:9990",
        "2014-02-14 14:16:49,225 INFO  [org.jboss.as] (Controller Boot Thread) JBAS015874: WildFly {wildflyVersion}.0.0.Final \"WildFly\" started in 1906ms - Started 258 of 312 services (90 services are lazy, passive or on-demand)"
    ]
}
```

You may have noticed that there is a `logging.properties` file in the configuration directory. This is logging configuration is used when the server boots up until the logging subsystem kicks in. If the logging subsystem is not included in your configuration, then this would act as the logging configuration for the entire server.

|  | The `logging.properties` file is overwritten at boot and with each change to the logging subsystem. Any changes made to the file are not persisted. Any changes made to the XML configuration or via management operations will be persisted to the `logging.properties` file and used on the next boot. |
| --- | --- |

Formatters are used to format a log message. A formatter can be assigned to a logging handler.

The logging subsystem includes 4 types of handlers:

A formatter used to format log messages in JSON.

```
/subsystem=logging/json-formatter=json:add(pretty-print=true, exception-output-type=formatted)
```

```
/subsystem=logging/json-formatter=logstash:add(exception-output-type=formatted, key-overrides=[timestamp="@timestamp"],
meta-data=[@version=1])
```

A formatter used to format log messages in plain text. The following table describes the format characters for the pattern formatter.

|  | ==Highlighted== symbols indicate the calculation of the caller is required which can be expensive to resolve. |
| --- | --- |

| Symbol | Description | Examples |
| --- | --- | --- |
| %c | The category of the logging event. A precision specifier can be used to alter the dot delimited category | ``` %c      org.jboss.example.Foo %c{1}   Foo %c{2}   example.Foo %c{.}   ...Foo %c{1.}  o.j.e.Foo %c{1~.} o.~.~.Foo ``` |
| ==%C== | The class of the code calling the log method. A precision specifier can be used to alter the dot delimited class name. | ``` %C      org.jboss.example.Foo %C{1}   Foo %C{2}   example.Foo %C{.}   ...Foo %C{1.}  o.j.e.Foo %C{1~.} o.~.~.Foo ``` |
| %d | The timestamp the log message. Any valid [`SimpleDateFormat`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/SimpleDateFormat.html) pattern. The default is `yyyy-MM-dd HH:mm:ss,SSS`. | ``` %d{HH:mm:ss,SSS} %d{yyyy-MM-dd'T'HH:mm:ss.SSSXXX} ``` |
| ==%D== | The name of the module the log message came from. A precision specifier can be used to alter the dot delimited module name. | ``` %D      org.jboss.example %D{1}   example %D{2}   jboss.example %D{.}   ..example %D{1.}  o.j.example %D{1~.} o.~.example ``` |
| %e | The exception stack trace. Accepts an argument to indicate how many levels of suppressed messages to print. | \| `%e` \| Prints the full stack trace. \| \| --- \| --- \| \| `%e{0}` \| Prints the stack trace ignoring any suppressed messages. \| \| `%e{1}` \| Prints the stack trace with a maximum of one suppressed message. \| |
| ==%F== | The name of the file the class that logged the message. |  |
| %h | The short host name. This will be the first portion of the qualified host name. | ``` %h     localhost ``` |
| %H | The qualified host name. A precision specifier can be used to alter the dot delimited host name. | ``` %H    developer.jboss.org %H{1} developer ``` |
| %i | The process id. |  |
| %k | The resource bundle key. |  |
| %K | If colored output is supported defines the colors to map to the log message. | \| `%K{level}` \| The level determines the color of the output. \| \| --- \| --- \| \| `%K{red}` \| All messages will be colored red. \| |
| ==%l== | The location information. This includes the callers class name, method name, file name and line number. | ``` %l    org.jboss.example.Foo.bar(Foo.java:33) ``` |
| ==%L== | The line number of the caller. |  |
| %m | The formatted message including any stack traces. |  |
| ==%M== | The callers method name. |  |
| %n | A platform independent line separator. |  |
| %N | The name of the process. |  |
| %p | The level of the logged message. |  |
| %P | The localized level of the logged message. |  |
| %r | The relative number of milliseconds since the given base time from the log message. |  |
| %s | The simple formatted message. This will not include the stack trace if a cause was logged. |  |
| %t | The name of the callers thread. |  |
| ==%v== | The version of the module. A precision specifier can be used to alter the dot delimited module version. |  |
| %x | The nested diagnostic context entries. A precision specifier can be used to specify the number of entries to print. | ``` %x      value1.value2.value3 %x{1}   value3 %x{2}   value2.value3 ``` |
| %X | The mapped diagnostic context entry. The entry must be followed by the key for the MDC entry. | `%X{key}` |
| %z | Allows the timezone to be overridden when formatting the [timestamp](#timestamp). This must precede the [timestamp](#timestamp). | `%z{GMT}%d{yyyy-MM-dd’T’HH:mm:ssSSSXXX}` |
| %# | Allows a system property to be appended to the log message. | `%#{jboss.server.name}` |
| %$ | Allows a system property to be appended to the log message. | `%${jboss.server.name}` |
| %% | Escapes the `%` symbol. |  |

You can also modify the format by placing the optional format modifier between the percent sign and the symbol.

| Modifier | Left Justify | Min Width | Max Width | Example |
| --- | --- | --- | --- | --- |
| \[%20c\] | false | 20 |  | ``` [  org.jboss.example] ``` |
| \[%-20c\] | true | 20 |  | ``` [org.jboss.example  ] ``` |
| \[%.10c\] |  |  | 10 | ``` [org.jboss] ``` |
| \[%20.30c\] | false | 20 | 30 | ``` [  org.jboss.example] ``` |
| \[%-20.30c\] | true | 20 | 30 | ``` [org.jboss.example  ] ``` |

```
/subsystem=logging/pattern-formatter=DEFAULT:add(pattern="%d{HH:mm:ssSSSXXX} %-5p [%c] (%t) %10.10#{jboss.node.name} %s%e%n")
```

```
/subsystem=logging/pattern-formatter=DEFAULT:add(color-map="info:cyan,warn:brightyellow,error:brightred,debug:magenta", pattern="%K{level}%d{yyyy-MM-dd'T'HH:mm:ssSSSXXX} %-5p [%c] (%t) %s%e%n")
```

A formatter used to format log messages in XML.

```
/subsystem=logging/xml-formatter=xml:add(pretty-print=true, exception-output-type=detailed-and-formatted)
```

```
/subsystem=logging/xml-formatter=xml:add(pretty-print=true, print-namespace=true, namespace-uri="urn:custom:1.0", key-overrides={message=msg, record=logRecord, timestamp=date}, print-details=true)
```

A custom formatter to be used with handlers. Note that most log records are formatted in the printf format. Formatters may require invocation of the `org.jboss.logmanager.ExtLogRecord#getFormattedMessage()` for the message to be properly formatted.

```
/subsystem=logging/custom-formatter=custom:add(class=org.jboss.example.CustomFormatter, module=org.jboss.example, properties={prettyPrint=true,printDetails=true,bufferSize=1024})
```

Handlers define how log messages are recorded. If a message is said to be {oracle-javadocs}/java.logging/java/util/logging/Logger.html#isLoggable-java.util.logging.Level-\[loggable\] by a [logger](#Logging_Loggers) the message is then processed by the log handler.

The following are the available handlers for WildFly Full;

An `async-handler` is a handler that asynchronously writes log messages to it’s child handlers. This type of handler is generally used to wrap other handlers that take a substantial time to write messages.

A `console-handler` is a handler that writes log messages to the console. Generally this writes to `stdout`, but can be set to write to `stderr`.

A `custom-handler` allows you to define any [handler](https://docs.oracle.com/en/java/javase/11/docs/api/java.logging/java/util/logging/Handler.html) as a handler that can be assigned to a logger or a [`async-handler`](#async-handler).

A `file-handler` is a handler that writes log messages to the specified file.

A `periodic-rotating-file-handler` is a handler that writes log messages to the specified file. The file rotates on the date pattern specified in the `suffix` attribute. The suffix must be a valid pattern recognized by the [`java.text.SimpleDateFormat`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/SimpleDateFormat.html) and must not rotate on seconds or milliseconds.

|  | The rotate happens before the next message is written by the handler. |
| --- | --- |

A `periodic-size-rotating-file-handler` is a handler that writes log messages to the specified file. The file rotates on the date pattern specified in the `suffix` attribute or the `rotate-size` attribute. The suffix must be a valid pattern recognized by the [`java.text.SimpleDateFormat`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/SimpleDateFormat.html) and must not rotate on seconds or milliseconds.

The `max-backup-index` works differently on this handler than the [`size-rotating-file-handler`](#size-rotating-file-handler). The date suffix of the file to be rotated must be the same as the current expected suffix. For example with a suffix pattern of `yyyy-MM` and a `rotate-size` of `10m` the file will be rotated with the current month each time the 10Mb size is reached.

|  | The rotate happens before the next message is written by the handler. |
| --- | --- |

A `size-rotating-file-handler` is a handler that writes log messages to the specified file. The file rotates when the file size is greater than the `rotate-size` attribute. The rotated file will be kept and the index appended to the name moving previously rotated file indexes up by 1 until the `max-backup-index` is reached. Once the `max-backup-index` is reached, the indexed files will be overwritten.

|  | The rotate happens before the next message is written by the handler. |
| --- | --- |

A `socket-handler` is a handler which sends messages over a socket. This can be a TCP or UDP socket and must be defined in a [socket binding group](#socket-binding-groups) under the `local-destination-outbound-socket-binding` or `remote-destination-outbound-socket-binding` resource.

During the boot logging messages will be queued until the socket binding is configured and the logging subsystem is added. This is important to note because setting the level of the handler to `DEBUG` or `TRACE` could result in large memory consumption during boot.

A server booted in `--admin-only` mode will discard messages rather than send them over a socket.

```
# Add the socket binding
/socket-binding-group=standard-sockets/remote-destination-outbound-socket-binding=log-server:add(host=localhost, port=4560)
# Add a json-formatter
/subsystem=logging/json-formatter=json:add
# Add the socket handler
/subsystem=logging/socket-handler=log-server-handler:add(named-formatter=json, level=INFO, outbound-socket-binding-ref=log-server)
# Add the handler to the root logger
/subsystem=logging/root-logger=ROOT:add-handler(name=log-server-handler)
```

```
/subsystem=logging/socket-handler=log-server-handler:add(named-formatter=json, level=INFO, outbound-socket-binding-ref=log-server, protocol=UDP)
```

```
# Add the socket binding
/socket-binding-group=standard-sockets/remote-destination-outbound-socket-binding=log-server:add(host=localhost, port=4560)

# Add the Elytron key store
/subsystem=elytron/key-store=log-server-ks:add(path=/path/to/keystore.jks, type=JKS, credential-reference={clear-text=mypassword})
# Add the Elytron trust manager
/subsystem=elytron/trust-manager=log-server-tm:add(key-store=log-server-ks)
# Add the client SSL context
/subsystem=elytron/client-ssl-context=log-server-context:add(trust-manager=log-server-tm, protocols=["TLSv1.2"])

# Add a json-formatter
/subsystem=logging/json-formatter=json:add
# Add the socket handler
/subsystem=logging/socket-handler=log-server-handler:add(named-formatter=json, level=INFO, outbound-socket-binding-ref=log-server, protocol=SSL_TCP, ssl-context=log-server-context)
# Add the handler to the root logger
/subsystem=logging/root-logger=ROOT:add-handler(name=log-server-handler)
```

|  | Wrapping a `socket-handler` in a [`async-handler`](#async-handler) may improve performance. |
| --- | --- |

A `syslog-handler` is a handler that writes to a syslog server via UDP. The handler support [RFC3164](http://www.ietf.org/rfc/rfc3164.txt) or [RFC5424](http://www.ietf.org/rfc/rfc5424.txt) formats.

The syslog-handler is missing some configuration properties that may be useful in some scenarios like setting a formatter. Use the `org.jboss.logmanager.handlers.SyslogHandler` in module `org.jboss.logmanager` as a [custom-handler](#custom-handler) to exploit these benefits. Additional attributes will be added at some point so this will no longer be necessary.

```
/subsystem=logging/logger=com.your.category:add
```

To change a handlers log level:

```
/subsystem=logging/console-handler=CONSOLE:write-attribute(name=level,value=DEBUG)
```

Changing the level on a log category is the same:

```
/subsystem=logging/logger=com.your.category:write-attribute(name=level,value=ALL)
```

1. Create a file handler. There are 3 different types of file handlers to choose from; `file-handler`, `periodic-rotating-file-handler` and `size-rotating-file-handler`. In this example we’ll just use a simple `file-handler`.
	```
	/subsystem=logging/file-handler=fh:add(level=INFO, file={"relative-to"=>"jboss.server.log.dir", "path"=>"fh.log"}, append=false, autoflush=true)
	```
2. Now create the log category.
	```
	/subsystem=logging/logger=org.your.company:add(use-parent-handlers=false,handlers=["fh"])
	```

If you want to use your own log4j2 implementation, such as log4j-core, then you need to do the following two steps.

1. Disable the adding of the logging dependencies to all your deployments with the [add-logging-api-dependencies](#add-logging-api-dependencies) attribute **OR** exclude the `org.apache.logging.log4j.api` in a [jboss-deployment-structure.xml](https://docs.wildfly.org/27/Developer_Guide.html#jboss-deployment-structure-file).
2. Then you would need to include the log4j-api and a log4j2 implementation library in your deployment.

|  | This only works for logging in your deployment. Server logs will continue to use the logging subsystem configuration. |
| --- | --- |

WIP

|  | This is still a work in progress. Please feel free to edit any mistakes you find |
| --- | --- |

Loggers are used to log messages. A logger is defined by a category generally consisting of a package name or a class name.

A logger is the first step to determining if a messages should be logged or not. If a logger is defined with a level, the level of the message must be greater than the level defined on the logger. The filter is then checked next and the rules of the filter will determine whether or not the messages is said to be loggable.

A logger resource uses the path `subsystem=logging/logger=$category` where `$category` is the of the logger. For example to a logger named org.wildfly.example would have a resource path of `subsystem=logging/logger=org.wildfly.example`.

A logger as 4 writeable attributes;

|  | You may notice that the `category` and `filter` attributes are missing. While `filter` is writable it may be deprecated and removed in the future. Both attributes are still on the resource for legacy reasons. |
| --- | --- |

[filter-spec](#filter-spec)

The `filter-spec` attribute is an expression based string to define filters for the logger.

|  | Filters on loggers are not inherited. |
| --- | --- |

[handlers](#handlers-2)

The `handlers` attribute is a list of handler names that should be attached to the logger. If the [use-parent-handlers](#use-parent-handlers) attribute is set to `true` and the log messages is determined to be loggable, parent loggers will continue to be processed.

[level](#level)

The `level` attribute allows the minimum level to allow messages to be logged at for the logger.

[use-parent-handlers](#use-parent-handlers)

The `use-parent-handlers` attribute is a boolean attribute to determine whether or not parent loggers should also process the log message.

The `root-logger` is similar to a [#Logger Resource](#logger-resource) only it has no category and it’s name is must be `ROOT`.

A logger hierarchy is defined by it’s category. The category is a `.` (dot) delimited string generally consisting of the package name or a class name. For example the logger `org.wildfly` is the parent logger of `org.wildfly.example`.

Filters are used to add fine grained control over a log message. A filter can be assigned to a logger or log handler. See the [Filter](https://docs.oracle.com/en/java/javase/11/docs/api/java.logging/java/util/logging/Filter.html) documentation for details on filters.

The filter resource allows a custom filter to be used. The custom filter must reside in a module and implement the [Filter](https://docs.oracle.com/en/java/javase/11/docs/api/java.logging/java/util/logging/Filter.html) interface.

It’s generally suggested to add filters to a handler. By default loggers do no inherit filters. This means if a filter is placed on a logger named `org.jboss.as.logging` is only checked if the logger name is equal to `org.jboss.as.logging`.

```
/subsystem=logging/filter=myFilter:add(class=org.jboss.example.MyFilter, module=org.jboss.example, properties={matches="true"}, constructor-properties={pattern="*.WFLYLOG.*"))
```

```
/subsystem=logging/console-handler=CONSOLE:write-attribute(name=filter-spec, value=not(myFilter))
```

| Filter Type | Expression | Description | Parameter(s) | Examples |
| --- | --- | --- | --- | --- |
| accept | accept | Accepts all log messages. | None | accept |
| deny | deny | Denies all log messages. | None | deny |
| not | not(filterExpression) | Accepts a filter as an argument and inverts the returned value. | The expression takes a single filter for it’s argument. | not(match("JBAS")) |
| all | all(filterExpressions) | A filter consisting of several filters in a chain. If any filter find the log message to be unloggable, the message will not be logged and subsequent filters will not be checked. | The expression takes a comma delimited list of filters for it’s argument. | all(match("JBAS"), match("WELD")) |
| any | any(filterExpressions) | A filter consisting of several filters in a chain. If any filter fins the log message to be loggable, the message will be logged and the subsequent filters will not be checked. | The expression takes a comma delimited list of filters for it’s argument. | any(match("JBAS"), match("WELD")) |
| levelChange | levelChange(level) | A filter which modifies the log record with a new level. | The expression takes a single string based level for it’s argument. | levelChange(WARN) |
| levels | levels(levels) | A filter which includes log messages with a level that is listed in the list of levels. | The expression takes a comma delimited list of string based levels for it’s argument. | levels(DEBUG, INFO, WARN, ERROR) |
| levelRange | levelRange(\[minLevel,maxLevel\]) | A filter which logs records that are within the level range. | The filter expression uses a "\[" to indicate a minimum inclusive level and a "\]" to indicate a maximum inclusive level. Otherwise use "(" or ")" respectively indicate exclusive. The first argument for the expression is the minimum level allowed, the second argument is the maximum level allowed. | minimum level must be less than ERROR and the maximum level must be greater than DEBUGlevelRange(ERROR, DEBUG) minimum level must be less than or equal to ERROR and the maximum level must be greater than DEBUGlevelRange\[ERROR, DEBUG) minimum level must be less than or equal to ERROR and the maximum level must be greater or equal to INFOlevelRange\[ERROR, INFO\] |
| match | match("pattern") | A regular-expression based filter. The raw unformatted message is used against the pattern. | The expression takes a regular expression for it’s argument. match("JBAS\\d+") |  |
| substitute | substitute("pattern", "replacement value") | A filter which replaces the first match to the pattern with the replacement value. | The first argument for the expression is the pattern the second argument is the replacement text. | substitute("JBAS", "EAP") |
| substituteAll | substituteAll("pattern", "replacement value") | A filter which replaces all matches of the pattern with the replacement value. | The first argument for the expression is the pattern the second argument is the replacement text. | substituteAll("JBAS", "EAP") |
| *filterName* | myCustomFilter | A custom filter which is defined on a `filter` resource. | None | myCustomFilter   any(myFilter1, myFilter2, myFilter3) |

This page lists the options that are available for configuring the EJB subsystem.

A complete example of the config is shown below, with a full explanation of each

```xml
<subsystem xmlns="urn:jboss:domain:ejb3:10.0">
  <session-bean>
    <stateless>
      <bean-instance-pool-ref pool-name="slsb-strict-max-pool"/>
    </stateless>
    <stateful default-session-timeout="600000" default-access-timeout="5000" cache-ref="distributable" passivation-disabled-cache-ref="simple"/>
    <singleton default-access-timeout="5000"/>
  </session-bean>
  <mdb>
    <resource-adapter-ref resource-adapter-name="hornetq-ra"/>
    <bean-instance-pool-ref pool-name="mdb-strict-max-pool"/>
  </mdb>
  <entity-bean>
    <bean-instance-pool-ref pool-name="entity-strict-max-pool"/>
  </entity-bean>
    <pools>
    <bean-instance-pools>
      <strict-max-pool name="slsb-strict-max-pool" max-pool-size="20" instance-acquisition-timeout="5" instance-acquisition-timeout-unit="MINUTES"/>
      <strict-max-pool name="mdb-strict-max-pool" max-pool-size="20" instance-acquisition-timeout="5" instance-acquisition-timeout-unit="MINUTES"/>
      <strict-max-pool name="entity-strict-max-pool" max-pool-size="100" instance-acquisition-timeout="5" instance-acquisition-timeout-unit="MINUTES"/>
    </bean-instance-pools>
  </pools>
  <caches>
    <simple-cache name="simple"/>
    <distributable-cache name="distributable" bean-management="default"/>
  </caches>
  <async thread-pool-name="default"/>
  <timer-service thread-pool-name="default" default-data-store="default-file-store">
    <data-stores>
      <file-data-store name="default-file-store" path="timer-service-data" relative-to="jboss.server.data.dir"/>
    </data-stores>
  </timer-service>
  <remote connectors="remoting-connector" thread-pool-name="default">
    <profiles>
        <profile name="profile" exclude-local-receiver="false" local-receiver-pass-by-value="false">
          <remoting-ejb-receiver name="receiver" outbound-connection-ref="remote-ejb-connection"/>
          <remote-http-connection name="connection" uri="http://localhost:8180/wildfly-services"/>
          <static-ejb-discovery>
            <module uri="http://localhost:8180/wildfly-services" module-name="foo" app-name="bar" distinct-name="baz"/>
          </static-ejb-discovery>
        </profile>
    </profiles>
  </remote>
  <thread-pools>
    <thread-pool name="default">
      <max-threads count="10"/>
      <core-threads count="10"/>
      <keepalive-time time="60" unit="seconds"/>
    </thread-pool>
  </thread-pools>
  <iiop enable-by-default="false" use-qualified-name="false"/>
  <in-vm-remote-interface-invocation pass-by-value="false"/> <!-- Warning see notes below about possible issues -->
</subsystem>
```

This element is used to configure the instance pool that is used by default for stateless session beans. If it is not present stateless session beans are not pooled, but are instead created on demand for every invocation. The instance pool can be overridden on a per deployment or per bean level using `jboss-ejb3.xml` or the `org.jboss.ejb3.annotation.Pool` annotation. The instance pools themselves are configured in the `<pools>` element.

This element is used to configure Stateful Session Beans.

- `default-session-timeout` This optional attribute specifies the default amount of time in milliseconds a stateful session bean can remain idle before it is eligible for removal by the container. It can be overridden via `ejb-jar.xml` deployment descriptor or via `jakarta.ejb.StatefulTimeout` annotation.
- `default-access-timeout` This attribute specifies the default time concurrent invocations on the same bean instance will wait to acquire the instance lock. It can be overridden via the deployment descriptor or via the `jakarta.ejb.AccessTimeout` annotation.
- `cache-ref` This attribute is used to set the default cache for beans which require a passivating cache. It can be overridden by `jboss-ejb3.xml`, or via the `org.jboss.ejb3.annotation.Cache` annotation.
- `non-passivating-cache-ref` This attribute is used to set the default cache for beans which require a non-passivating cache.

This element is used to configure Singleton Session Beans.

- `default-access-timeout` This attribute specifies the default time concurrent invocations will wait to acquire the instance lock. It can be overridden via the deployment descriptor or via the `jakarta.ejb.AccessTimeout` annotation.

This element sets the default resource adaptor for Message Driven Beans.

This element is used to configure the instance pool that is used by default for Message Driven Beans. If it is not present they are not pooled, but are instead created on demand for every invocation. The instance pool can be overridden on a per deployment or per bean level using `jboss-ejb3.xml` or the `org.jboss.ejb3.annotation.Pool` annotation. The instance pools themselves are configured in the `<pools>` element.

This element is used to configure the behavior for EJB2 EntityBeans.

This element is used to configure the instance pool that is used by default for Entity Beans. If it is not present they are not pooled, but are instead created on demand for every invocation. The instance pool can be overridden on a per deployment or per bean level using `jboss-ejb3.xml` or the `org.jboss.ejb3.annotation.Pool` annotation. The instance pools themselves are configured in the `<pools>` element.

This element is used to configure pools used by stateless session, message driven beans and entity beans.

Each pool is configured using `strict-max-pool` element.

- `name` Name of the pool.
- `max-pool-size` Configured maximum number of bean instances that the pool can hold at a given point in time.
- `instance-acquisition-timeout` The maximum amount of time to wait for a bean instance to be available from the pool.
- `instance-acquisition-timeout-unit` The instance acquisition timeout unit

This element is used to define named cache factories to support the persistence of SFSB session states. Cache factories may be passivating (an in-memory cache with the ability to passivate to persistant store the session states of beans not recently used and then activate them when needed) or non-passivating (an in-memory cache only). Default values for passivating and non-passivating caches are specified in the <stateful> element mentioned above. A SFSB may override the named cache used to store its session states via the @Cache annotation (in its class definition) or via a corresponding deployment descriptor.

This element defines a non-passivating (in-memory only) cache factory for storing session states of a SFSB.

This element defines a passivating cache factory (in-memory plus passivation to persistent store) for storing session states of a SFSB. A passivating cache factory relies on a bean-management provider to configure the passivation mechanism and the persistent store that it uses.

- `bean-management` This attribute specifies the bean-management provider to be used to support passivation of cache entries. The bean-management provider is defined and configured in the distributable-ejb subsystem (see the [High Availability Guide](https://docs.wildfly.org/27/High_Availability_Guide.html)). If the attribute is non-defined, the default bean management provider defined in the distributable-ejb subsystem is used.

This element enables async EJB invocations. It is also used to specify the thread pool that these invocations will use.

This element enables the EJB timer service. It is also used to specify the thread pool that these invocations will use.

This is used to configure the directory that persistent timer information is saved to.

This element is used to enable remote EJB invocations. In other words, it allows a remote EJB client application to make invocations on Jakarta Enterprise beans deployed on the server.

It specifies the following attributes:

- `connectors` specifies a space-separated list of remoting connectors to use (as defined in the remoting subsystem configuration) for accepting invocations.
- `thread-pool` specifies a thread pool to use for processing incoming remote invocations

A remote profile specifies a configuration of remote invocations that can be referenced by many deployments. EJBs that are meant to be invoked can be discovered in either a static or a dynamic way.

Static discovery decides which remote node to connect to based on the information provided by the administrator.

Dynamic discovery is responsible for monitoring the available EJBs on all the nodes to which connections are configured and decides which remote node to connect to based on the gathered data.

- `name` the name of the profile
- `exclude-local-receiver` If set, no local receiver is used in this profile
- `local-receiver-pass-by-value` If set, local receiver will pass ejb beans by value

Static ejb discovery allows the administrator to explicitly specify on which remote nodes given EJBs are located. The `module` tag is used to define it:

- `module-name` the name of EJB module
- `app-name` the name of EJB app
- `distinct-name` the distinct name EJB
- `uri` the address on which given EJB is located

The `remoting-ejb-receiver` tag is used to define dynamic discovery based on the remoting protocol:

- `name` name of the remote connection
- `outbound-connection-ref` reference to outbound connection defined in the remoting subsystem
- `connection-timeout` the timeout of the connection

The `remote-http-connection` tag is used to define dynamic discovery based on HTTP protocol:

- `name` name of the HTTP connection
- `uri` URI of the connection

This is used to configure the thread pools used by async, timer and remote invocations.

- `max-threads` specifies the maximum number of threads in the thread pool. It is a required attribute and defaults to `10`.
- `core-threads` specifies the number of core threads in the thread pool. It is an optional attribute and defaults to `max-threads` value.
- `keepalive-time` specifies the amount of time that non-core threads can stay idle before they become eligible for removal. It is an optional attribute and defaults to `60` seconds.

This is used to enable IIOP (i.e. CORBA) invocation of EJB’s. If this element is present then the JacORB subsystem must also be installed. It supports the following two attributes:

- `enable-by-default` If this is true then all EJB’s with EJB2.x home interfaces are exposed via IIOP, otherwise they must be explicitly enabled via `jboss-ejb3.xml`.
- `use-qualified-name` If this is true then EJB’s are bound to the corba naming context with a binding name that contains the application and modules name of the deployment (e.g. myear/myejbjar/MyBean), if this is false the default binding name is simply the bean name.

By default remote interface invocations use pass by value, as required by the EJB spec. This element can use used to enable pass by reference, which can give you a performance boost. Note WildFly will do a shallow check to see if the caller and the EJB have access to the same class definitions, which means if you are passing something such as a List<MyObject>, WildFly only checks the List to see if it is the same class definition on the call & EJB side. If the top level class definition is the same, JBoss will make the call using pass by reference, which means that if MyObject or any objects beneath it are loaded from different classloaders, you would get a ClassCastException. If the top level class definitions are loaded from different classloaders, JBoss will use pass by value. JBoss cannot do a deep check of all of the classes to ensure no ClassCastExceptions will occur because doing a deep check would eliminate any performance boost you would have received by using call by reference. It is recommended that you configure pass by reference only on callers that you are sure will use the same class definitions and not globally. This can be done via a configuration in the jboss-ejb-client.xml as shown below.

To configure a caller/client use pass by reference, you configure your top level deployment with a META-INF/jboss-ejb-client.xml containing:

```xml
<jboss-ejb-client xmlns="urn:jboss:ejb-client:1.0">
    <client-context>
        <ejb-receivers local-receiver-pass-by-value="false"/>
    </client-context>
</jboss-ejb-client>
```

This element configures a number of server-side interceptors which can be configured without changing the deployments.

Each interceptor is configured in *<interceptor>* tag which contains the following fields:

- `module` - the module in which the interceptor is defined
- `class` - the class which implements the interceptor

In order to use server interceptors you have to create a module that implements them and place it into *${WILDFLY\_HOME}/modules* directory.

Interceptor implementations are POJO classes which use *jakarta.interceptor.AroundInvoke* and *jakarta.interceptor.AroundTimeout* to mark interceptor methods.

Sample configuration:

```xml
<server-interceptors>
        <interceptor module="org.foo:FooInterceptor:1.0" class="org.foo.FooInterceptor"/>
</server-interceptors>
```

Sample interceptor implementation:

```java
package org.foo;

import jakarta.annotation.PostConstruct;
import jakarta.interceptor.AroundInvoke;
import jakarta.interceptor.InvocationContext;

public class FooInterceptor {

    @AroundInvoke
    public Object bar(final InvocationContext invocationContext) throws Exception {
        return invocationContext.proceed();
    }
}
```

This element configures a number of client-side interceptors which can be configured without changing the deployments.

Each interceptor is configured in *<interceptor>* tag which contains the following fields:

- `module` - the module in which the interceptor is defined
- `class` - the class which implements the interceptor

In order to use server interceptors you have to create a module that implements them and place it into *${WILDFLY\_HOME}/modules* directory.

Interceptor implementations must implement *org.jboss.ejb.client.EJBClientInterceptor* interface.

Sample configuration:

```xml
<client-interceptors>
        <interceptor module="org.foo:FooInterceptor:1.0" class="org.foo.FooInterceptor"/>
</client-interceptors>
```

Sample interceptor implementation:

```java
package org.foo;

import org.jboss.ejb.client.EJBClientInterceptor;
import org.jboss.ejb.client.EJBClientInvocationContext;

public class FooInterceptor implements EJBClientInterceptor {

    @Override
    public void handleInvocation(EJBClientInvocationContext context) throws Exception {
        context.sendRequest();
    }

    @Override
    public Object handleInvocationResult(EJBClientInvocationContext context) throws Exception {
        return context.getResult();
    }
}
```

|  | References in this document to Enterprise JavaBeans(EJB) refer to the Jakarta Enterprise Beans unless otherwise noted. |
| --- | --- |

There are two main parts to the undertow subsystem, which are server and Servlet container configuration, as well as some ancillary items. Advanced topics like load balancing and failover are covered on the "High Availability Guide". The default configuration does is suitable for most use cases and provides reasonable performance settings.

**Required extension:**

```xml
<extension module="org.wildfly.extension.undertow" />
```

**Basic subsystem configuration example:**

```xml
<subsystem xmlns="urn:jboss:domain:undertow:13.0">
        <buffer-cache name="default" buffer-size="1024" buffers-per-region="1024" max-regions="10"/>
        <server name="default-server">
            <http-listener name="default" socket-binding="http" />
            <host name="default-host" alias="localhost">
                <location name="/" handler="welcome-content" />
            </host>
        </server>
        <servlet-container name="default" default-buffer-cache="default" stack-trace-on-error="local-only" >
            <jsp-config/>
            <persistent-sessions/>
        </servlet-container>
        <handlers>
            <file name="welcome-content" path="${jboss.home.dir}/welcome-content" directory-listing="true"/>
        </handlers>
    </subsystem>
```

| Attribute | Description |
| --- | --- |
| default-server | the default server to use for deployments |
| default-virtual-host | the default virtual host to use for deployments |
| default-servlet-container | the default servlet container to use for deployments |
| instance-id | the id of Undertow. Defaults to "${jboss.node.name}" if undefined |
| obfuscate-session-route | set this to `"true"` to indicate the `instance-id` should be obfuscated in routing. This prevents `instance-id` from being sent across HTTP connections when serving remote requests with the HTTP invoker. |
| default-security-domain | the default security domain used by web deployments |
| statistics-enabled | set this to true to enable statistics gathering for Undertow subsystem |

When setting [`obfuscate-session-route`](#bookmark-obfuscate-session-route) to `"true"`, the server’s [`name`](#bookmark-server-name) is used as a salt in the hashing algorithm that obfuscates the value of `instance-id`. For that reason, it is strongly advised that the value of the server be changed from `"default-server"` to something else, or else it would be easy to reverse engineer the obfuscated route to its original value, using `"default-server"` bytes as the salt.

**Dependencies on other subsystems:**

IO Subsystem

The buffer cache is used for caching content, such as static files. Multiple buffer caches can be configured, which allows for separate servers to use different sized caches.

Buffers are allocated in regions, and are of a fixed size. If you are caching many small files then using a smaller buffer size will be better.

The total amount of space used can be calculated by multiplying the buffer size by the number of buffers per region by the maximum number of regions.

```xml
<buffer-caches>
  <buffer-cache name="default" buffer-size="1024" buffers-per-region="1024" max-regions="10"/>
</buffer-caches>
```

| Attribute | Description |
| --- | --- |
| buffer-size | The size of the buffers. Smaller buffers allow space to be utilised more effectively |
| buffers-per-region | The numbers of buffers per region |
| max-regions | The maximum number of regions. This controls the maximum amount of memory that can be used for caching |

A server represents an instance of Undertow. Basically this consists of a set of connectors and some configured handlers.

```xml
<server name="default-server" default-host="default-host" servlet-container="default" >
```

| Attribute | Description |
| --- | --- |
| name | the name of this server |
| default-host | the virtual host that will be used if an incoming request as no Host: header |
| servlet-container | the servlet container that will be used by this server, unless is is explicitly overriden by the deployment |

Undertow provides HTTP, HTTPS and AJP connectors, which are configured per server.

The following settings are common to all connectors:

| Attribute | Description |
| --- | --- |
| allow-encoded-slash | If a request comes in with encoded / characters (i.e. %2F), will these be decoded. |
| allow-equals-in-cookie-value | If this is true then Undertow will allow non-escaped equals characters in unquoted cookie values. Unquoted cookie values may not contain equals characters. If present the value ends before the equals sign. The remainder of the cookie value will be dropped. |
| allow-unescaped-characters-in-url | If this is true Undertow will accept non-encoded characters that are disallowed by the URI specification. This defaults to false, and in general should not be needed as most clients correctly encode characters. Note that setting this to true can be considered a security risk, as allowing non-standard characters can allow request smuggling attacks in some circumstances. |
| always-set-keep-alive | If this is true then a Connection: keep-alive header will be added to responses, even when it is not strictly required by the specification. |
| buffer-pipelined-data | If we should buffer pipelined requests. |
| buffer-pool | The listeners buffer pool |
| certificate-forwarding | If certificate forwarding should be enabled. If this is enabled then the listener will take the certificate from the SSL\_CLIENT\_CERT attribute. This should only be enabled if behind a proxy, and the proxy is configured to always set these headers. |
| decode-url | If this is true then the parser will decode the URL and query parameters using the selected character encoding (UTF-8 by default). If this is false they will not be decoded. This will allow a later handler to decode them into whatever charset is desired. |
| disallowed-methods | A comma separated list of HTTP methods that are not allowed |
| enable-http2 | Enables HTTP2 support for this listener |
| enabled (Deprecated) | If the listener is enabled |
| http2-enable-push | If server push is enabled for this connection |
| http2-header-table-size | The size of the header table used for HPACK compression, in bytes. This amount of memory will be allocated per connection for compression. Larger values use more memory but may give better compression. |
| http2-initial-window-size | The flow control window size that controls how quickly the client can send data to the server |
| http2-max-concurrent-streams | The maximum number of HTTP/2 streams that can be active at any time on a single connection |
| http2-max-frame-size | The max HTTP/2 frame size |
| http2-max-header-list-size | The maximum size of request headers the server is prepared to accept |
| max-buffered-request-size | Maximum size of a buffered request, in bytes. Requests are not usually buffered, the most common case is when performing SSL renegotiation for a POST request, and the post data must be fully buffered in order to perform the renegotiation. |
| max-connections | The maximum number of concurrent connections. Only values greater than 0 are allowed. For unlimited connections simply undefine this attribute value. |
| max-cookies | The maximum number of cookies that will be parsed. This is used to protect against hash vulnerabilities. |
| max-header-size | The maximum size of a http request header, in bytes. |
| max-headers | The maximum number of headers that will be parsed. This is used to protect against hash vulnerabilities. |
| max-parameters | The maximum number of parameters that will be parsed. This is used to protect against hash vulnerabilities. This applies to both query parameters, and to POST data, but is not cumulative (i.e. you can potentially have max parameters \* 2 total parameters). |
| max-post-size | The maximum size of a post that will be accepted, in bytes. |
| no-request-timeout | The length of time in milliseconds that the connection can be idle before it is closed by the container. |
| proxy-address-forwarding | Enables handling of x-forwarded-host header (and other x-forwarded-\* headers) and use this header information to set the remote address. This should only be used behind a trusted proxy that sets these headers otherwise a remote user can spoof their IP address. |
| proxy-protocol | If this is true then the listener will use the proxy protocol v1, as defined by [https://www.haproxy.org/download/1.8/doc/proxy-protocol.txt](https://www.haproxy.org/download/1.8/doc/proxy-protocol.txt). This option MUST only be enabled for listeners that are behind a load balancer that supports the same protocol. |
| read-timeout | Configure a read timeout for a socket, in milliseconds. If the given amount of time elapses without a successful read taking place, the socket’s next read will throw a {@link ReadTimeoutException}. |
| receive-buffer | The receive buffer size, in bytes. |
| record-request-start-time | If this is true then Undertow will record the request start time, to allow for request time to be logged. This has a small but measurable performance impact |
| request-parse-timeout | The maximum amount of time (in milliseconds) that can be spent parsing the request |
| require-host-http11 | Require that all HTTP/1.1 requests have a 'Host' header, as per the RFC. IF the request does not include this header it will be rejected with a 403. |
| resolve-peer-address | Enables host dns lookup |
| rfc6265-cookie-validation | If cookies should be validated to ensure they comply with RFC6265. |
| secure | If this is true then requests that originate from this listener are marked as secure, even if the request is not using HTTPS. |
| send-buffer | The send buffer size, in bytes. |
| socket-binding | The listener socket binding |
| tcp-backlog | Configure a server with the specified backlog. |
| tcp-keep-alive | Configure a channel to send TCP keep-alive messages in an implementation-dependent manner. |
| url-charset | URL charset |
| worker | The listeners XNIO worker |
| write-timeout | Configure a write timeout for a socket, in milliseconds. If the given amount of time elapses without a successful write taking place, the socket’s next write will throw a {@link WriteTimeoutException}. |

```xml
<http-listener name="default" socket-binding="http"  />
```

| Attribute | Description |
| --- | --- |
| redirect-socket | If this listener is supporting non-SSL requests, and a request is received for which a matching <security-constraint> requires SSL transport, undertow will automatically redirect the request to the socket binding port specified here. |

Https listener provides secure access to the server. The most important configuration option is ssl-context which cross references a pre-configured SSL Context instance.

```xml
<https-listener name="https" socket-binding="https" ssl-context="applicationSSC" enable-http2="true"/>
```

| Attribute | Description |
| --- | --- |
| enable-spdy (Deprecated) | Enables SPDY support for this listener. This has been deprecated and has no effect, HTTP/2 should be used instead |
| enabled-cipher-suites (Deprecated) | Where an SSLContext is referenced it should be configured with the cipher suites to be supported. |
| enabled-protocols (Deprecated) | Configures SSL protocols |
| security-realm (Deprecated) | The listeners security realm |
| ssl-context | Reference to the SSLContext to be used by this listener. |
| ssl-session-cache-size (Deprecated) | The maximum number of active SSL sessions |
| ssl-session-timeout (Deprecated) | The timeout for SSL sessions, in seconds |
| verify-client (Deprecated) | The desired SSL client authentication mode for SSL channels |

```xml
<ajp-listener name="default" socket-binding="ajp" />
```

The host element corresponds to a virtual host.

| Attribute | Description |
| --- | --- |
| name | The virtual host name |
| alias | A whitespace separated list of additional host names that should be matched |
| default-web-module | The name of a deployment that should be used to serve up requests that do not match anything. |
| queue-requests-on-start | If requests should be queued on start for this host. If this is set to false the default response code will be returned instead.  Note: If a [Non-graceful Startup](#non-graceful-startup) is requested, and the queue-requests-on-start attribute is not set, requests will NOT be queued despite the default value of true for the property. In the instance of a non-graceful startup, non-queued requests are required. However, if non-graceful is configured, but queue-requests-on-start is explicitly set to true, then requests will be queued, effectively disabling the non-graceful mode for requests to that host. |

Each host allows for access logging to the console which writes structured data in JSON format. This only writes to `stdout` and is a single line of JSON structured data.

The `attributes` management model attribute is used to determine which exchange attributes should be logged. This is similar to the `pattern` used for traditional access logging. The main difference being since the data is structured the ability to use defined keys is essential.

A `metadata` attribute also exists which allows extra metadata to be added to the output. The value of the attribute is a set of arbitrary key/value pairs. The values can include management model expressions, which must be resolvable when the console access log service is started. The value is resolved once per start or reload of the server.

[CLI Examples](#cli-examples)

```
/subsystem=undertow/server=default-server/host=default-host/setting=console-access-log:add
```

```
/subsystem=undertow/server=default-server/host=default-host/setting=console-access-log:add(metadata={"@version"="1", "qualifiedHostName"=${jboss.qualified.host.name:unknown}}, attributes={bytes-sent={}, date-time={key="@timestamp", date-format="yyyy-MM-dd'T'HH:mm:ssSSS"}, remote-host={}, request-line={}, response-header={key-prefix="responseHeader", names=["Content-Type"]}, response-code={}, remote-user={}})
```

```json
{
    "eventSource":"web-access",
    "hostName":"default-host",
    "@version":"1",
    "qualifiedHostName":"localhost.localdomain",
    "bytesSent":1504,
    "@timestamp":"2019-05-02T11:57:37123",
    "remoteHost":"127.0.0.1",
    "remoteUser":null,
    "requestLine":"GET / HTTP/2.0",
    "responseCode":200,
    "responseHeaderContent-Type":"text/html"
}
```

|  | The above JSON is formatted only for readability. The output will be on a single line. |
| --- | --- |

The servlet-container element corresponds to an instance of an Undertow Servlet container. Most servers will only need a single servlet container, however there may be cases where it makes sense to define multiple containers (in particular if you want applications to be isolated, so they cannot dispatch to each other using the RequestDispatcher. You can also use multiple Servlet containers to serve different applications from the same context path on different virtual hosts).

| Attribute | Description |
| --- | --- |
| allow-non-standard-wrappers | The Servlet specification requires applications to only wrap the request/response using wrapper classes that extend from the ServletRequestWrapper and ServletResponseWrapper classes. If this is set to true then this restriction is relaxed. |
| default-buffer-cache | The buffer cache that is used to cache static resources in the default Servlet. |
| stack-trace-on-error | Can be either all, none, or local-only. When set to none Undertow will never display stack traces. When set to All Undertow will always display them (not recommended for production use). When set to local-only Undertow will only display them for requests from local addresses, where there are no headers to indicate that the request has been proxied. Note that this feature means that the Undertow error page will be displayed instead of the default error page specified in web.xml. |
| default-encoding | The default encoding to use for requests and responses. |
| use-listener-encoding | If this is true then the default encoding will be the same as that used by the listener that received the request. |
| preserve-path-on-forward | If this is `true`, the return values of the `getServletPath()`, `getRequestURL()` and `getRequestURI()` methods from `HttpServletRequest` will be unchanged following a `RequestDispatcher.forward()` call, and point to the original resource requested. If `false`, following the `RequestDispatcher.forward()` call, they will point to the resource being forwarded to. |

This allows you to change the attributes of the session cookie.

| Attribute | Description |
| --- | --- |
| name | The cookie name |
| domain | The cookie domain |

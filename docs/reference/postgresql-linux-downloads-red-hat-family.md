# PostgreSQL Linux Downloads (Red Hat Family)

September 24, 2026: [PostgreSQL 19 Beta 4 Released!](https://www.postgresql.org/about/news/postgresql-19-beta-4-released-3386/)

## Linux downloads (Red Hat family)

The Red Hat family of distributions includes:

and others.

PostgreSQL is available on these platforms by default. However, each version of the platform normally "snapshots" a specific version of PostgreSQL that is then supported throughout the lifetime of this platform. Since this can often mean a different version than preferred, the PostgreSQL project provides a [repository](#yum) of packages of all supported versions for the most common distributions.

## PostgreSQL Yum Repository

The [PostgreSQL Yum Repository](https://yum.postgresql.org/) will integrate with your normal systems and patch management, and provide automatic updates for all supported versions of PostgreSQL throughout the support [lifetime](https://www.postgresql.org/support/versioning/) of PostgreSQL.

The PostgreSQL Yum Repository currently supports:

- Red Hat Enterprise Linux
- Rocky Linux
- AlmaLinux
- Fedora <sup>*</sup>

**<sup>*</sup> Note**: due to the shorter support cycle on Fedora, all supported versions of PostgreSQL may not available on this platform. We do not recommend using Fedora for server deployments.

The PostgreSQL Yum Repository recently [supports the last two minor releases of RHEL and its derivatives](https://yum.postgresql.org/news/postgresql-rpms-multiple-rhel-minor-versions/), like RHEL 10.2 and 10.1.

To use the PostgreSQL Yum Repository, follow these steps:

1. Select platform:
2. Select PostgreSQL version:
3. Copy, paste and run the relevant parts of the setup script:
	```
# PostgreSQL Linux Downloads (Red Hat Family)
	sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-10-x86_64/pgdg-redhat-repo-latest.noarch.rpm
	# Install PostgreSQL:
	sudo dnf install -y postgresql18-server
	# Optionally initialize the database and enable automatic start:
	sudo /usr/pgsql-18/bin/postgresql-18-setup initdb
	sudo systemctl enable postgresql-18
	sudo systemctl start postgresql-18
	```

## Included in Distribution

These distributions all include PostgreSQL by default. To install PostgreSQL from these repositories, use the dnf command on RHEL and Fedora:

`  dnf install postgresql-server  `

Which version of PostgreSQL you get will depend on the version of the distribution:

| Distribution | Version |
| --- | --- |
| RHEL / Rocky Linux / AlmaLinux 10 | 16 |
| RHEL / Rocky Linux / AlmaLinux 9 | 16, 15 and 13 (via modules) |
| RHEL / Rocky Linux / AlmaLinux 8 | 15, 13, 12, 10 and 9.6 via modules |
| Fedora 44 | 18 |
| Fedora 43 | 18 |

Other Red Hat family distributions may ship a different version of PostgreSQL by default, check with your distribution vendor to be sure.

The repository contains many different packages including third party addons. The most common and important packages are (substitute the version number as required):

| postgresql-client | libraries and client binaries |
| --- | --- |
| postgresql-server | core database server |
| postgresql-contrib | additional supplied modules |
| postgresql-devel | libraries and headers for C language development |

### Post-installation

Due to policies for Red Hat family distributions, the PostgreSQL installation will not be enabled for automatic start or have the database initialized automatically. To make your database installation complete, you need to perform the following steps, based on your distribution:

#### For RHEL / Rocky Linux / AlmaLinux 10, 9, 8 or Fedora 43 and later derived distributions:

```
postgresql-setup --initdb
systemctl enable postgresql.service
systemctl start postgresql.service
```

## Direct RPM download

If you cannot, or do not want to, use the yum based installation method, all the RPMs that are in the yum repository are available for [direct download](https://yum.postgresql.org/rpmchart/) and manual installation as well.

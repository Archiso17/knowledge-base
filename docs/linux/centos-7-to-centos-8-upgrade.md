# centos 8.5.2111

https://www.youtube.com/watch?v=ifpdmWz_XjU

update the centos-base repo - baseurl : vault.centos.org

sed -i -e "s|#baseurl=http://mirror.centos.org/|baseurl=http://vault.centos.org/|g" CentOS-Base.repo

yum list all
yum install epel-release -y
yum install yum-utils Tools
yum groupinstall -y "Development Tools"

yum install rpmconf -y
rpmconf -a
package-cleanup --leaves;package-cleanup --orphans

yum install dnf -y
dnf -y remove yum yum-metadata-parser
rm -Rf /etc/yum

dnf  upgrade -y

dnf install -y https://vault.centos.org/centos/8/BaseOS/x86_64/os/Packages/centos-linux-repos-8-3.el8.noarch.rpm https://vault.centos.org/centos/8/BaseOS/x86_64/os/Packages/centos-linux-release-8.5-1.2111.el8.noarch.rpm https://vault.centos.org/centos/8/BaseOS/x86_64/os/Packages/centos-gpg-keys-8-3.el8.noarch.rpm

https://vault.centos.org/centos/8/BaseOS/x86_64/os/Packages/

https://vault.centos.org/8.5.2111/BaseOS/x86_64/os/

[baseos]
name=CentOS Linux $releasever - BaseOS
#baseurl=http://mirror.centos.org/$contentdir/$releasever/BaseOS/$basearch/os/
baseurl=https://vault.centos.org/8.5.2111/BaseOS/x86_64/os/
gpgcheck=1
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-centosofficial

# centos 8.5.2111
1. centos-linux-repos
2. centos-linux-release
3. centos-gpg-keys
dnf install -y https://vault.centos.org/centos/8.5.2111/BaseOS/x86_64/os/Packages/centos-linux-repos-8-3.el8.noarch.rpm https://vault.centos.org/centos/8.5.2111/BaseOS/x86_64/os/Packages/centos-linux-release-8.5-1.2111.el8.noarch.rpm https://vault.centos.org/centos/8.5.2111/BaseOS/x86_64/os/Packages/centos-gpg-keys-8-3.el8.noarch.rpm 

EPEL REPO:
dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm

https://rpms.remirepo.net/
dnf install -y https://rpms.remirepo.net/enterprise/remi-release-8.rpm 
> dont do this one

rpm -e `rpm -q kernel`; rpm -e --nodeps sysvinit-tools
dnf -y --releasever=8 --allowerasing --setopt=deltarpm=false distro-sync

issue :
![Pasted image 20250610001602](../assets/pasted-image-20250610001602.png)
command use to check the issue:
1. rpm --rebuilddb
2. dnf clean packages
3. rpm -Va --nofiles --nodigest

 dnf install dnf-plugins-core --allowrasing

dnf install https://vault.centos.org/8.5.2111/BaseOS/x86_64/os/Packages/NetworkManager-1.32.10-4.el8.x86_64.rpm --skip-broken --best --allowerasing

dnf install -y https://vault.centos.org/8.5.2111/BaseOS/x86_64/os/Packages/libgcc-8.5.0-3.el8.x86_64.rpm

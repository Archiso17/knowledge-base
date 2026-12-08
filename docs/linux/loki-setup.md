# Capture recent SELinux denials related to Loki

setup selinux 

sudo dnf install policycoreutils-python-utils

# Capture recent SELinux denials related to Loki
sudo ausearch -m avc -ts recent -c loki | audit2allow -M loki

# Apply the generated policy
sudo semodule -i loki.pp

sudo systemctl restart loki.service
sudo systemctl status loki.service

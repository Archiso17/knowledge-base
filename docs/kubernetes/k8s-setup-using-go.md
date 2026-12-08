# K8s Setup Using Go

```go
package main

import (
	"bufio"
	"bytes"
	"fmt"
	"io"
	"io/ioutil"
	"os"
	"os/exec"
	"regexp"
	"strings"
	"strconv"
)

// SystemInfo stores system information
type SystemInfo struct {
	LinuxOS     string
	VCPU        int
	VMEM        string
	Hostname    string
	MacAddress  string
	ProductID   string
}

func main() {
	// Check if running as root
	if os.Geteuid() != 0 {
		fmt.Println("Please run the script as root user!!!")
		os.Exit(1)
	}

	// Get system information
	sysInfo := getSystemInfo()
	
	// Display banner
	bannerInfo(sysInfo)
	
	// Perform all installation steps
	systemUpdate(sysInfo)
	disableSecurity(sysInfo)
	configSwap()
	sysctlConfig()
	kernelModules()
	dockerRemove(sysInfo)
	updateRepo(sysInfo)
	installDocker(sysInfo)
	installK8sRepo(sysInfo)
	installK8sPkg(sysInfo)
	configCgroup()
	
	fmt.Println("\n[+] Kubernetes installation completed!")
}

// getSystemInfo collects system information
func getSystemInfo() SystemInfo {
	info := SystemInfo{}
	
	// Get Linux OS
	osRelease, err := ioutil.ReadFile("/etc/os-release")
	if err == nil {
		re := regexp.MustCompile(`ID="?([^"\n]+)"?`)
		matches := re.FindSubmatch(osRelease)
		if len(matches) > 1 {
			info.LinuxOS = string(matches[1])
		}
	}
	
	// Get vCPU
	out, err := exec.Command("nproc").Output()
	if err == nil {
		vcpu, err := strconv.Atoi(strings.TrimSpace(string(out)))
		if err == nil {
			info.VCPU = vcpu
		}
	}
	
	// Get Memory
	memInfo, err := ioutil.ReadFile("/proc/meminfo")
	if err == nil {
		re := regexp.MustCompile(`MemTotal:\s+(\d+)`)
		matches := re.FindSubmatch(memInfo)
		if len(matches) > 1 {
			totalKB, err := strconv.ParseFloat(string(matches[1]), 64)
			if err == nil {
				info.VMEM = fmt.Sprintf("%.1f GB", totalKB/1024/1024)
			}
		}
	}
	
	// Get Hostname
	hostname, err := os.Hostname()
	if err == nil {
		info.Hostname = hostname
	}
	
	// Get MAC Address
	cmd := exec.Command("bash", "-c", "cat /sys/class/net/$(ip route | awk '/default/ {print $5}')/address")
	out, err = cmd.Output()
	if err == nil {
		info.MacAddress = strings.TrimSpace(string(out))
	}
	
	// Get Product ID
	productID, err := ioutil.ReadFile("/sys/class/dmi/id/product_uuid")
	if err == nil {
		info.ProductID = strings.TrimSpace(string(productID))
	}
	
	return info
}

// bannerInfo displays system information
func bannerInfo(info SystemInfo) {
	fmt.Println("##################################################")
	fmt.Println("Distro:", info.LinuxOS)
	fmt.Println("vCPU:", info.VCPU)
	fmt.Println("vMem:", info.VMEM)
	fmt.Println("HostName:", info.Hostname)
	fmt.Println("Mac Address:", info.MacAddress)
	fmt.Println("Product Id:", info.ProductID)
	fmt.Println("###################################################")
}

// systemUpdate updates the system packages
func systemUpdate(info SystemInfo) {
	if info.LinuxOS == "almalinux" {
		fmt.Println("\n[+]Updating", info.LinuxOS, "... \n")
		runCommand("dnf", "update", "-y")
	} else {
		fmt.Println("\n[+]Updating", info.LinuxOS, "...\n")
		runCommand("apt", "update", "-y")
	}
}

// disableSecurity disables security mechanisms like SELinux or AppArmor
func disableSecurity(info SystemInfo) {
	if info.LinuxOS == "almalinux" {
		runCommand("setenforce", "0")
		replaceInFile("/etc/selinux/config", "SELINUX=enforcing", "SELINUX=permissive")
	} else {
		runCommand("systemctl", "disable", "apparmor", "--now")
		runCommand("ufw", "disable")
	}
}

// configSwap disables swap
func configSwap() {
	fmt.Println("\n[*]Checking swap...\n")
	
	// Check if swap is enabled
	swapEnabled := false
	
	cmd := exec.Command("swapon", "-s")
	if err := cmd.Run(); err == nil {
		swapEnabled = true
	}
	
	fstab, err := ioutil.ReadFile("/etc/fstab")
	if err == nil && strings.Contains(string(fstab), "swap") {
		swapEnabled = true
	}
	
	if swapEnabled {
		fmt.Println("\n Swap found; Removing it...\n")
		runCommand("swapoff", "-a")
		
		// Remove swap entries from fstab
		fstabContent, err := ioutil.ReadFile("/etc/fstab")
		if err == nil {
			scanner := bufio.NewScanner(bytes.NewReader(fstabContent))
			var newContent []string
			
			for scanner.Scan() {
				line := scanner.Text()
				if !strings.Contains(line, "swap") {
					newContent = append(newContent, line)
				}
			}
			
			ioutil.WriteFile("/etc/fstab", []byte(strings.Join(newContent, "\n")), 0644)
		}
	} else {
		fmt.Println("\n[+]No swap found.\n")
	}
}

// sysctlConfig configures kernel parameters
func sysctlConfig() {
	k8sConf := `net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
`
	err := ioutil.WriteFile("/etc/sysctl.d/k8s.conf", []byte(k8sConf), 0644)
	if err != nil {
		fmt.Println("Error writing sysctl config:", err)
		return
	}
	
	fmt.Println("\n[+]Applying conf...\n")
	cmd := exec.Command("sysctl", "--system")
	cmd.Stdout = nil // Discard output
	cmd.Run()
}

// kernelModules loads required kernel modules
func kernelModules() {
	// Check if modules are loaded
	overlayLoaded := checkModuleLoaded("overlay")
	netfilterLoaded := checkModuleLoaded("br_netfilter")
	
	if overlayLoaded && netfilterLoaded {
		fmt.Println("[*] Kernel modules already loaded.")
	} else {
		if !overlayLoaded {
			runCommand("modprobe", "overlay")
		}
		if !netfilterLoaded {
			runCommand("modprobe", "br_netfilter")
		}
	}
}

// checkModuleLoaded checks if a kernel module is loaded
func checkModuleLoaded(module string) bool {
	cmd := exec.Command("lsmod")
	output, err := cmd.Output()
	if err != nil {
		return false
	}
	
	return strings.Contains(string(output), module)
}

// dockerRemove removes existing Docker packages
func dockerRemove(info SystemInfo) {
	if info.LinuxOS == "almalinux" {
		fmt.Println("\n[+]Removing docker package in almalinux...\n")
		packages := []string{"docker", "docker-client", "docker-client-latest", "docker-common", 
			"docker-latest", "docker-latest-logrotate", "docker-logrotate", "docker-engine"}
		
		for _, pkg := range packages {
			runCommand("dnf", "remove", "-y", pkg)
		}
	} else {
		fmt.Println("\n[+]Removing docker package in Ubuntu...\n")
		packages := []string{"docker.io", "docker-doc", "docker-compose", "docker-compose-v2", 
			"podman-docker", "containerd", "runc"}
		
		for _, pkg := range packages {
			runCommand("apt", "remove", "-y", pkg)
		}
	}
}

// updateRepo adds Docker repositories
func updateRepo(info SystemInfo) {
	if info.LinuxOS == "almalinux" {
		fmt.Println("\n[+]Installing Docker Repo in almalinux...")
		runCommand("dnf", "-y", "install", "dnf-plugins-core")
		runCommand("dnf", "config-manager", "--add-repo", "https://download.docker.com/linux/centos/docker-ce.repo")
	} else {
		fmt.Println("[+]Installing Docker Repo in Ubuntu...\n")
		
		runCommand("apt-get", "update")
		runCommand("apt-get", "install", "-y", "ca-certificates", "curl")
		
		// Create directory for keyrings
		os.MkdirAll("/etc/apt/keyrings", 0755)
		
		// Download Docker GPG key
		downloadFile("https://download.docker.com/linux/ubuntu/gpg", "/etc/apt/keyrings/docker.asc")
		runCommand("chmod", "a+r", "/etc/apt/keyrings/docker.asc")
		
		// Get Ubuntu codename
		codename := getUbuntuCodename()
		
		// Add Docker repository
		repoLine := fmt.Sprintf("deb [arch=%s signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu %s stable", 
			getDebArch(), codename)
		
		err := ioutil.WriteFile("/etc/apt/sources.list.d/docker.list", []byte(repoLine), 0644)
		if err != nil {
			fmt.Println("Error writing Docker repo:", err)
		}
		
		runCommand("apt", "update")
	}
}

// getUbuntuCodename returns the Ubuntu codename
func getUbuntuCodename() string {
	data, err := ioutil.ReadFile("/etc/os-release")
	if err != nil {
		return ""
	}
	
	scanner := bufio.NewScanner(bytes.NewReader(data))
	for scanner.Scan() {
		line := scanner.Text()
		if strings.HasPrefix(line, "UBUNTU_CODENAME=") {
			return strings.Split(line, "=")[1]
		}
		if strings.HasPrefix(line, "VERSION_CODENAME=") {
			return strings.Split(line, "=")[1]
		}
	}
	
	return ""
}

// getDebArch returns the Debian architecture
func getDebArch() string {
	cmd := exec.Command("dpkg", "--print-architecture")
	out, err := cmd.Output()
	if err != nil {
		return "amd64" // Default to amd64
	}
	return strings.TrimSpace(string(out))
}

// installDocker installs Docker
func installDocker(info SystemInfo) {
	if info.LinuxOS == "almalinux" {
		fmt.Println("\n[+]Installing Docker on almalinux\n")
		runCommand("dnf", "install", "-y", "docker-ce", "docker-ce-cli", "containerd.io", 
			"docker-buildx-plugin", "docker-compose-plugin")
	} else {
		fmt.Println("\n[+]Installing Docker on Ubuntu\n")
		runCommand("apt-get", "install", "-y", "docker-ce", "docker-ce-cli", "containerd.io", 
			"docker-buildx-plugin", "docker-compose-plugin")
	}
	
	// Enable and start Docker
	runCommand("systemctl", "enable", "docker")
	runCommand("systemctl", "start", "docker")
}

// installK8sRepo adds Kubernetes repositories
func installK8sRepo(info SystemInfo) {
	if info.LinuxOS == "ubuntu" {
		runCommand("apt", "update")
		runCommand("apt", "install", "-y", "apt-transport-https", "ca-certificates", "curl", "gpg")
		
		// Download Kubernetes GPG key
		cmd := exec.Command("curl", "-fsSL", "https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key")
		gpgKey, err := cmd.Output()
		if err == nil {
			cmd = exec.Command("gpg", "--dearmor")
			cmd.Stdin = bytes.NewReader(gpgKey)
			keyring, err := cmd.Output()
			if err == nil {
				err = ioutil.WriteFile("/etc/apt/keyrings/kubernetes-apt-keyring.gpg", keyring, 0644)
				if err != nil {
					fmt.Println("Error writing Kubernetes keyring:", err)
				}
			}
		}
		
		// Add Kubernetes repository
		repoLine := "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /"
		err = ioutil.WriteFile("/etc/apt/sources.list.d/kubernetes.list", []byte(repoLine), 0644)
		if err != nil {
			fmt.Println("Error writing Kubernetes repo:", err)
		}
	} else {
		// For AlmaLinux
		k8sRepo := `[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
`
		err := ioutil.WriteFile("/etc/yum.repos.d/kubernetes.repo", []byte(k8sRepo), 0644)
		if err != nil {
			fmt.Println("Error writing Kubernetes repo:", err)
		}
	}
}

// installK8sPkg installs Kubernetes packages
func installK8sPkg(info SystemInfo) {
	if info.LinuxOS == "ubuntu" {
		fmt.Println("\n[+]Installing k8s package in ubuntu...\n")
		runCommand("apt", "update")
		runCommand("apt", "install", "-y", "kubelet", "kubeadm", "kubectl")
		runCommand("apt-mark", "hold", "kubelet", "kubeadm", "kubectl")
	} else {
		fmt.Println("\n[+]Installing k8s package in almalinux...\n")
		runCommand("yum", "install", "-y", "kubelet", "kubeadm", "kubectl", "--disableexcludes=kubernetes")
	}
	
	// Enable and start kubelet
	runCommand("systemctl", "enable", "kubelet")
	runCommand("systemctl", "start", "kubelet")
}

// configCgroup configures containerd to use systemd cgroup
func configCgroup() {
	fmt.Println("\n[+]adding Cgroup to systemd...\n")
	
	// Create default containerd config
	cmd := exec.Command("containerd", "config", "default")
	output, err := cmd.Output()
	if err != nil {
		fmt.Println("Error generating containerd config:", err)
		return
	}
	
	// Ensure directory exists
	os.MkdirAll("/etc/containerd", 0755)
	
	// Write config file
	err = ioutil.WriteFile("/etc/containerd/config.toml", output, 0644)
	if err != nil {
		fmt.Println("Error writing containerd config:", err)
		return
	}
	
	// Replace SystemdCgroup = false with SystemdCgroup = true
	replaceInFile("/etc/containerd/config.toml", "SystemdCgroup = false", "SystemdCgroup = true")
	
	// Restart containerd
	runCommand("systemctl", "restart", "containerd")
}

// runCommand executes a command and returns any error
func runCommand(name string, args ...string) error {
	cmd := exec.Command(name, args...)
	cmd.Stdout = os.Stdout
	cmd.Stderr = os.Stderr
	return cmd.Run()
}

// replaceInFile replaces a string in a file
func replaceInFile(filepath, old, new string) {
	content, err := ioutil.ReadFile(filepath)
	if err != nil {
		fmt.Println("Error reading file:", err)
		return
	}
	
	newContent := strings.Replace(string(content), old, new, -1)
	
	err = ioutil.WriteFile(filepath, []byte(newContent), 0644)
	if err != nil {
		fmt.Println("Error writing file:", err)
	}
}

// downloadFile downloads a file from a URL
func downloadFile(url, filepath string) error {
	// Create curl command
	cmd := exec.Command("curl", "-fsSL", url, "-o", filepath)
	return cmd.Run()
}
```

go build -o k8s_installer k8s_installer.go
sudo ./k8s_installer

# K8s Autocompletion

In Ubuntu bash

Install the bash completion:
```bash
apt-get install bash-completion
```
	config: /etc/bash_completion
			-> ./usr/share/bash-completion/bash_completion

add the following section in the ~/.bashrc
![Pasted image 20250217164820](../assets/pasted-image-20250217164820.png)

Enable the kubectl autocompletion:
```bash

kubectl completion bash | sudo tee /etc/bash_completion.d/kubectl > /dev/null
sudo chmod a+r /etc/bash_completion.d/kubectl
```

```bash
source ~/.bashrc
```

# Smb Test

echo 1 > /proc/sys/net/ipv4/ip_Forwarding
nmap -p445 --script smb2-security-mode 

python3 -m pipx install Impacket

###  to encrypt the smb share
	Set-SmbShare -Name "SharedDocs" -EncryptData $true

### NTLM 
**NTLMv2 Hash Response**:

NTLM has format :
	username::domain:challenge:NTLMv2_response

- This is a **challenge-response hash** generated during authentication.
    
- The actual password is not transmitted — only a hash derived from it.

![Pasted image 20250626144635](../assets/pasted-image-20250626144635.png)

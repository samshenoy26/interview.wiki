# SSH Cipher Suites
Ciphers aes256-ctr,aes256-gcm@openssh.com

HostKeyAlgorithms rsa-sha2-512

KexAlgorithms ecdh-sha2-nistp384

MACs hmac-sha2-512,hmac-sha2-512-etm@openssh.com,umac-128@openssh.com


Ciphers are algorithms used to encrypt the data transmitted between the client and server. 
They ensure that the data remains confidential and cannot be read by unauthorized parties.

HostKeyAlgorithms are algorithms used to verify the identity of the SSH server.
When a client connects to a server, it uses these algorithms to ensure that it is communicating with the correct server and not an imposter.

![image](https://github.com/user-attachments/assets/c03beb06-159b-4621-9f94-ff8c4904319f)


KexAlgorithms (Key Exchange Algorithms) are used to securely exchange cryptographic keys between the client and server. 
This process ensures that both parties can establish a shared secret key without it being intercepted by an attacker.

MACs (Message Authentication Codes) are used to verify the integrity and authenticity of the data being transmitted. 
They ensure that the data has not been tampered with during transmission.

Below is the example of HMAC. But in general, that's how MAC works
![image](https://github.com/user-attachments/assets/f654ebcd-2b24-4096-b659-727edefd0677)

### Link to Video where a complete SSH connection is shown in WireShark: https://www.youtube.com/watch?v=0Sffl7YO0aY

Following link contains commands for SSH config displaying:
https://infotechys.com/list-secure-ssh-macs-ciphers-kexalgorithms/


# TLS Cipher Suites

![image](https://github.com/user-attachments/assets/71a6b8d5-74c9-4b78-9739-94bdedbf6f35)
https://www.youtube.com/watch?v=P1v6QA0W7Xw


# What is the distinction between RSA and Diffie-Hellman key exchange?
* RSA is used to exchange keys for asymmetric encryption while Diffie-Hellman is used for sharing the keys for symmetric encryption.
* Authentication: RSA authenticates the parties involved in communication while Diffie-Hellman does not authenticate either party involved in communication.
* Ephemeral Keys: Generating keys for each and every session(Ephemeral keys) in RSA is extremely difficult opposed to Diffie-Hellman, which provides an extremely easy generation of keys.
* RSA 1024 bits are less robust in comparison to Diffie-Hellman 1024 bits keys.
https://medium.com/geekculture/what-is-the-distinction-between-rsa-and-diffie-hellman-key-exchange-b14656c73ad

# How secret key is generated:
https://www.youtube.com/watch?v=d1KXDGgwIpA (Explains what Diffie-Hellman is)
https://www.youtube.com/watch?v=M-0qt6tdHzk

Difference between AES and RSA:

AES is a symmetric encryption algorithm that uses the same secret key for both encryption and decryption, providing speed and efficiency for large data sets. RSA is an asymmetric encryption algorithm that uses a public-private key pair, making it ideal for secure key exchanges but slower for bulk data encryption.



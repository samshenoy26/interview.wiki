# SQL Injection

## Second-order SQL Injection
This is stored SQL Injection

## Out-of-bound SQL Injection

## Blind SQLi
### Boolean-based
### Time-based
### Out-of-Band


# SSRF


# Path Traversal
Path Traversal focuses on accessing files outside the intended directory
http://example.com/images/../../../../etc/passwd
### absolute path
### nested traversal sequences
You might be able to use nested traversal sequences, such as ....// or ....\/. These revert to simple traversal sequences when the inner sequence is stripped.
### encoding
### ...
An application may require the user-supplied filename to start with the expected base folder, such as /var/www/images. In this case, it might be possible to include the required base folder followed by suitable traversal sequences. For example: filename=/var/www/images/../../../etc/passwd
### null byte
An application may require the user-supplied filename to end with an expected file extension, such as .png. In this case, it might be possible to use a null byte to effectively terminate the file path before the required extension. For example: filename=../../../etc/passwd%00.png

# LFI
LFI focuses on the execution of included files
http://example.com/index.php?file=../../../../etc/passwd


![image](https://github.com/user-attachments/assets/22586243-c629-48ee-a77e-a7d0cbece2da)


# RFI
RFI focuses on the execution of any arbitrary file from a remote location.

# RCE
To use vmail with gmail under 2-step verification, you need to

* Ensure that [2-step verification](http://www.google.com/landing/2step/) is enabled.
* Create an [application-specific password](https://security.google.com/settings/security/apppasswords)
![creating app password](https://www.lifewire.com/thmb/XYRt4miTRD7VhPPKomC5Ttv4kHM=/960x0/filters:no_upscale():max_bytes(150000):strip_icc():format(webp)/gmail-app-passwords-5b16d19804d1cf0037d1aa1f.PNG)
* Use that as the password in your .vmailrc configuration file:
```yaml
username: example@gmail.com
password: sduswabekdsdegsm
```

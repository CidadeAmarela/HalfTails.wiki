[old Tails discussions](https://tails.boum.org/blueprint/usb_install_and_upgrade/archive/) can be util for us.

---

As [Tails 2.X](https://tails.boum.org/news/version_2.0/index.en.html):
* Debian 8 (Jessie)
* GNOME Shell.
Portanto atualmente o live mais próximo disso é `debian-live-8.7.1-amd64-gnome-desktop.iso`
(não confundir com  [*blend*s](http://cdimage.debian.org/cdimage/blends-live/8.5.0/amd64/iso-hybrid/)).

```
    # the document:
    wget -c http://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/debian-live-8.7.1-amd64-gnome-desktop.iso

# or debian-live-8.7.1-amd64-standard.iso
        
    # the checksums:

    wget -c http://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/MD5SUMS
    wget -c http://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/SHA1SUMS
    wget -c http://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/SHA256SUMS
    
    # the certificate
    http://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/SHA256SUMS.sign

testing:

md5sum -c MD5SUMS 2>&1 | grep -E 'OK|SUCESSO' 
# debian-live-8.7.1-amd64-standard.iso: OK

sha1sum -c SHA1SUMS 2>&1 | grep -E 'OK|SUCESSO' 
# debian-live-8.7.1-amd64-standard.iso: OK

sha256sum -c SHA256SUMS 2>&1 | grep -E 'OK|SUCESSO' 
# debian-live-8.7.1-amd64-standard.iso: OK


```
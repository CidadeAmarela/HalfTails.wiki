Welcome to the HalfTails wiki!

```

    # the document:
    wget -c http://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/debian-live-8.7.1-amd64-standard.iso
    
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
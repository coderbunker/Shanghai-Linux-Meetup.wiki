# this is a D R A F T !!!
- instruction shown here still have to be generalized
- also it's still grossly incomplete
## 1. get a raspbian image 
- and save it on your host

## 2. tweak the image file to be working in a virtual environment (qemu/kvm)

- `$ sudo mount ~/qemu_vms/2017-03-02-raspbian-jessie-lite.img -o loop,offset=70254592 /mnt`  
- `$ sudo nano ld.so.preload` (and comment out the line in there)  
- `$ cd /  `
- `$ sudo umount /mnt`  
- `$ qemu-system-arm -kernel kernel-qemu -cpu arm1176 -m 256 -M versatilepb -append "root=/dev/sda2 panic=1 $ rootfstype=ext4 rw" -drive "file=qemu_vms/2017-03-02-raspbian-jessie-lite.img,index=0,media=disk,format=raw" -nographic -vnc :0`  
  
## 3 access your virtual Raspberry Pi 

- from other terminal  
- `$ ssh coderbunker@inbunker.com -L 9999:localhost:9999`  
- `$ ssh coder@10.1.80.203 -L 9999:localhost:5900`
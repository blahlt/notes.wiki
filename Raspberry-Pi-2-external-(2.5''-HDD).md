1. Prijungiam diską per USB prie Raspberry Pi 2 ir paduodam papildomą maitinimą
![sata usb adapter cable](https://raw.githubusercontent.com/blahlt/notes/2f4c6a481e2895ade93ea2de35906afcfbdfe4c5/rpi2/img/satausbadaptercable.png)
2. Patikrinam ar matosi diskas (ten kur **/dev/sda1** tai 2.5 hdd):
```bash
pi@raspberrypi:~ $ sudo blkid
/dev/mmcblk0p1: LABEL="boot" UUID="9304-D9FD" TYPE="vfat" PARTUUID="7cead434-01"
/dev/mmcblk0p2: LABEL="rootfs" UUID="29075e46-f0d4-44e2-a9e7-55ac02d6e6cc" TYPE="ext4" PARTUUID="7cead434-02"
/dev/mmcblk0: PTUUID="7cead434" PTTYPE="dos"
/dev/sda1: LABEL="R80G" UUID="2A2C04B32C047BD7" TYPE="ntfs" PARTUUID="1e1a1e19-01"
pi@raspberrypi:~ $
```
3. Suformatuojam diską:
```bash
pi@raspberrypi:~ $ sudo fdisk -l # parodo diskų sąrašą
pi@raspberrypi:~ $ sudo mkfs.ext4 /dev/sda # suformatuojam diską į ext4
```
4. Padarom diskui mount:
```bash
pi@raspberrypi:~ $ sudo mkdir /mnt/pihdd # sukuriam /mnt/pihdd kataloga
pi@raspberrypi:~ $ sudo mount /dev/sda /mnt/pihdd # pri'mount'inam diską į /mnt/pihdd
```
5. Gaunam disko UUID
```bash
pi@raspberrypi:~ $ sudo blkid /dev/sda | awk -F'"' '{print $2}'
```
6. Padarom, kad diską pri'mount'intų automatiškai
```bash
pi@raspberrypi:~ $ sudo nano /etc/fstab
```
ir įrašom
```
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx /mnt/pihdd auto nosuid,nodev,nofail 0 0
```
, kur xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx yra disko UUID (PARTUUID netinka)

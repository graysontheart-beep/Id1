sudo mkdir -p /mnt/ps4
sudo mount -t ufs -o ufstype=ufs2,rw /dev/mapper/ps4hdd /mnt/ps4
sudo truncate -s 100G /mnt/ps4/home/games.img
sudo mkfs.ext4 -F /mnt/ps4/home/games.img
sudo mkdir -p /home/kali/Games
sudo mount -o loop /mnt/ps4/home/games.img /home/kali/Games
sudo chown -R kali:kali /home/kali/Games
echo '/dev/mapper/ps4hdd /mnt/ps4 ufs ufstype=ufs2,rw 0 0' | sudo tee -a /etc/fstab
echo '/mnt/ps4/home/games.img /home/kali/Games ext4 loop 0 0' | sudo tee -a /etc/fstab
mkdir -p /home/kali/Games/flatpak ~/.local/share
ln -sfn /home/kali/Games/flatpak ~/.local/share/flatpak
df -h /home/kali/Games




    sudo mkdir -p /mnt/ps4 && sudo mount -t ufs -o ufstype=ufs2,rw /dev/mapper/ps4hdd /mnt/ps4 && ls /mnt/ps4/home

https://www.google.com/url?sa=i&source=web&rct=j&url=https://github.com/blue0x1/ps4-multiboot/releases&ved=2ahUKEwi1mqrkq-KYAxUTSkEAHeJPNAUQy_kOegYIAgguEBw&opi=89978449&cd&psig=AOvVaw14mInSbhCjmq2oNuO6paO5&ust=1797868384161000

sudo apt update && sudo apt install -y flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org


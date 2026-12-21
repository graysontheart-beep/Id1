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

https://www.google.com/url?sa=i&source=web&rct=j&url=https://github.com/blue0x1/ps4-multiboot/releases

pl

cd ~/Downloads && sudo tar -xJf ps4-mesa.tar.xz -C / && sudo /opt/ps4-mesa/bin/ps4-mesa-enable




H="dl.flathub"; D="org"; flatpak remote-delete --force flathub; flatpak remote-add flathub "https://$H.$D/repo/flathub.flatpakrepo"
flatpak install -y flathub org.vinegarhq.Sober




cd ~/Downloads && sudo tar -xJf ps4-mesa.tar.xz -C / && sudo /opt/ps4-mesa/bin/ps4-mesa-enable



cd ~/Downloads && sudo tar -xJf ps4-mesa.tar.xz -C / && sudo /opt/ps4-mesa/bin/ps4-mesa-enable






cd ~/Downloads
sudo tar -xJf ps4-mesa.tar.xz -C /
sudo /opt/ps4-mesa/bin/ps4-mesa-enable
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
sudo apt update && sudo apt install -y flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org
flatpak install -y flathub org.vinegarhq.Sober
sudo reboot



H="dl.flathub"; D="org"; flatpak remote-delete --force flathub; flatpak remote-add flathub "https://$H.$D/repo/flathub.flatpakrepo"











R600_DEBUG=nodcc flatpak run io.github.CoderDayton.nightcap







cd ~/Downloads && sudo tar -xJf ps4-mesa.tar.xz -C / && sudo /opt/ps4-mesa/bin/ps4-mesa-enable








cd ~/Downloads && chmod +x *Nightcap*.AppImage && R600_DEBUG=nodcc ./*Nightcap*.AppImage











chmod +x Nightcap-x86_64.AppImage && R600_DEBUG=nodcc ./Nightcap-x86_64.AppImage













mkdir -p ~/.config/mocktail
cat << 'EOF' > ~/.config/mocktail/config.yaml
graphics:
  backend: opengl
  vsync: off
  frame_rate_limit: 60
fflags:
  DFIntTextureQualityOverride: 0
  FFlagTextureQualityOverrideEnabled: true
  FFlagDebugDisableDRS: false
  DFIntDebugDynamicRenderResolutionMinWidth: 960
  DFIntDebugDynamicRenderResolutionMinHeight: 540
  FIntRenderShadowIntensity: 0
  FFlagGlobalIllumination: false
  DFFlagDebugRenderForceTechnologyVoxel: true
EOF











curl -s https://githubusercontent.com | bash

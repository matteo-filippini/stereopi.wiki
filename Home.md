alcune cose utili:

- per far funzione la chiavetta tplink t2u sul rpi3CM bisogna mettere in /lib/firmware/mediatek il firmware http://anduin.linuxfromscratch.org/sources/linux-firmware/mediatek/mt7610u.bin
- connessione automatica wi-fi: in /etc/network/interfaces mettere  
auto wlan0  
iface wlan0 inet dhcp   
wpa-ssid {ssid}  
wpa-psk  {password}  
ps. se non trova la rete wifi blocca il client dhcp e non va neanche l'eth  
alternativamente editare /etc/wpa_supplicant/wpa_supplicant.conf
- cambiare grandezza swap file  
sudo nano /etc/dphys-swapfile  
sudo /etc/init.d/dphys-swapfile stop  
sudo /etc/init.d/dphys-swapfile start

installazione pacchetti utili: sudo apt install 
- python3-pip
- screen (screen -r per riprendere)

comandi utili
- sudo apt-get update && sudo apt-get upgrade
- df -h //spazio disco
- in python nomepacchetto.__version__
- /usr/local/include/opencv4/opencv2 //dir installazione opencv

OpenCV
- gtk ha bisogno del server X quindi da installare xserver-xorg e xinit  
- va avviato con startx & mettere anybody in /etc/X11/Xwrapper.config per poterlo avviare da ssh  
- opencv è stupido quindi bisogna specificare la variabile globale export DISPLAY=:0.0  

Compilare con CMake  
guardare qui https://docs.opencv.org/2.4/doc/tutorials/introduction/linux_gcc_cmake/linux_gcc_cmake.html  


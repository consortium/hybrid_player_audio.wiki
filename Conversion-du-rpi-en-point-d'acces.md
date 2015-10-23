accès pi
pi:fraise

http://linkme2.net/v7 

Initialisation du RPi
1.update la liste des paquets
sudo apt-get update
2. upgrade des applications
sudo apt-get upgrade
3. upgrade de la distribution
sudo apt-get dist-upgrade


Conversion du rpi en point d’accès
Références
http://raspberrypihq.com/how-to-turn-a-raspberry-pi-into-a-wifi-router/


http://sirlagz.net/2013/08/23/how-to-captive-portal-on-the-raspberry-pi/
* https://gist.github.com/sebastien/2da68e6c6032309cd056 
* http://www.pihomeserver.fr/2014/05/22/raspberry-pi-home-server-creer-hot-spot-wifi-captive-portal/




* Installation de hostapd, service qui au démarrage lancera le mini-router. Dans le Terminal taper (coller tout d’un coup + enter):
wget https://github.com/jenssegers/RTL8188-hostapd/archive/v1.1.tar.gz
tar -zxvf v1.1.tar.gz
cd RTL8188-hostapd-1.1/hostapd
sudo make
sudo make install
* Installer dnsmask qui va remplacer isc-dhcp
sudo apt-get install -y dnsmasq dnsutils

* Configurer le serveur DHCP dans le fichier de préférences dnsmask.conf. Dans le Terminal taper la commande:
sudo nano  /etc/dnsmasq.conf


Dans nano, ajouter les lignes suivantes à la fin:
address = /#/192.168.10.1
interface=wlan0 # To get dnsmasq to listen only on wlan0.
dhcp-range=192.168.10.10,192.168.10.120,255.255.255.0,12h # This sets the available range from 192.168.10.10 to 192.168.10.120


Attention, pour chaque Raspberry Pi, mettre une valeur d’address unique, par exemple: 192.168.11.0 / 192.168.12.0 / etc
À chaque fois, adapter la valeur de range commençant par 192.168.10
(le dernier chiffre de range définit le nombre d’utilisateurs pouvant se connecter, donc mettre un grand chiffre!)


   * Désactiver la clé wifi en tapant:
sudo ifdown wlan0


   * Dans le Terminal, ouvrir le fichier interfaces:
sudo nano /etc/network/interfaces
Dans la partie du fichier:
auto lo


iface lo inet loopback
iface eth0 inet dhcp


allow-hotplug wlan0


iface wlan0 inet static
 address 192.168.10.1
 netmask 255.255.255.0


#iface wlan0 inet manual
#wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf
#iface default inet dhcp


        changer la valeur d’address 192.168.10.1 selon la valeur définie précédemment pour option routers, par exemple 192.168.10.1


   * sudo nano /etc/hostapd/hostapd.conf
remplacer wifi dans la partie ssid=wifi par le nom de wifi que vous voulez (s’affichera dans le téléphone/ordinateur dans les réseaux wifi disponibles) et enlever le mot de passe en ajoutant un caractère # avant les lignes suivantes:


#wpa=3
#wpa_passphrase=YourPassPhrase
#wpa_key_mgmt=WPA-PSK
#wpa_pairwise=TKIP
#rsn_pairwise=CCMP


   * Réactiver la clé wifi en tapant:
sudo ifup wlan0


   * On teste le service:
sudo service isc-dhcp-server start
sudo service hostapd start


   * Pour terminer RPi2:
sudo update-rc.d hostapd enable 
sudo update-rc.d isc-dhcp-server enable


   * Pour terminer RPi1:
   * créer un fichier exécutable startup.sh dans le dossier startup, avec comme contenu:
/home/pi/startup/startup.sh
#!/bin/sh
ifdown wlan0
ifup wlan0
service isc-dhcp-server start
service hostapd start


   * rendre le fichier exécutable. Dans le Terminal taper:
sudo chmod 755 /home/pi/startup/startup.sh
   * ouvrir le crontab
sudo crontab -e
   * ajouter au fichier ouvert (à la fin) les lignes suivantes:
PATH=/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin
@reboot /home/pi/startup/startup.sh >> /home/pi/startup/startup.log 2>&1




Redirection automatique vers l’url de la page d’accueil


Documentation:
cf http://sirlagz.net/2013/08/23/how-to-captive-portal-on-the-raspberry-pi/ 




      * Installer un serveur lighttpd
apt-get install lighttpd








      * Générer une clé ssl, qui fait que ça fonctionne malgré tout:
sudo openssl req -newkey rsa:2048 -x509 -keyout server.pem -out server.pem -days 365 -nodes
cf https://www.engetsu-consulting.com/raspberry-pi-raspbian-rogue-access-point-ap-landing-page-captive-portal 


      * enlever le fichier par défaut index.lighttpd.html dans /var/www/
sudo rm /var/www/index.lighttpd.html


      * créer la page de vérification de connection iOS
dans /var/www/library/test/success.html
mettre cette page-ci: https://github.com/PirateBox-Dev/PirateBoxScripts_Webserver/blob/master/piratebox/piratebox/www/library/test/success.html 

      * and then
blabla




METTRE LES FICHIERS SUR LE SERVEUR!!!


      * Installer usb mount
sudo apt-get install usbmount


      * brancher la clé usb
      * utiliser l’interface ou les lignes de commandes, comme vous voulez!
      * Dans le Terminal, changer les autorisations d’accès au dossier /var/www/ (là où on met le site)
sudo adduser pi www-data
puis:
sudo chown www-data:www-data /var/www/
puis:
sudo chmod 775 /var/www


      * Rebooter le Raspberry
      * Copier les fichiers dans le dossier /var/www
      * C’est prêt!!!!










---------
Plus loin (histoires de pop-up etc)
https://gist.github.com/sebastien/2da68e6c6032309cd056
http://forum.piratebox.cc/read.php?9,8927
http://stackoverflow.com/questions/3615147/how-to-create-wifi-popup-login-page 
http://blog.erratasec.com/2010/09/apples-secret-wispr-request.html#.ViJyixOqqko 
https://groups.google.com/forum/#!msg/android-platform/ATSxh0kG7cc/niuBMs05ip0J
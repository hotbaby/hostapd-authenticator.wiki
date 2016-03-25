**1. Compile hostapd. <br>**
  # cp defconfig .config <br>
  # make <br>
  # make install <br><br>
**2. Config hostapd.conf. <br>**
  # cat hostapd.conf <br>
  interface=wlan0 <br>
  driver=nl80211 <br>
  hw_mode=g <br>
  channel=1 <br>
  ssid=radius <br><br>
  wpa=2 <br>
  wpa_key_mgmt=WPA-EAP <br>
  wpa_pairwise=CCMP <br><br>
  ieee8021x=1 <br>
  eapol_version=2 <br>
  eap_message=hello <br>
  own_ip_addr=192.168.100.1 <br>
  auth_server_addr=192.168.1.16 <br>
  auth_server_port=1812 <br>
  auth_server_shared_secret=password <br><br>
**3. Start hostapd.<br>**
  # hostapd -dd hostapd.conf
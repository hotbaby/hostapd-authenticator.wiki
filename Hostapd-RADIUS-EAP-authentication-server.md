**1. Modify .config for supporting radius.** <br>
  # cat .config <br>
  CONFIG_DRIVER_WIRED=y <br>
  CONFIG_DRIVER_NONE=y <br>
  CONFIG_EAP=y <br>
  CONFIG_EAP_MD5=y <br>
  CONFIG_EAP_TLS=y <br>
  CONFIG_EAP_MSCHAPV2=y <br>
  CONFIG_EAP_PEAP=y <br>
  CONFIG_EAP_GTC=y <br>
  CONFIG_EAP_TTLS=y <br>
  CONFIG_EAP_SIM=y <br>
  CONFIG_EAP_AKA=y <br>
  CONFIG_EAP_AKA_PRIME=y <br>
  CONFIG_EAP_PAX=y <br>
  CONFIG_EAP_PSK=y <br>
  CONFIG_EAP_PWD=y <br>
  CONFIG_EAP_SAKE=y <br>
  CONFIG_EAP_GPSK=y <br>
  CONFIG_EAP_GPSK_SHA256=y <br>
  CONFIG_EAP_FAST=y <br>
  CONFIG_WPS=y <br>
  CONFIG_WPS_UPNP=y <br>
  CONFIG_WPS_NFC=y <br>
  CONFIG_EAP_IKEV2=y <br>
  CONFIG_EAP_TNC=y <br>
  CONFIG_EAP_EKE=y <br>
  CONFIG_PKCS12=y <br>
  CONFIG_RADIUS_SERVER=y <br>
  CONFIG_IPV6=y <br>
  CONFIG_DRIVER_RADIUS_ACL=y <br><br>
**2. Recompile hostapd. <br>**
  # make <br>
  # make install <br><br>
**3. Config hostapd.conf. <br>**
  # cat hostapd.conf <br>
  interface=eth0 <br>
  eap_server=1 <br>
  eap_user_file=/etc/hostapd/hostapd.eap_user <br>
  ca_cert=/etc/hostapd/example.pem <br>
  server_cert=/etc/hostapd/example.pem <br>
  private_key=/etc/hostapd/example.pem <br>
  radius_server_clients=/etc/hostapd/hostapd.radius_clients <br>
  radius_server_auth_port=1812 <br><br>
**4. Config hostapd.eap_user. <br>**
  # cat hostapd.eap_user <br>
  \*	PEAP,TTLS,TLS <br>
  "user"      MSCHAPV2,GTC,PSK,PAX,SAKE,TTLS-PAP,TTLS-CHAP,TTLS-MSCHAP,MD5,TTLS-MSCHAPV2 "password" [2] <br><br>
**5. Config hostapd.radius_clients.<br>**
  # cat hostapd.radius_clients <br>
  0.0.0.0/0 	password <br><br>
**6. Start hostapd radius server. <br>**
  # hostapd -dd hostapd.conf
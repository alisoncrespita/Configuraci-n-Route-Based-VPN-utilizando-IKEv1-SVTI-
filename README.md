# Configuraci-n-Route-Based-VPN-utilizando-IKEv1-SVTI-
========================================================================
ALISON CAINES (MATRÍCULA 20241113) - ITLA
LABORATORIO: VPN SITE-TO-SITE IKEv1 BASADA EN ENRUTAMIENTO (SVTI)
========================================================================

------------------------------------------------------------------------
1. CONFIGURACIÓN EN ROUTER R2 (PEER 1 - SITIO 1)
------------------------------------------------------------------------
configure terminal

interface FastEthernet0/0
 ip address 192.168.12.2 255.255.255.0
 no shutdown

interface GigabitEthernet1/0
 ip address 10.11.13.1 255.255.255.128
 no shutdown
exit

ip route 0.0.0.0 0.0.0.0 192.168.12.1

crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14
exit

crypto isakmp key cisco123 address 192.168.13.3

crypto ipsec transform-set TS_ESP esp-aes 256 esp-sha256-hmac 
 mode tunnel
exit

crypto ipsec profile IPSEC_PROFILE
 set transform-set TS_ESP
exit

interface Tunnel0
 ip address 10.23.23.1 255.255.255.252
 tunnel source FastEthernet0/0
 tunnel destination 192.168.13.3
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile IPSEC_PROFILE
 no shutdown
exit

ip route 10.11.13.128 255.255.255.128 Tunnel0
end
write memory

------------------------------------------------------------------------
2. CONFIGURACIÓN EN ROUTER R3 (PEER 2 - SITIO 2)
------------------------------------------------------------------------
configure terminal

interface FastEthernet0/0
 ip address 192.168.13.3 255.255.255.0
 no shutdown

interface GigabitEthernet1/0
 ip address 10.11.13.129 255.255.255.128
 no shutdown
exit

ip route 0.0.0.0 0.0.0.0 192.168.13.1

crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14
exit

crypto isakmp key cisco123 address 192.168.12.2

crypto ipsec transform-set TS_ESP esp-aes 256 esp-sha256-hmac 
 mode tunnel
exit

crypto ipsec profile IPSEC_PROFILE
 set transform-set TS_ESP
exit

interface Tunnel0
 ip address 10.23.23.2 255.255.255.252
 tunnel source FastEthernet0/0
 tunnel destination 192.168.12.2
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile IPSEC_PROFILE
 no shutdown
exit

ip route 10.11.13.0 255.255.255.127 Tunnel0
end
write memory

------------------------------------------------------------------------
3. COMANDOS DE AUDITORÍA REQUERIDOS (IKEv1)
------------------------------------------------------------------------
show clock
show ip interface brief
show interface tunnel0
show crypto isakmp sa         # Estado esperado: QM_IDLE
show crypto ipsec sa
show ip route

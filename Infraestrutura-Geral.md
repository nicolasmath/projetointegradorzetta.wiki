Visão consolidada da infraestrutura implantada pela Zetta.
 
---
 
## Servidores
 
| Hostname | SO | Função | IP |
|----------|----|--------|----|
| Srv-FW-01 | Debian | Firewall / NAT / DNS (dnsmasq) | 192.168.20.1 |
| Srv-DC-01 | Windows Server 2025 | AD + DHCP | 192.168.20.10 |
| Srv-APP-01 | Debian | GLPI + WordPress | 192.168.20.20 |
| Srv-DB-01 | Debian | Banco de dados (MySQL) | 192.168.20.40 |
 
---
 
## Periféricos e rede
 
| Equipamento | IP | Observação |
|-------------|----|------------|
| Impressora | 192.168.20.50 | Reserva via dnsmasq |
| Access Point | 192.168.20.60 | Modo AP — SSID: Zetta_Corp |
| Estações de trabalho | DHCP .100–.200 | Distribuído pelo Windows Server |
| Dispositivo móvel | DHCP | Via Wi-Fi |
 
---
 
## Topologia
 
```
Internet (WAN)
      |
[Srv-FW-01 — Firewall / NAT / DNS]
  enp4s0 (WAN) / enp0s31f6 (LAN)
      |
[Switch Central]
      |
      |--- Srv-DC-01   192.168.20.10  Windows Server 2025 (AD + DHCP)
      |--- Srv-APP-01  192.168.20.20  Debian (GLPI + WordPress)
      |--- Srv-DB-01   192.168.20.40  Debian (MySQL)
      |--- Impressora  192.168.20.50
      |--- Access Point 192.168.20.60
      |         |
      |     [Wi-Fi — DHCP]
      |
      |--- Estações (DHCP .100–.200)
```
 
---
 
## Fluxo de dependências
 
```
Estações / Celular  ──► Srv-FW-01   (DNS e saída para internet)
Estações            ──► Srv-DC-01   (autenticação AD e DHCP)
Srv-APP-01          ──► Srv-DB-01   (MySQL — bancos do GLPI e WordPress)
Todos               ──► Srv-FW-01   (gateway padrão)
```
 
> O DNS de toda a rede é resolvido pelo **Srv-FW-01** via dnsmasq. O Windows Server não exerce função de DNS — o DHCP que ele distribui aponta o DNS para `192.168.20.1`.
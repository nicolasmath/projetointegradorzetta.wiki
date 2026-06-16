# Firewall Debian — NAT com duas NICs
 
Servidor Debian físico configurado como firewall/gateway NAT, distribuindo internet para o Windows Server via duas interfaces de rede.
 
---
 
## Visão geral
 
```
Roteador/Modem
      |
   enp4s0  (DHCP — obtém IP do roteador)
   Debian Firewall
   enp0s31f6 (IP fixo — 192.168.20.1)
      |
 Windows Server  (recebe IP via DHCP do dnsmasq)
```
 
---
 
## 1. Identificar as interfaces de rede
 
Antes de qualquer configuração, descubra os nomes das NICs:
 
```bash
ip link show
```
 
Exemplo de saída:
```
2: enp4s0: ...   ← WAN (cabo vindo do roteador)
3: enp0s31f6: ...   ← LAN (cabo indo para o Windows Server)
```
---
 
## 2. Configuração de rede
 
**Arquivo:** `/etc/network/interfaces`
 
```
auto lo
iface lo inet loopback
 
# WAN — conectada ao roteador (IP via DHCP)
auto enp4s0
iface enp4s0 inet dhcp
 
# LAN — conectada ao Windows Server
auto enp0s31f6
iface enp0s31f6 inet static
  address 192.168.20.1/24
```
 
Aplicar:
 
```bash
systemctl restart networking
```
 
---
 
## 3. Habilitar roteamento IP
 
**Arquivo:** `/etc/sysctl.conf`
 
```
net.ipv4.ip_forward=1
```
 
Aplicar sem reiniciar:
 
```bash
sysctl -p
```
 
---
 
## 4. Firewall — nftables
 
**Arquivo:** `/etc/nftables.conf`
 
```
#!/usr/sbin/nft -f
flush ruleset
 
table inet filter {
        chain input {
                type filter hook input priority filter; policy drop;
                policy drop;
                iif "lo" accept;
                ct state established,related accept;
                iif "enp0s31f6" ip protocol icmp icmp type echo-request accept;
                iif "enp4s0" tcp dport 22 accept;
                iif "enp0s31f6" tcp dport 22 accept;
                iif "enp0s31f6" tcp dport 53 accept;
                iif "enp0s31f6" udp dport 53 accept;
                iif "enp0s31f6" udp dport 67 accept;
                iif "enp0s31f6" tcp dport 19999 accept;
        }
        chain forward {
                type filter hook forward priority filter; policy drop;
                policy drop;
                ct state established,related accept;
                iif "enp0s31f6" tcp dport 53 ip daddr != 192.168.32.1 drop;
                iif "enp0s31f6" udp dport 53 ip daddr != 192.168.32.1 drop;
                iif "enp0s31f6" oif "enp4s0" ip protocol tcp tcp dport {80, 443} accept;
        }
        chain output {
                type filter hook output priority filter; policy accept;
        }
}
table ip nat {
  chain postrouting {
    type nat hook postrouting priority 100;
    policy accept;
    oif "enp4s0" masquerade;
  }
}

```
 
Aplicar e verificar:
 
```bash
systemctl restart nftables
nft list ruleset
```
 
---
 
## 5. DNS — dnsmasq | Blacklist
 
**Arquivo:** `/etc/dnsmasq.conf`
 
```
# LAN
interface=enp0s31f6
bind-interfaces
 
# DNS
server=8.8.8.8
server=8.8.4.4
cache-size=1000

# Blacklist
domain-needed
conf-file=/etc/dnsmasq.d/blacklist.conf
```

**Arquivo:** `/etc/dnsmasq.d/blacklist.conf`

```
# Lista negra (proibidos)
address=/netflix.com/0.0.0.0
address=/facebook.com/0.0.0.0
```

Habilitar e aplicar:
 
```bash
systemctl restart dnsmasq
```
 
---
 
## 6. Ordem de configuração
 
| Passo | Ação | Comando |
|-------|------|---------|
| 1 | Identificar NICs | `ip link show` |
| 2 | Configurar interfaces | editar `/etc/network/interfaces` |
| 3 | Reiniciar rede | `systemctl restart networking` |
| 4 | Habilitar forwarding | `sysctl -p` |
| 5 | Aplicar nftables | `systemctl restart nftables` |
| 6 | Subir dnsmasq | `systemctl restart dnsmasq` |
| 7 | Testar no Windows | `ipconfig /all` + `ping 8.8.8.8` |
 
---
 
## 7. Verificação e diagnóstico
 
### No Debian
 
```bash
# Verificar status dos serviços
systemctl status nftables
systemctl status dnsmasq
 
# Testar conectividade WAN
ping -c 3 8.8.8.8
 
# Testar interface LAN
ping -c 3 192.168.20.1
 
# Ver regras ativas do firewall
nft list ruleset
 
```
 
### No Windows Server
 
```cmd
# Ver IP recebido e gateway
ipconfig /all
 
# Testar conectividade
ping 8.8.8.8
ping 192.168.20.1
```
 
---
 
## 8. Erros comuns
 
| Sintoma | Causa provável | Solução |
|---------|---------------|---------|
| Windows não recebe IP | dnsmasq não está rodando ou interface errada | Verificar `systemctl status dnsmasq` e o campo `interface=` no conf |
| Windows recebe IP mas sem internet | NAT não está funcionando | Verificar `nft list ruleset` — checar chain `postrouting` e `forward` |
| Regras de nftables não aplicam | Erro de sintaxe no arquivo | Rodar `nft -c -f /etc/nftables.conf` para validar sem aplicar |
| IP `169.254.x.x` na WAN do Debian | Roteador não responde DHCP | Configurar IP estático na NIC_WAN |
| SSH bloqueado | Regra de input ausente | Adicionar `tcp dport 22 accept` na chain `input` |
 
---
 
## Referência rápida
 
```bash
# Reiniciar tudo de uma vez
systemctl restart networking nftables dnsmasq
 
# Verificar forwarding ativo
cat /proc/sys/net/ipv4/ip_forward   # deve retornar 1
 
# Testar sintaxe do nftables sem aplicar
nft -c -f /etc/nftables.conf
```
# Zetta — Suporte Técnico
 
> *Soluções tecnológicas e suporte em TI.*
 
Documentação técnica do Projeto Integrador desenvolvido pelo setor de **Suporte Técnico (Zetta)**, no curso de Redes de Computadores — Senac Tatuapé.
<hr>
<h2>Páginas</h2>
<ul>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/7.Sobre" target="_blank">Sobre a Empresa</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/2.Endere%C3%A7amento-e-Topologia" target="_blank">Endereçamento e Topologia</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/2.Endere%C3%A7amento-e-Topologia#:~:text=3.Firewall%20%E2%80%90%20Debian%2013" target="_blank">Firewall ‐ Debian 13</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/4.Windows-Server" target="_blank">Windows Server</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/5.Impressora-Compartilhada" target="_blank">Impressora Compartilhada</a></li>
</ul>
<hr>

## Equipe
 
| Integrantes | Função |
|-------------|--------|
| Nicolas e Anna | Scrum Master & Sysadmin Windows (AD, DHCP, GPO) |
| Gabriel M. e Sara | Sysadmin Linux & DevOps (GLPI, WordPress, MySQL) |
| Rafael e Levy | Engenheiro de Redes (Topologias e Packet Tracer) |
 
---
 
## Ambiente
 
| Servidor / Equipamento | IP | Função |
|------------------------|----|--------|
| Srv-FW-01 | 192.168.20.1 | Firewall / NAT / DNS |
| Srv-DC-01 | 192.168.20.10 | Active Directory + DHCP |
| Srv-APP-01 | 192.168.20.20 | GLPI + WordPress |
| Srv-DB-01 | 192.168.20.40 | MySQL |
| Impressora | 192.168.20.50 | Impressora compartilhada |
| Access Point | 192.168.20.60 | Wi-Fi — Zetta_Corp |
| Estações | DHCP .100–.200 | — |
 
> **DNS de toda a rede:** 192.168.20.1 (Srv-FW-01 / dnsmasq)
 
---
 
*Senac Tatuapé — Redes de Computadores*
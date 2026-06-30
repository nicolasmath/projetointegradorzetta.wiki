# Zetta — Suporte Técnico
 
> *Soluções tecnológicas e suporte em TI.*
 
Documentação técnica do Projeto Integrador desenvolvido pelo setor de **Suporte Técnico (Zetta)**, no curso de Redes de Computadores — Senac Tatuapé.
<hr>
<h2>Páginas</h2>
<ul>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/7.Sobre">Sobre a Empresa</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/2.Infraestrutura-Geral">Infraestrutura Geral</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/2.Endere%C3%A7amento-e-Topologia">Endereçamento e Topologia</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/2.Endere%C3%A7amento-e-Topologia#:~:text=3.Firewall%20%E2%80%90%20Debian%2013">Firewall ‐ Debian 13</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/5.-Java-%E2%80%90-Tomcat-e-MySQL-%E2%80%90-Debian-13">Java ‐ Tomcat e MySQL ‐ Debian 13</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/4.Windows-Server">Windows Server</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/5.Impressora-Compartilhada">Impressora Compartilhada</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/8.GLPI,-WordPress-&-Tomcat-%E2%80%90-Debian-13">GLPI, WordPress & Tomcat ‐ Debian 13</a></li>
<li><a href="https://github.com/nicolasmath/projetointegradorzetta/wiki/9.WordPress-%E2%80%94-Instala%C3%A7%C3%A3o-e-Configura%C3%A7%C3%A3o">WordPress — Instalação e Configuração</a></li>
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
| Deb-FW | 192.168.20.1 | Firewall / NAT / DNS |
| Win-SV | 192.168.20.10 | Active Directory + DHCP |
| Deb-FW-WP | 192.168.20.20 | GLPI + WordPress |
| Deb-FW-TC | 192.168.20.40 | MySQL + Tomcat |
| Printer | 192.168.20.30 | Impressora compartilhada |
| Access Point | 192.168.20.60 | Wi-Fi — Zetta |
| Estações | 192.168.20.X (100<=X<=200) | - |
 
> **DNS de toda a rede:** 192.168.20.1 (Deb-FW / Firewall)
 
---
 
*Senac Tatuapé — Redes de Computadores*
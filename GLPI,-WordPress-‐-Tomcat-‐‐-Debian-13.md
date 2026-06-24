# Linux Server — GLPI + WordPress + Tomcat
 
[← Home](https://github.com/nicolasmath/projetointegradorzetta/wiki)
 
**Responsáveis:** Gabriel M. e Sara  
**IP:** 192.168.20.20  
**Sistema Operacional:** Debian  
**Função:** GLPI (sistema de chamados), WordPress (aplicação web) e Apache Tomcat (aplicação Java Web) no mesmo servidor  
**Banco de dados:** MySQL no Srv-DB-01 (192.168.20.40)
 
---
 
## Fluxo geral do processo
 
```
Instalação do Debian
      ↓
Configuração de IP estático
      ↓
Instalação do Apache + PHP + módulos
      ↓
Instalação do Apache Tomcat
      ↓
Configuração de VirtualHosts (GLPI e WordPress)
      ↓
Instalação do GLPI — apontando para Srv-DB-01
      ↓
Instalação do WordPress — apontando para Srv-DB-01
      ↓
Deploy da aplicação Java Web (.war) no Tomcat
      ↓
Testes de acesso pelas estações
```
 
> Antes de iniciar, garantir que o **Srv-DB-01 (192.168.20.40)** já está configurado com os bancos `glpi` e `wordpress` criados. Ver [Banco de Dados — MySQL](https://github.com/nicolasmath/projetointegradorzetta/wiki/5.-Java-%E2%80%90-Tomcat-e-MySQL-%E2%80%90-Debian-13).
 
---
 
## 1. Configurar IP estático
 
```bash
nano /etc/network/interfaces
```
 
```
# The loopback network interface
auto lo
iface lo inet loopback 

# WAN - conecta ao senac (IP via DHCP) 
auto enp4s0
iface enp4s0 inet dhcp 

# LAN - conecta ao Windows Server
allow-hotplug enp0s31f6
iface enp0s31f6 inet static
address 192.168.20.1/24
```
 
```bash
systemctl restart networking
ip a show enp4s0
```
 
---
 
## 2. Instalar o Apache Tomcat 11
 
### Instalação via apt
 
```bash
apt install -y tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs
```
 
Verificar se o serviço subiu:
 
```bash
systemctl status tomcat11
```
 
Testar no navegador de qualquer estação:
 
```
http://192.168.20.20:8080
```
 
A página padrão do Tomcat deve aparecer confirmando que o serviço está ativo.
 
---
 
### Ativar o administrador do Tomcat
 
Para gerenciar o servidor (fazer deploy de `.war`, monitorar aplicações), é necessário ativar o usuário administrador no arquivo de configuração.
 
```bash
cd /etc/tomcat11
nano tomcat-users.xml
```
 
Localizar o bloco comentado no final do arquivo e substituir pelo seguinte, **antes** da tag `</tomcat-users>`:
 
```xml
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>
<user username="admin"
      password="123@senac"
      roles="manager-gui, admin-gui"/>
```
 
Salvar, sair e reiniciar o serviço:
 
```bash
systemctl restart tomcat11
systemctl status tomcat11
```
 
Acessar o painel de administração:
 
```
http://192.168.20.20:8080/manager/html
```
 
Inserir as credenciais configuradas (`admin` / `123@senac`). O painel Manager permite fazer upload e deploy de arquivos `.war` diretamente pelo navegador.
 
> Para o processo completo de deploy da aplicação Java Web, ver [Aplicação Java Web — Deploy Tomcat](https://github.com/nicolasmath/projetointegradorzetta/wiki/5.-Java-%E2%80%90-Tomcat-e-MySQL-%E2%80%90-Debian-13).
 
---
 
## 3.
 
# ...?Continua?...
# Servidor de Aplicação Java — Web Fullstack
 
[← Home](Home)
 
**Data:** 25, 26, 27 e 28 de maio de 2026  
**Responsáveis:** Gabriel M. e Sara  
**Servidor:** Srv-APP-01 — Debian (192.168.20.20)  
**Stack:** Java + Apache Tomcat 11 + MySQL + Eclipse IDE + MySQL Workbench
 
---
 
## Fluxo geral do processo
 
```
Atualizar o sistema
      ↓
Instalar o Java (default-jdk)
      ↓
Instalar o Apache Tomcat 11
      ↓
Ativar usuário administrador do Tomcat
      ↓
Instalar o MySQL Server no Debian
      ↓
Configurar segurança e criar usuário dba
      ↓
Conectar via MySQL Workbench (Windows)
      ↓
Criar banco de dados da aplicação
      ↓
Restaurar dump (Data Import/Restore)
      ↓
Importar e configurar projeto no Eclipse IDE
      ↓
Exportar como .war e fazer deploy no Tomcat
      ↓
Testar acesso via navegador
```
 
---
 
## 1. Instalação do Java
 
Atualizar a lista de pacotes e instalar o JDK:
 
```bash
apt update
apt install default-jdk
```
 
Verificar a instalação:
 
```bash
java -version    # Java Runtime — executa aplicações Java
javac -version   # Compilador Java
```
 
---
 
## 2. Instalação do Apache Tomcat 11
 
Servidor web Java livre e amplamente utilizado para hospedagem e execução de aplicações web.
 
```bash
apt install tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs
```
 
Verificar o serviço:
 
```bash
systemctl status tomcat11
```
 
Testar no navegador:
 
```
http://192.168.20.20:8080
```
 
---
 
## 3. Ativar o administrador do Tomcat
 
### Fazer backup e editar o arquivo de usuários
 
```bash
cd /etc/tomcat11
ls
cp tomcat-users.xml tomcat-users.xml.bkp
nano tomcat-users.xml
```
 
O arquivo `tomcat-users.xml` controla os usuários e permissões de acesso ao painel do Tomcat.
 
Localizar o bloco comentado e ativar o usuário administrador, adicionando **antes** de `</tomcat-users>`:
 
```xml
<user username="admin" password="123@senac" roles="manager-gui,admin-gui"/>
```
 
Salvar, sair e reiniciar o serviço:
 
```bash
systemctl restart tomcat11
systemctl status tomcat11
```
 
### Acessar o painel de gerenciamento
 
```
http://192.168.20.20:8080/manager/html
```
 
Fazer login com `admin` / `123@Senac`.
 
---
 
## 4. Instalação do MySQL Server no Debian
 
### Baixar e configurar o repositório oficial
 
Acessar `mysql.com` → Downloads → **MySQL Community Edition** → **MySQL APT Repository**.
 
Copiar o link do botão "No thanks, just start my download" e executar no Debian:
 
```bash
wget https://dev.mysql.com/get/mysql-apt-config_0.8.39-1_all.deb
```
 
Instalar o gnupg (necessário para verificar a assinatura do pacote):
 
```bash
apt install gnupg
```
 
Instalar o pacote de configuração do repositório:
 
```bash
dpkg -i mysql-apt-config_0.8.39-1_all.deb
```
 
No menu de configuração exibido, manter a opção padrão e confirmar.
 
Atualizar a lista de pacotes e instalar o MySQL:
 
```bash
apt update
apt install mysql-server
```
 
Definir a senha do root durante a instalação quando solicitado.
 
Verificar a versão instalada:
 
```bash
mysql -V
```
 
### Configuração de segurança
 
```bash
mysql_secure_installation
```
 
Responder conforme abaixo:
 
| Pergunta | Resposta |
|----------|----------|
| Nível de validação de senha | 2 (forte) |
| Definir nova senha do root | 123@Senac |
| Remover usuários anônimos | y |
| Desabilitar login root remoto | y |
| Remover banco de teste | y |
| Recarregar tabelas de privilégios | y |
 
### Criar usuário de administração remota
 
Acessar o MySQL como root:
 
```bash
mysql -u root -p
```
 
Executar os comandos:
 
```sql
create user 'dba'@'%' identified by '123@Senac';
grant all privileges on *.* to 'dba'@'%';
flush privileges;
```
 
Sair do MySQL:
 
```
CTRL + D
```
 
O usuário `dba` com acesso de qualquer IP (`%`) permite a conexão remota pelo MySQL Workbench.
 
---
 
## 5. MySQL Workbench (Windows)
 
Instalar o **MySQL Workbench** no Windows para gerenciar remotamente o banco de dados do servidor Debian.
 
Download: `mysql.com` → MySQL Community Edition → **MySQL Workbench**
 
### Criar a conexão
 
```
Clicar no botão +
Nome da conexão: Debian
Hostname: 192.168.20.20
Usuário: dba
Porta: 3306
→ OK
```
 
Ao acessar a conexão, inserir a senha `123@Senac` quando solicitado.
 
### Criar o banco da aplicação
 
Na aba **Query 1**, executar:
 
```sql
show databases;
create database agenda;
show databases;
use agenda;
```
 
### Restaurar o dump (Data Import/Restore)
 
```
Administration → Data Import/Restore
→ Import from Self-Contained File
→ [...] selecionar: Dump20260527.sql
   (localizado dentro da pasta agenda no workspace)
→ Start Import
```
 
Após a importação, clicar em **Refresh** nos Schemas para confirmar as tabelas restauradas.
 
### Criar a tabela contatos manualmente
 
O dump original não continha a tabela `contatos`, o que causava erro na aplicação. Solução aplicada:
 
```sql
CREATE TABLE contatos (
    idcon  INT          NOT NULL AUTO_INCREMENT,
    nome   VARCHAR(100) NOT NULL,
    fone   VARCHAR(30)  NOT NULL,
    email  VARCHAR(150),
    PRIMARY KEY (idcon)
);
```
 
Verificar:
 
```sql
show tables;
select * from contatos;
```
 
---
 
## 6. Eclipse IDE — Configuração e Export
 
### Copiar o projeto para o workspace
 
```
C:\Usuários\<seu usuário>\workspace
```
 
Colar a pasta `Agenda` dentro do diretório `workspace`.
 
### Abrir a perspectiva Java EE
 
```
Window → Perspective → Open Perspective → Other → Java EE
```
 
### Importar o projeto
 
```
File → Import → General → Existing Projects into Workspace
→ Browse → selecionar a pasta workspace
→ Marcar o projeto Agenda → Finish
```
 
### Configurar a conexão com o banco em DAO.java
 
```
Java Resources → model → DAO.java
```
 
Alterar as credenciais de conexão:
 
```java
private String driver   = "com.mysql.cj.jdbc.Driver";
private String url      = "jdbc:mysql://192.168.20.20:3306/agenda?useTimezone=true&serverTimezone=UTC";
private String user     = "dba";
private String password = "123@Senac";
```
 
Salvar tudo: **Ctrl + Shift + S**
 
### Exportar como arquivo WAR
 
```
Botão direito no projeto Agenda
→ Export → WAR File
→ Destination: agenda.war
→ Finish
```
 
---
 
## 7. Deploy no Apache Tomcat
 
Acessar o painel Manager:
 
```
http://192.168.20.20:8080/manager/html
```
 
Localizar a seção **WAR file to deploy**:
 
```
Select WAR file to upload → escolher: agenda.war → Deploy
```
 
O Tomcat publica a aplicação automaticamente. Testar o acesso:
 
```
http://192.168.20.20:8080/agenda
```
 
---
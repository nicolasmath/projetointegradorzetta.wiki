## Fluxo geral do processo
 
```
Instalação do MySQL
      ↓
Criação do banco de dados e usuário WordPress
      ↓
Instalação do PHP + phpMyAdmin
      ↓
Download e descompactação do WordPress
      ↓
Limpeza do diretório html e sincronização dos arquivos
      ↓
Ajuste de permissões e configuração de memória PHP
      ↓
Configuração do WordPress no navegador
      ↓
Acesso ao painel administrativo
```
 
---
 
## Pré-requisito — LAMP
 
O WordPress exige o ambiente **LAMP** instalado e funcional:
 
| Componente | Função |
|------------|--------|
| **L**inux | Sistema operacional (Debian) |
| **A**pache | Servidor web |
| **M**ySQL | Banco de dados |
| **P**HP | Linguagem de processamento server-side |
 
---
 
## 1. Instalação do MySQL
 
```bash
apt install mysql-server
systemctl status mysql
```
 
Executar o script de segurança e aceitar todas as configurações, alterando a senha quando solicitado:
 
```bash
mysql_secure_installation
```
 
Acessar o console do MySQL:
 
```bash
mysql -u root -p
```
 
> Atalhos úteis dentro do console MySQL:  
> `CTRL + L` — limpa o terminal  
> `CTRL + D` — sai do console
 
### Criar o banco de dados
 
```sql
create database wordpress;
show databases;
```
 
### Criar o usuário e conceder permissões
 
```sql
create user 'admin'@'localhost' identified by '123@Senac';
```
 
> `@'localhost'` significa que este usuário administra o banco de dados **localmente**, ou seja, apenas conexões originadas do próprio servidor são permitidas.
 
```sql
grant all privileges on wordpress.* to 'admin'@'localhost';
flush privileges;
```
 
Verificar as permissões concedidas:
 
```sql
select User, Db, Host from mysql.db;
```
 
Sair do console:
 
```
CTRL + D
```
 
---
 
## 2. Instalação do PHP e phpMyAdmin
 
```bash
apt install php phpmyadmin
```
 
> **Atenção!** Durante a instalação será exibida uma tela de seleção de servidor web.  
> Usar `SPACE` para marcar **apache2**, depois `TAB` e `ENTER` para confirmar.
 
Após a instalação, reiniciar o Apache:
 
```bash
systemctl restart apache2
```
 
Verificar a versão do PHP:
 
```bash
php -v
```
 
### Acessar o phpMyAdmin
 
No navegador da máquina real:
 
```
http://192.168.20.20/phpmyadmin
```
 
> **O que é phpMyAdmin?** Ferramenta para administrar o banco de dados via web — permite criar tabelas, executar queries e gerenciar usuários sem precisar do terminal.
 
---
 
## 3. Download e instalação do WordPress
 
> **Diferença entre `apt` e `wget`:**  
> `apt` instala pacotes direto do repositório oficial do Debian — como a loja de aplicativos do smartphone.  
> `wget` faz o download de um arquivo pela internet, de qualquer URL.
 
### Passo 1 — Download
 
```bash
cd /var/www
wget https://wordpress.org/latest.tar.gz
```
 
### Passo 2 — Descompactação
 
```bash
tar -xzvf latest.tar.gz
```
 
### Passo 3 — Limpeza do diretório html
 
```bash
cd html
rm index.html
cd ..
pwd
# /var/www
```
 
### Passo 4 — Sincronizar os arquivos WordPress no diretório html
 
```bash
rsync -avP wordpress/ /var/www/html
```
 
### Passo 5 — Ajustar permissões
 
```bash
cd html
ls -l
```
 
> **Atenção!** É necessário mudar as permissões de todos os arquivos para o usuário do Apache (`www-data`):
 
```bash
chown -R www-data:www-data /var/www/html
```
 
> `chown` — **ch**ange **own**er — muda o dono dos arquivos/diretórios.
 
---
 
## 4. Ajuste de memória do PHP
 
O aumento do limite de memória evita erros durante a instalação de temas, plugins e importação de conteúdos — especialmente em projetos de e-commerce.
 
```bash
cd /etc/php
ls
cd 8.4        # entrar na versão atual do PHP (em 02/06/2026)
cd apache2
ls
```
 
Fazer backup e editar o arquivo de configuração:
 
```bash
cp php.ini php.ini.bkp
nano php.ini
```
 
> `php.ini` — arquivo de configuração do PHP.
 
Localizar `memory_limit` (usar `CTRL + W` para buscar) e alterar de `128M` para `512M`:
 
```
memory_limit = 512M
```
 
Salvar, sair e reiniciar o Apache:
 
```bash
systemctl restart apache2
```
 
---
 
## 5. Configuração do WordPress no navegador
 
Acessar no navegador:
 
```
http://192.168.20.20
```
 
### Dados do banco de dados
 
| Campo | Valor |
|-------|-------|
| Nome do banco de dados | wordpress |
| Nome do usuário | admin |
| Senha | 123@Senac |
| Servidor do banco de dados | localhost |
| Prefixo da tabela | wp_ |
 
Clicar em **Enviar**.
 
### Configuração do site
 
| Campo | Valor |
|-------|-------|
| Título do site | infranet |
| Nome do usuário | admin |
| Senha | 123@Senac |
| E-mail | (e-mail do administrador) |
| Visibilidade para mecanismos de busca | ✅ Assinalar (habilitar para a aula) |
 
Clicar em **Instalar WordPress**.

![painel-wordpress.png](https://github.com/nicolasmath/projetointegradorzetta/blob/main/painel-wordpress.png)
 
### Painel administrativo
 
Após a instalação, autenticar-se para acessar o painel:
 
```
http://192.168.20.20/wp-admin
```
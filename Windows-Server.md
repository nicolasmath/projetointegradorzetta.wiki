
[[← Home](https://github.com/nicolasmath/projetointegrador-hair-hi-tech/wiki)]

**Responsáveis:** Nicolas e Anna  
**IP:** 192.168.20.10  
**Sistema Operacional:** Windows Server 2025

---

## Fluxo geral do processo

```
Instalação do SO
      ↓
Configuração de IP estático
      ↓
Instalação do AD DS
      ↓
Promoção a Controlador de Domínio
      ↓
Configuração do DNS interno
      ↓
Configuração do escopo DHCP
      ↓
Criação de OUs, usuários e grupos
      ↓
Criação e aplicação de GPOs
      ↓
Ingresso das estações no domínio
```

---

## 1. Configurar IP estático

Antes de instalar qualquer serviço, definir o IP fixo:

```
Painel de Controle > Rede e Internet > Central de Rede
> Alterar as configurações do adaptador > Propriedades > IPv4

IP:          192.168.20.10
Máscara:     255.255.255.0
Gateway:     192.168.20.1
DNS:         127.0.0.1  (aponta para si mesmo após instalar o DNS)
```

---

## 2. Instalar o Active Directory Domain Services

Abrir o **Server Manager** e seguir:

```
Gerenciar > Adicionar Funções e Recursos
> Instalação baseada em função
> Selecionar o servidor local
> Marcar: Active Directory Domain Services
> Instalar
```

Após a instalação, clicar na notificação amarela e selecionar **Promover este servidor a controlador de domínio**.

```
Adicionar nova floresta
Nome do domínio raiz: zetta.local

Nível funcional da floresta: Windows Server 2016 (ou superior)
Marcar: Servidor DNS
Marcar: Catálogo Global

Senha DSRM: [definir senha forte]
> Instalar (o servidor reiniciará automaticamente)
```

---

## 3. Verificar o DNS

Após reiniciar, o DNS já estará instalado e apontando para `zetta.local`. Verificar no **Gerenciador DNS**:

```
Ferramentas > DNS
> Zonas de pesquisa direta > zetta.local
  Deve conter: registro A do próprio servidor (192.168.20.10)

> Zonas de pesquisa inversa
  Criar zona para 192.168.20.x se ainda não existir
```

Adicionar registro A para os servidores Linux:

```
Zona zetta.local > Novo Host (A)
Nome: glpi        IP: 192.168.20.20
Nome: web         IP: 192.168.20.30
```

---

## 4. Configurar o escopo DHCP

```
Ferramentas > DHCP
> IPv4 > Novo Escopo

Nome do escopo: LAN_Zetta
IP inicial:     192.168.20.100
IP final:       192.168.20.200
Máscara:        255.255.255.0

Exclusões: (nenhuma — os IPs fixos já estão fora do range)

Opções do escopo:
  003 Roteador:   192.168.20.1
  006 Serv. DNS:  192.168.20.10
  015 Domínio:    zetta.local

> Ativar escopo
```

Autorizar o servidor DHCP no AD:

```
DHCP > Clique direito no servidor > Autorizar
```

---

## 5. Criar estrutura no Active Directory

Abrir **Usuários e Computadores do Active Directory**:

### Unidades Organizacionais (OUs)

```
zetta.local
├── OU: Escritorio
│   ├── OU: TI
│   ├── OU: Administrativo
│   └── OU: Recepcao
└── OU: Servidores
```

### Grupos

```
Novo Grupo > GRP_TI         (Segurança, Domínio Local)
Novo Grupo > GRP_ADM        (Segurança, Domínio Local)
Novo Grupo > GRP_RECEPCAO   (Segurança, Domínio Local)
```

### Usuários (exemplos)

```
Nome: nicolas.admin   OU: TI           Grupo: GRP_TI
Nome: anna.admin      OU: TI           Grupo: GRP_TI
Nome: usuario.adm     OU: Administrativo  Grupo: GRP_ADM
Nome: recepcao01      OU: Recepcao     Grupo: GRP_RECEPCAO
```

---

## 6. Criar e aplicar GPOs

Abrir o **Gerenciamento de Política de Grupo**:

### GPO: Mapear impressora

```
Novo GPO > GPO_Impressora_Rede
> Editar > Configuração do Usuário
  > Preferências > Configurações do Windows > Impressoras
  > Nova impressora TCP/IP
  IP da impressora: 192.168.20.50
  Marcar: Definir como padrão

Vincular a GPO à OU: Escritorio
```

### GPO: Restrições básicas de segurança

```
Novo GPO > GPO_Seguranca_Basica
> Editar > Configuração do Computador
  > Políticas > Configurações do Windows > Configurações de Segurança
  > Política de Conta > Política de Senha
    Tamanho mínimo da senha: 8 caracteres
    Complexidade: Habilitada
    Duração máxima: 90 dias

Vincular a GPO à OU: Escritorio
```

---

## 7. Ingressar estações no domínio

Em cada estação de trabalho (Windows 10/11):

```
Painel de Controle > Sistema > Alterar configurações
> Membro de: Domínio
> Digitar: zetta.local
> Inserir credenciais de administrador do domínio
> Reiniciar
```

Verificar no AD se o computador apareceu em **Computers** — mover para a OU correspondente.

---

## Evidências obrigatórias

- Screenshot do AD com OUs, usuários e grupos criados
- Screenshot do escopo DHCP ativo com IPs concedidos
- Screenshot das GPOs vinculadas às OUs
- Teste de login com usuário de domínio em ao menos uma estação

## Fluxo do Processo

```
Conectar impressora ao switch → Acessar painel web → Configurar IP fixo → Reservar no dnsmasq do firewall → Adicionar nas estações via IP → Mapear via GPO → Testar impressão
```

---

## Passo 1 — Configurar IP Fixo via Painel Web

1. Conectar a impressora ao switch da rede interna
2. Verificar o IP atual da impressora (pelo display ou via DHCP inicial)
3. De qualquer estação na rede, abrir o navegador e acessar o IP da impressora
4. No painel web, localizar as configurações de rede e definir:
   - IP fixo: `192.168.20.50`
   - Máscara de sub-rede: `255.255.255.0`
   - Gateway padrão: `192.168.20.1`

A partir deste momento, a impressora responde exclusivamente neste IP fixo.

---

## Passo 2 — Reservar IP no Dnsmasq (Firewall Linux)

No servidor Debian que atua como firewall, identificar o MAC address da impressora:

```bash
arp -a | grep 192.168.20.50
```

Anotar o endereço MAC (ex: `aa:bb:cc:dd:ee:ff`) e adicionar a reserva:

```bash
nano /etc/dnsmasq.conf
```

Acrescentar a linha:
```
dhcp-host=aa:bb:cc:dd:ee:ff,192.168.20.50
```

Aplicar a alteração:
```bash
systemctl restart dnsmasq
```

Isso garante que o IP .50 fique permanentemente associado à impressora, mesmo que o DHCP do Windows Server esteja gerenciando as estações.

---

## Passo 3 — Adicionar Impressora nas Estações Windows

O método dispensa a instalação manual de drivers — o Windows detecta e instala automaticamente.

1. Abrir **Configurações → Dispositivos → Impressoras e scanners**
2. Clicar em **Adicionar impressora ou scanner**
3. Selecionar **"A impressora que eu quero não está listada"**
4. Escolher **"Adicionar uma impressora usando um endereço IP ou nome de host"**
5. Avançar e preencher:
   - Tipo de dispositivo: **Dispositivo TCP/IP**
   - Nome do host ou endereço IP: `192.168.20.50`
6. Avançar — o Windows localiza a impressora e instala o driver via Windows Update automaticamente
7. Definir um nome amigável (ex: "Impressora Zetta") e concluir

---

## Passo 4 — Mapeamento Automático via GPO

No Windows Server, a GPO já configurada (ver página [Windows Server](Windows-Server)) mapeia a impressora para todas as estações do domínio `zetta.local`.

A GPO está vinculada à OU `Zetta → Estacoes` e executa no logon do usuário, garantindo que a impressora apareça automaticamente sem intervenção manual.

---

## Passo 5 — Teste de Impressão

### De uma estação Windows
1. Abrir qualquer documento ou o Bloco de Notas
2. Arquivo → Imprimir
3. Selecionar "Impressora Zetta"
4. A página de teste deve sair corretamente

### De um smartphone conectado ao Wi-Fi Zetta_Corp
1. Abrir um documento ou página web
2. Compartilhar → Imprimir
3. Selecionar a impressora de rede
4. Confirmar a impressão

---
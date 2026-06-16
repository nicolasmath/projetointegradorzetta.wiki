<html>
<body>
<p><strong>Responsáveis:</strong> Rafael e Levy<br>
<strong>Ferramenta:</strong> Cisco Packet Tracer<br>
<strong>Subrede:</strong> 192.168.20.0/24</p>
<hr>

![alt](https://github.com/nicolasmath/projetointegradorzetta/blob/main/Topologia.png)

<h2>Plano de Endereçamento IP</h2>

Equipamento / Serviço | IP | Interface | Função
-- | -- | -- | --
Gateway / Firewall | 192.168.20.1 | Gig0/0/1 | Roteamento de borda e segurança
Windows Server | 192.168.20.10 | FE0 | AD, DNS e escopo DHCP
Linux Server (GLPI) | 192.168.20.20 | FE0 | Sistema de chamados técnicos
Linux Server (Web/Wiki) | 192.168.20.30 | FE0 | Aplicação web corporativa
Impressora de Rede | 192.168.20.50 | FE0 | Impressora compartilhada
Access Point (Wi-Fi) | 192.168.20.60 | Port 0 | Sinal sem fio — SSID: HairHiTech_Corp
Estações de Trabalho | DHCP (.100–.200) | FE0 / Dynamic | IPs distribuídos pelo Windows Server


<hr>
<h3>4. Configurar o Access Point</h3>
<p>Na aba <strong>Config</strong> do Access Point:</p>
<ul>
<li>SSID: <code>Zetta</code></li>
<li>Autenticação: WPA2-PSK</li>
<li>Senha: definida pelo grupo</li>
</ul>
<hr>
<h3>5. Validar conectividade</h3>
<p>A partir de um PC cliente, abrir o <strong>Command Prompt</strong> e testar:</p>
<pre><code>ping 192.168.20.1     (gateway)
ping 192.168.20.10    (Windows Server)
ping 192.168.20.20    (GLPI)
ping 192.168.20.30    (Web)
ping 192.168.20.50    (Impressora)
</code></pre>
<p>Para testar o servidor web, abrir o <strong>Web Browser</strong> de um PC cliente e acessar:</p>
<pre><code>http://192.168.20.30
</code></pre>
<hr>
<h2>Arquivo do projeto</h2>
<p>O arquivo <code>.pkt</code> da topologia está disponível em <a href="https://github.com/nicolasmath/projetointegrador-hair-hi-tech/blob/main/Topologia%201.pkt" target="_blank">Topologia</a> no repositório.
Versão mínima recomendada: <strong>Cisco Packet Tracer 8.x</strong></p></body></html><!--EndFragment-->
</body>
</html>

## Topologia lógica


![alt](https://github.com/nicolasmath/projetointegrador-hair-hi-tech/blob/main/Topologia.png)

---

## Processo de configuração no Packet Tracer

### 1. Montar a topologia física

Adicionar os seguintes dispositivos ao canvas:
- 1 roteador (Gateway/Firewall) — `Gig0/0/1` voltada para a LAN
- 1 switch central
- 1 servidor Windows
- 2 servidores Linux
- 1 impressora genérica
- 1 Access Point
- Estações de trabalho (mínimo 2 PCs para teste)

Conectar todos os dispositivos ao switch com cabos copper straight-through. Conectar o roteador ao switch com cabo copper straight-through na interface LAN.

---

### 2. Configurar o Gateway (Roteador)

Acessar o roteador via CLI no Packet Tracer:

```
Router> enable
Router# configure terminal
Router(config)# interface GigabitEthernet0/0/1
Router(config-if)# ip address 192.168.20.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# ip routing
Router(config)# end
Router# write memory
```

---

### 3. Configurar IPs estáticos nos servidores

Em cada servidor, acessar a aba **Desktop > IP Configuration** e preencher:

| Servidor | IP | Máscara | Gateway | DNS |
|----------|----|---------|---------|-----|
| Windows Server | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 | 192.168.20.10 |
| Linux GLPI | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 | 192.168.20.10 |
| Linux Web | 192.168.20.30 | 255.255.255.0 | 192.168.20.1 | 192.168.20.10 |
| Impressora | 192.168.20.50 | 255.255.255.0 | 192.168.20.1 | 192.168.20.10 |
| Access Point | 192.168.20.60 | 255.255.255.0 | 192.168.20.1 | 192.168.20.10 |
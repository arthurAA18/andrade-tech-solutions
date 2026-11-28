# SRV-01 – serviços de rede

Servidor (Server-PT) em **192.168.10.2/28**, VLAN 10, gateway 192.168.10.1. Os serviços são configurados na aba *Services* do Packet Tracer, e não por linha de comando.

## DHCP

| VLAN | Pool | Primeiro IP | Máx. de usuários | Faixa | Gateway entregue |
|---|---|---|---|---|---|
| 10 - TI | serverPool | 192.168.10.3 | 11 | .3 a .13 | 192.168.10.1 |
| 20 - RH | RH | 192.168.10.18 | 10 | .18 a .27 | 192.168.10.17 |
| 30 - FINANCEIRO | FINANCEIRO | 192.168.10.34 | 10 | .34 a .43 | 192.168.10.33 |
| 40 - WIFI | WIFI | 192.168.10.50 | 10 | .50 a .59 | 192.168.10.49 |

- Máscara dos quatro pools: 255.255.255.240 (/28). DNS entregue: 192.168.10.2.
- O pool da VLAN 10 mantém o nome padrão do Packet Tracer, `serverPool`.
- As VLANs 20, 30 e 40 chegam ao servidor pelo relay do RTR-01 (`ip helper-address 192.168.10.2`). A VLAN 10 não precisa de relay, porque está no mesmo domínio de broadcast do servidor.

## Outros serviços

| Serviço | Configuração |
|---|---|
| DNS | Registro A: `www.andradetech.local` → 192.168.10.2 |
| HTTP | Página institucional do projeto (VLANs, serviços, segurança e resiliência) |
| TFTP | Recebe os backups das configurações do RTR-01, SW-01 e SW-02 |
| Syslog | Recebe os logs do RTR-01, SW-01 e SW-02 |
| NTP | Fonte de horário do RTR-01, SW-01 e SW-02 (sem autenticação) |

## WEB-INTERNET (Internet simulada)

Servidor web em **198.51.100.10/24**, gateway 198.51.100.1 (ISP-01). Mostra uma página com o caminho do pacote até a Internet simulada. Os endereços 203.0.113.0/30 e 198.51.100.0/24 vêm das faixas de documentação da RFC 5737.

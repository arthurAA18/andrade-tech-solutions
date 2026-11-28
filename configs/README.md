# Configurações

Configuração ativa (`running-config`) exportada do laboratório final, no Cisco Packet Tracer 9.0.

| Arquivo | Equipamento | Observação |
|---|---|---|
| [RTR-01.cfg](RTR-01.cfg) | Roteador Cisco 1941 | Subinterfaces 802.1Q, relay DHCP, ACLs `ACL-RH-IN`, `ACL-FIN-IN` e `ACL-WIFI-IN`, NAT/PAT e SSH |
| [ISP-01.cfg](ISP-01.cfg) | Provedor simulado (Cisco 1941) | Configuração simplificada: `line vty 0 4` com `login` e sem senha. Representa a Internet e está fora do escopo de proteção |
| [SW-01.cfg](SW-01.cfg) | Switch Cisco 2960 | Raiz do spanning tree (prioridade 4096), EtherChannel LACP, port security, PortFast e BPDU Guard |
| [SW-02.cfg](SW-02.cfg) | Switch Cisco 2960 | Prioridade 8192, EtherChannel LACP e port security. Sem `service password-encryption` |
| [SRV-01_servicos.md](SRV-01_servicos.md) | Servidor | DHCP, DNS, HTTP, TFTP, Syslog e NTP (configurados pela interface gráfica) |
| [AP-01_wifi.md](AP-01_wifi.md) | Access point | SSID, WPA2-PSK/AES e canal (a chave não é publicada) |

## O que foi alterado na exportação

- As senhas foram trocadas por `<SENHA_ENABLE>` (comando `enable secret`) e `<SENHA_ADMIN>` (usuário `admin`). Troque os marcadores antes de colar a configuração em um equipamento.
- As linhas `!` repetidas e o número de série simulado do equipamento foram omitidos.
- O restante é a configuração como estava no laboratório. No SW-01, as portas Fa0/6, Fa0/11 e Fa0/16 guardam o port security das estações 05 de cada setor, que hoje estão no SW-02: é uma configuração residual, sem efeito no funcionamento. Na subinterface `g0/0.99` do RTR-01 há um `ip helper-address` também residual.

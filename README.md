# Andrade Tech Solutions

Laboratório de rede corporativa montado no **Cisco Packet Tracer 9.0**: uma empresa fictícia com cinco VLANs, roteamento entre elas, ACLs, saída para uma Internet simulada por NAT/PAT, dois switches em EtherChannel e serviços de rede completos. É um projeto pessoal de estudo de redes de computadores, com **36 testes documentados, todos com o resultado esperado**, e 58 capturas de tela como evidência.

![Topologia do laboratório](images/topologia.png)

## O que o laboratório mostra

| Tema | O que foi feito |
|---|---|
| Segmentação | VLANs 10 (TI), 20 (RH), 30 (Financeiro), 40 (Wi-Fi) e 99 (gerenciamento) |
| Endereçamento | Bloco 192.168.10.0/24 dividido com VLSM: sub-redes /28 para os setores e /29 para o gerenciamento |
| Roteamento e filtragem | Router-on-a-stick no RTR-01 (Cisco 1941), com uma ACL nomeada em cada VLAN de usuários, exceto a TI |
| Internet | NAT/PAT e rota padrão para o ISP-01, que leva ao servidor da Internet simulada |
| Redundância | EtherChannel LACP entre o SW-01 e o SW-02, com RSTP e teste de queda de um link |
| Serviços | DHCP (quatro pools), DNS, HTTP, TFTP, Syslog e NTP no SRV-01 |
| Acesso administrativo | SSH versão 2 (sem Telnet), VLAN de gerenciamento, banner e tempo limite de sessão |
| Portas de acesso | Port security (MAC sticky), PortFast, BPDU Guard e portas livres desligadas |
| Wi-Fi | SSID AndradeTech-WiFi, WPA2-PSK/AES, na VLAN 40 e separado dos setores por ACL |

## Equipamentos

| Dispositivo | Modelo | Função |
|---|---|---|
| RTR-01 | Cisco 1941 (IOS 15.1) | Roteamento entre VLANs, ACLs, NAT/PAT e relay DHCP |
| ISP-01 | Cisco 1941 (IOS 15.1) | Provedor simulado: liga o RTR-01 à Internet simulada |
| SW-01 | Cisco 2960-24TT (IOS 15.0) | Switch de acesso principal, raiz do spanning tree e uma das pontas do EtherChannel |
| SW-02 | Cisco 2960-24TT (IOS 12.2) | Switch de acesso secundário e a outra ponta do EtherChannel |
| SRV-01 | Server-PT | DHCP, DNS, HTTP, TFTP, Syslog e NTP |
| WEB-INTERNET | Server-PT | Servidor web da Internet simulada |
| AP-01 | Access Point | Wi-Fi: SSID AndradeTech-WiFi, WPA2-PSK/AES, canal 6 |
| WIFI-01 e CEL-01 | Notebook e celular | Clientes sem fio na VLAN 40 |
| PRT-01 | Impressora | Impressora de rede na VLAN 10, com IP fixo |
| PC-TI, PC-RH e PC-FIN | PC | Estações de trabalho, cinco por departamento (15 no total) |

## Endereçamento (VLSM)

| VLAN | Rede | Gateway | Hosts válidos | Faixa do DHCP |
|---|---|---|---|---|
| 10 - TI | 192.168.10.0/28 | 192.168.10.1 | .1 a .14 | .3 a .13 |
| 20 - RH | 192.168.10.16/28 | 192.168.10.17 | .17 a .30 | .18 a .27 |
| 30 - FINANCEIRO | 192.168.10.32/28 | 192.168.10.33 | .33 a .46 | .34 a .43 |
| 40 - WIFI | 192.168.10.48/28 | 192.168.10.49 | .49 a .62 | .50 a .59 |
| 99 - GERENCIAMENTO | 192.168.10.96/29 | 192.168.10.97 | .97 a .102 | sem DHCP |

Endereços fixos: SRV-01 em 192.168.10.2, PRT-01 em 192.168.10.14, SW-01 em 192.168.10.98 e SW-02 em 192.168.10.99 (VLAN 99). O enlace com o provedor usa 203.0.113.0/30 (RTR-01 .2 e ISP-01 .1), e a Internet simulada usa 198.51.100.0/24, com o WEB-INTERNET em 198.51.100.10. Os dois blocos são faixas de documentação da RFC 5737.

## Política de acesso entre as VLANs

| Origem | Servidor (.2) | Impressora (.14) | Outras VLANs | Gerenciamento | Internet simulada |
|---|---|---|---|---|---|
| 10 - TI | Sim | Sim | Sim (sem ACL) | Sim (sem ACL) | Sim |
| 20 - RH | Sim | Sim | Não | Não | Sim (web e ping) |
| 30 - FINANCEIRO | Sim | Sim | Não | Não | Sim (web e ping) |
| 40 - WIFI | Sim | Não | Não | Não | Sim (web e ping) |

As ACLs `ACL-RH-IN`, `ACL-FIN-IN` e `ACL-WIFI-IN` são estendidas e aplicadas na entrada da subinterface de cada VLAN. A saída para a Internet foi testada a partir da TI (web e ping) e do RH (ping); Financeiro e Wi-Fi seguem a mesma regra da ACL.

## Testes

Todos os 36 testes tiveram o resultado esperado, inclusive os que esperavam um bloqueio.

| Grupo | Testes | O que valida |
|---|---|---|
| DHCP e endereçamento | T01 a T05 | PCs, notebook e celular recebem endereço, máscara, gateway e DNS do pool da sua VLAN |
| VLANs, trunks e rotas | T06 a T08 | VLANs e portas, trunks 802.1Q e subinterfaces do RTR-01 |
| Acesso administrativo | T09 e T10 | Banner, tempo limite de sessão e SSH v2 nos três equipamentos |
| ACLs entre VLANs | T11 a T19 | Tráfego permitido (0% de perda), tráfego bloqueado (destination unreachable) e contadores |
| Web, DNS e NAT/PAT | T20 a T23 | Site interno pelo nome DNS, Internet simulada e traduções no RTR-01 |
| Wi-Fi com WPA2 | T24 e T25 | Chave errada não associa; chave correta associa e recebe DHCP |
| Port security | T26 a T29 | Configuração, impressora, violação com porta em err-disabled e recuperação |
| NTP e Syslog | T30 e T31 | Relógios sincronizados e logs recebidos no SRV-01 |
| EtherChannel, RSTP e SW-02 | T32 e T33 | Po1 com LACP, SW-01 como raiz e clientes atrás do SW-02 com as ACLs valendo |
| Falha de link | T34 e T35 | 132 pings sem perda com a Fa0/23 desativada e recuperação do link |
| Backups por TFTP | T36 | Arquivos de configuração dos três equipamentos listados no servidor |

## Evidências

Algumas capturas do laboratório. As 58 estão na [documentação técnica](docs/Andrade_Tech_Solutions_Documentacao_Tecnica_v4_0.pdf).

| | |
|---|---|
| ![Pools DHCP no SRV-01](images/dhcp-pools-srv01.png) | ![ACLs do RH e do Financeiro no RTR-01, com os contadores de acertos](images/acls-rtr01.png) |
| Quatro pools de DHCP no SRV-01 | ACLs de RH e Financeiro no RTR-01, com contadores |
| ![Site interno aberto pelo celular, com o nome DNS](images/dns-site-interno-cel01.png) | ![Página do servidor da Internet simulada aberta a partir da VLAN 10](images/internet-simulada-pc-ti-01.png) |
| Site interno aberto no CEL-01 por `www.andradetech.local` | Internet simulada acessada pelo PC-TI-01, passando por NAT/PAT |

## Segurança

Dos 14 itens avaliados na documentação, 7 estão implementados, 6 são parciais e 1 não foi implementado.

- **Implementado:** segmentação por VLAN, filtragem entre VLANs, NAT/PAT, Wi-Fi com WPA2, gerenciamento remoto por SSH v2, banner com tempo limite de sessão e spanning tree com raiz definida e BPDU Guard.
- **Parcial:** credenciais (hashes tipo 5, que usam MD5, e `service password-encryption` ausente no SW-02), port security (o SRV-01 e o AP-01 ficam sem ele), redundância (roteador e servidor continuam únicos), registro e tempo (Syslog e NTP sem autenticação), backups por TFTP (sem criptografia) e o ISP-01 (configuração simplificada, fora do escopo de proteção).
- **Não implementado:** AAA, DHCP Snooping, DAI, IPv6, VPN e firewall.

As ACLs são de entrada e não guardam estado: as respostas às sessões iniciadas pela TI passam pelas regras `echo-reply` e `established`. Em produção, o controle adequado seria um firewall com inspeção de estado.

## Estrutura do repositório

```
.
├── README.md
├── LICENSE
├── docs/                  documentação técnica completa (PDF e DOCX)
├── configs/               configurações exportadas, sem senhas
│   ├── RTR-01.cfg
│   ├── ISP-01.cfg
│   ├── SW-01.cfg
│   ├── SW-02.cfg
│   ├── SRV-01_servicos.md   DHCP, DNS, HTTP, TFTP, Syslog e NTP
│   └── AP-01_wifi.md        parâmetros da rede sem fio
├── images/                capturas usadas neste README
└── lab/                   arquivo do Packet Tracer
```

## Como abrir o laboratório

1. Instale o Cisco Packet Tracer 9.0 (ou mais recente).
2. Baixe o arquivo [`lab/Andrade_Tech_Solutions_v5_lab.pkt`](lab/Andrade_Tech_Solutions_v5_lab.pkt) e abra-o com o Packet Tracer.

Observações:

- As senhas e a chave Wi-Fi do arquivo são valores de laboratório, gerados só para a publicação, e não protegem nada real.
- Os contadores das ACLs e do NAT não ficam gravados no arquivo e recomeçam do zero quando ele é aberto.
- Os endereços entregues por DHCP podem mudar entre as sessões, sempre dentro da faixa de cada pool.
- Tudo roda em simulação: os resultados valem para o Packet Tracer e não substituem a validação em equipamentos reais.

## Configurações

Os arquivos de `configs/` são a configuração ativa exportada de cada equipamento de rede. As senhas foram trocadas pelos marcadores `<SENHA_ENABLE>` e `<SENHA_ADMIN>`, que precisam ser substituídos antes de colar a configuração em um equipamento. O SRV-01 e o AP-01 não têm arquivo de configuração por linha de comando; os parâmetros deles estão em `SRV-01_servicos.md` e `AP-01_wifi.md`.

## Limitações e próximos passos

Ficaram de fora o firewall dedicado, AAA/RADIUS, VPN, IPv6, redundância de roteador (HSRP), DHCP Snooping e DAI. As melhorias previstas para uma próxima versão são:

- aplicar port security ao SRV-01 e ao AP-01, com um limite de MACs que comporte os clientes sem fio;
- usar uma VLAN nativa dedicada e sem uso nos trunks, no lugar da VLAN 1;
- remover o `ip helper-address` da subinterface .99 e padronizar o `service password-encryption`;
- ativar DHCP Snooping e Dynamic ARP Inspection nas portas de acesso;
- eliminar os pontos únicos de falha (roteador com HSRP e servidor secundário) e adotar AAA e NTP autenticado.

## Documentação

A [documentação técnica](docs/Andrade_Tech_Solutions_Documentacao_Tecnica_v4_0.pdf) traz o plano de endereçamento, as configurações principais, a matriz dos 36 testes com as 58 capturas de tela, a avaliação de segurança, um roteiro básico de troubleshooting e as limitações conhecidas. Há também a versão em [DOCX](docs/Andrade_Tech_Solutions_Documentacao_Tecnica_v4_0.docx).

## English summary

Andrade Tech Solutions is the network lab of a fictional company, built in Cisco Packet Tracer 9.0. The network splits 192.168.10.0/24 into five VLANs (IT, HR, Finance, Wi-Fi and management) using VLSM, routes between them with router-on-a-stick on a Cisco 1941, and reaches a simulated Internet through NAT/PAT. Two Cisco 2960 switches are joined by an LACP EtherChannel running RSTP, and an internal server provides DHCP, DNS, HTTP, TFTP, Syslog and NTP. Access control combines ACLs, port security, SSH v2 and WPA2 Wi-Fi. The documentation (in Portuguese) presents the addressing plan, the main configurations, 36 tests that all gave the expected result, 58 screenshots, and a security assessment with the known limitations.

## Autor e licença

Projeto de **Arthur Andrade**. <!-- Para colocar o seu LinkedIn aqui, escreva uma linha como: [LinkedIn](cole-o-link-do-seu-perfil) -->

Distribuído sob a licença MIT (veja o arquivo [LICENSE](LICENSE)).

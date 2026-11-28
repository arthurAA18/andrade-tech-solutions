# AP-01 – rede sem fio

| Parâmetro | Valor |
|---|---|
| SSID | AndradeTech-WiFi |
| Segurança | WPA2-PSK com criptografia AES |
| Canal | 6 |
| Chave (PSK) | **não publicada** – defina a sua na aba *Config* do access point |
| Ligação | Fa0/17 do SW-01 (porta access, VLAN 40) |
| Clientes | WIFI-01 (notebook) e CEL-01 (celular) |
| Endereçamento | DHCP da VLAN 40 (192.168.10.48/28), pool `WIFI` |
| Controle de acesso | ACL-WIFI-IN no RTR-01: só o servidor, o gateway e a Internet. Sem acesso aos setores, ao gerenciamento e à impressora |

Teste negativo documentado: com uma chave errada, o celular não se associa ao AP e o DHCP falha. Com a chave correta, ele se associa e recebe um endereço dentro de 192.168.10.48/28.

# Plano de Endereçamento IP — Expresso Gaúcho

## 1. Plano de endereçamento

| Rede | Local | Dispositivos | Endereço de rede | Prefixo | Máscara | Gateway | Broadcast | Faixa utilizável | Faixa DHCP | Atribuição |
|---|---|---:|---|---|---|---|---|---|---|---|
| Tráfego | Prédio 1 | 18 | `192.168.200.0` | `/27` | `255.255.255.224` | `192.168.200.1` | `192.168.200.31` | `192.168.200.1 – 192.168.200.30` | `192.168.200.2 – 192.168.200.30` | DHCP |
| Financeiro | Prédio 1 | 8 | `192.168.100.0` | `/28` | `255.255.255.240` | `192.168.100.1` | `192.168.100.15` | `192.168.100.1 – 192.168.100.14` | `192.168.100.2 – 192.168.100.14` | DHCP |
| Ligação roteadores | Prédio 2 | 2 | `172.31.8.0` | `/30` | `255.255.255.252` | `172.31.8.1` | `172.31.8.3` | `172.31.8.1 – 172.31.8.2` | Não aplicável | Fixa |
| Servidores | Prédio 2 | 3 | `172.31.60.0` | `/25` | `255.255.255.128` | `172.31.60.1` | `172.31.60.127` | `172.31.60.1 – 172.31.60.126` | Não aplicável | Fixa |
| Oficina | Prédio 3 | 38 | `192.168.230.0` | `/26` | `255.255.255.192` | `192.168.230.1` | `192.168.230.63` | `192.168.230.1 – 192.168.230.62` | `192.168.230.2 – 192.168.230.62` | DHCP |
| Guichês | Prédio 4 | 10 | `10.82.9.0` | `/28` | `255.255.255.240` | `10.82.9.1` | `10.82.9.15` | `10.82.9.1 – 10.82.9.14` | `10.82.9.2 – 10.82.9.14` | DHCP |
| Passageiros | Prédio 5 | 500 | `10.82.120.0` | `/23` | `255.255.254.0` | `10.82.120.1` | `10.82.121.255` | `10.82.120.1 – 10.82.121.254` | `10.82.120.2 – 10.82.121.254` | DHCP |

## 2. Endereços IP fixos

### Roteadores

| Equipamento | Interface / função | Endereço IP |
|---|---|---|
| R-Matriz | VLAN 100 — Financeiro | `192.168.100.1` |
| R-Matriz | VLAN 200 — Tráfego | `192.168.200.1` |
| R-Matriz | Oficina | `192.168.230.1` |
| R-Matriz | Ligação com R-Servidores | `172.31.8.1` |
| R-Servidores | Ligação com R-Matriz | `172.31.8.2` |
| R-Servidores | LAN dos servidores | `172.31.60.1` |
| R-Rodoviária | Guichês | `10.82.9.1` |
| R-Rodoviária | Passageiros | `10.82.120.1` |

### Servidores

| Servidor | Endereço IP |
|---|---|
| Site | `172.31.60.80` |
| Intranet | `172.31.60.90` |
| DNS | `172.31.60.53` |

## 3. Endereços IP públicos

| Equipamento | Endereço IP público |
|---|---|
| R-Matriz | `191.98.216.248` |
| R-Rodoviária | `201.80.95.71` |

## 4. VLANs

| VLAN | Nome | Rede | Local |
|---|---|---|---|
| 100 | Financeiro | `192.168.100.0/28` | Prédio 1 |
| 200 | Tráfego | `192.168.200.0/27` | Prédio 1 |

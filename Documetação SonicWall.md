# Documentação de Rede — SonicWall SOHO 250W + Switch (Lab)

Documentação do ambiente de laboratório com segmentação por VLANs, usando um firewall **SonicWall SOHO 250W** (sem licença) e um **switch gerenciável** (CLI estilo Comware/3Com).

> ⚠️ **Ambiente de testes.** Todos os dados sensíveis (usuários, senhas, IP público, chaves SNMP) foram removidos ou substituídos por placeholders. Nunca publique credenciais reais em repositórios.

## Sumário

- [Visão geral](#visão-geral)
- [Acesso de gerenciamento](#acesso-de-gerenciamento)
- [Plano de VLANs e endereçamento](#plano-de-vlans-e-endereçamento)
- [Mapa de portas do switch](#mapa-de-portas-do-switch)
- [Zonas do SonicWall](#zonas-do-sonicwall)
- [Interfaces do SonicWall](#interfaces-do-sonicwall)
- [Configuração do switch](#configuração-do-switch)
- [Pontos de atenção](#pontos-de-atenção)
- [Monitoramento (SNMP)](#monitoramento-snmp)

## Visão geral

```text
Internet ── (WAN) ── SonicWall ── X0 ── trunk (porta 1) ── Switch ── VLANs 2–16, 50, 300
```

- **Firewall:** SonicWall SOHO 250W, atuando como gateway de todas as VLANs (final `.253`, exceto a VLAN 2 — ver [pontos de atenção](#pontos-de-atenção)).
- **Switch:** porta `1/0/1` em trunk (todas as VLANs) para o firewall; portas de acesso por setor; portas `17–24` em trunk para os access points Wi-Fi.
- **Spanning Tree:** RSTP habilitado.
- **Segmentação:** uma VLAN e uma zona por setor, com regras de acesso controladas no firewall.

## Acesso de gerenciamento

| Item | Valor |
| --- | --- |
| IP de gerência (firewall) | `10.10.1.254` |
| IP de gerência via VLAN TI | `10.10.2.254` |
| Porta HTTPS | `8000` |
| Usuário | `<USUARIO_ADMIN>` |
| Senha | `<SENHA_ADMIN>` — guardar em gerenciador de senhas |

> As credenciais reais **não** devem ficar neste repositório. Use um gerenciador de senhas (Bitwarden, KeePass etc.).

## Plano de VLANs e endereçamento

| VLAN | Nome | Zona | Gateway (SonicWall) | Faixa de hosts | Porta(s) no switch |
| ---: | --- | --- | --- | --- | --- |
| 2 | TI | TI | `10.10.2.254` | `10.10.2.1 – 10.10.2.100` | 2 |
| 3 | Comercial | COMERCIAL | `10.10.3.253` | `10.10.3.1 – 10.10.3.20` | 3 |
| 4 | Financeiro | FINANCEIRO | `10.10.4.253` | `10.10.4.1 – 10.10.4.10` | 4 |
| 5 | Controladoria | CONTROLADORIA | `10.10.5.253` | `10.10.5.1 – 10.10.5.10` | 5 |
| 6 | Fábrica | FABRICA | `10.10.6.253` | `10.10.6.1 – 10.10.6.200` | 6 |
| 7 | Marketing | MKT | `10.10.7.253` | `10.10.7.1 – 10.10.7.20` | 7 |
| 8 | Fiscal | FISCAL | `10.10.8.253` | `10.10.8.1 – 10.10.8.30` | 8 |
| 9 | Contabilidade | CONTABILIDADE | `10.10.9.253` | `10.10.9.1 – 10.10.9.5` | 9 |
| 10 | Manutenção | MANUTENCAO | `10.10.10.253` | `10.10.10.1 – 10.10.10.50` | 10 |
| 11 | Vendas | VENDAS | `10.10.11.253` | `10.10.11.1 – 10.10.11.200` | 11 |
| 12 | Wi-Fi Visitantes | VISITANTES | `10.10.12.253` | `10.10.12.10 – 10.10.12.20` | 17–24 (trunk) |
| 14 | RH | RH | `10.10.14.253` | `10.10.14.1 – 10.10.14.15` | 12 |
| 15 | Faturamento | FATURAMENTO | `10.10.15.253` | `10.10.15.1 – 10.10.15.15` | 13 |
| 16 | Diretoria | DIRETORIA | `10.10.16.253` | `10.10.16.1 – 10.10.16.10` | 14 |
| 50 | Câmeras | CAMERAS | `172.16.20.253` | `172.16.20.20 – 172.16.20.200` | 15 e 16 |
| 300 | Wi-Fi Funcionários | FUNCIONARIOS | `192.168.10.253` | `192.168.10.1 – 192.168.10.200` | 17–24 (trunk) |

**Interface X0 (WAN/uplink):** `172.16.251.148`

## Mapa de portas do switch

| Porta | Modo | VLAN(s) | Destino |
| --- | --- | --- | --- |
| 1/0/1 | Trunk | todas | Uplink para o SonicWall |
| 1/0/2 | Acesso | 2 | TI |
| 1/0/3 | Acesso | 3 | Comercial |
| 1/0/4 | Acesso | 4 | Financeiro |
| 1/0/5 | Acesso | 5 | Controladoria |
| 1/0/6 | Acesso | 6 | Fábrica |
| 1/0/7 | Acesso | 7 | Marketing |
| 1/0/8 | Acesso | 8 | Fiscal |
| 1/0/9 | Acesso | 9 | Contabilidade |
| 1/0/10 | Acesso | 10 | Manutenção |
| 1/0/11 | Acesso | 11 | Vendas |
| 1/0/12 | Acesso | 14 | RH |
| 1/0/13 | Acesso | 15 | Faturamento |
| 1/0/14 | Acesso | 16 | Diretoria |
| 1/0/15 – 1/0/16 | Acesso | 50 | Câmeras |
| 1/0/17 – 1/0/24 | Trunk | 1, 12, 300 (PVID 12) | Access points Wi-Fi |
| 1/0/25 – 1/0/28 | Padrão | — | Sem configuração específica |

## Zonas do SonicWall

`TI` · `FABRICA` · `COMERCIAL` · `FINANCEIRO` · `CONTROLADORIA` · `MKT` · `FISCAL` · `CONTABILIDADE` · `MANUTENCAO` · `VISITANTES (Wi-Fi)` · `FUNCIONARIOS (Wi-Fi)` · `RH` · `FATURAMENTO` · `DIRETORIA` · `CAMERAS`

## Interfaces do SonicWall

Cada VLAN é criada como **sub-interface** de `X0` no SonicWall, com o IP de gateway da tabela acima e atribuída à respectiva zona.

Exemplo (VLAN 3 – Comercial): `Network > Interfaces > Add Interface` → Zone `COMERCIAL`, Type `VLAN Sub-Interface`, Parent `X0`, VLAN Tag `3`, IP `10.10.3.253`, máscara conforme o plano de sub-redes.

## Configuração do switch

<details>
<summary>Ver configuração completa</summary>

```text
# VLANs
vlan 1
vlan 2
 description TI
vlan 3
 description COMERCIAL
vlan 4
 description FINANCEIRO
vlan 5
 description CONTROLADORIA
vlan 6
 description FABRICA
vlan 7
 description MARKETING
vlan 8
 description FISCAL
vlan 9
 description CONTABILIDADE
vlan 10
 description MANUTENCAO
vlan 11
 description VENDAS
vlan 12
 description WIFI-VISITANTES
vlan 14
 description RH
vlan 15
 description FATURAMENTO
vlan 16
 description DIRETORIA
vlan 50
 description CAMERAS
vlan 300
 description FUNCIONARIOS
#
domain system
 access-limit disable
 state active
 idle-cut disable
 self-service-url disable
#
user-group system
#
local-user admin
 authorization-attribute level 3
 service-type ssh telnet terminal
#
stp mode rstp
stp enable
#
interface NULL0
#
interface Vlan-interface1
 ip address dhcp-alloc
#
# Uplink para o firewall
interface GigabitEthernet1/0/1
 port link-type trunk
 port trunk permit vlan all
 stp edged-port enable
#
# Portas de acesso
interface GigabitEthernet1/0/2
 port access vlan 2
 stp edged-port enable
interface GigabitEthernet1/0/3
 port access vlan 3
 stp edged-port enable
interface GigabitEthernet1/0/4
 port access vlan 4
 stp edged-port enable
interface GigabitEthernet1/0/5
 port access vlan 5
 stp edged-port enable
interface GigabitEthernet1/0/6
 port access vlan 6
 stp edged-port enable
interface GigabitEthernet1/0/7
 port access vlan 7
 stp edged-port enable
interface GigabitEthernet1/0/8
 port access vlan 8
 stp edged-port enable
interface GigabitEthernet1/0/9
 port access vlan 9
 stp edged-port enable
interface GigabitEthernet1/0/10
 port access vlan 10
 stp edged-port enable
interface GigabitEthernet1/0/11
 port access vlan 11
 stp edged-port enable
interface GigabitEthernet1/0/12
 port access vlan 14
 stp edged-port enable
interface GigabitEthernet1/0/13
 port access vlan 15
 stp edged-port enable
interface GigabitEthernet1/0/14
 port access vlan 16
 stp edged-port enable
interface GigabitEthernet1/0/15
 port access vlan 50
 stp edged-port enable
interface GigabitEthernet1/0/16
 port access vlan 50
 stp edged-port enable
#
# Trunks para access points Wi-Fi (17 a 24 — mesma configuração)
interface GigabitEthernet1/0/17
 port link-type trunk
 port trunk permit vlan 1 12 300
 port trunk pvid vlan 12
 stp edged-port enable
# ... idêntico nas portas 1/0/18 a 1/0/24
#
# Portas sem configuração específica
interface GigabitEthernet1/0/25
 stp edged-port enable
interface GigabitEthernet1/0/26
 stp edged-port enable
interface GigabitEthernet1/0/27
 stp edged-port enable
interface GigabitEthernet1/0/28
 stp edged-port enable
```

</details>

## Pontos de atenção

1. **Porta 25 (Wi-Fi):** as anotações citam as portas 17–25 para as VLANs 12 e 300, mas a configuração aplica o trunk apenas nas portas **17–24** (8 portas). Confirmar se a porta 25 deve entrar.
2. **Gateway da VLAN 2:** usa `.254`, enquanto as demais usam `.253`. Se não for intencional, padronizar.
3. **Duplicidade de IP de gerência:** `10.10.1.254` e `10.10.2.254` aparecem como "acesso". Documentar qual é do firewall e qual é do switch.
4. **Telnet habilitado** no usuário `admin` do switch (`service-type ssh telnet terminal`). Recomendado deixar apenas `ssh`.
5. **Trunk com `permit vlan all`** na porta 1/0/1. Considerar restringir às VLANs realmente em uso.
6. **Portas 25–28** sem VLAN definida (ficam na VLAN 1 por padrão). Considerar desativá-las (`shutdown`) ou movê-las para uma VLAN de quarentena.
7. **VLAN 1** com IP via DHCP no switch: preferir IP estático em VLAN de gerência dedicada.
8. **Wi-Fi Visitantes** deve ter regra de acesso bloqueando as demais zonas internas (permitir apenas internet).

## Monitoramento (SNMP)

Para monitorar firewall e switch (ex.: Zabbix/Grafana), configurar SNMPv3:

| Parâmetro | Valor |
| --- | --- |
| Usuário SNMP | `<USUARIO_SNMP>` |
| Authentication protocol / key | `<SHA>` / `<AUTH_KEY>` |
| Privacy protocol / key | `<AES>` / `<PRIV_KEY>` |

> Armazene as chaves reais fora do repositório.

---

*Última atualização: 09/12/2026*

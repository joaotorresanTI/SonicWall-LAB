# Lab de Rede — SonicWall + Switch 3Com

Documentação de um laboratório de estudos de redes com **segmentação por VLANs e zonas**, usando um firewall SonicWall e um switch gerenciável 3Com. O objetivo é praticar configuração de firewall, VLANs, trunks, RSTP e monitoramento.

> ⚠️ **Ambiente de testes.** Nenhuma credencial, IP público ou chave SNMP real é publicada neste repositório. Os valores sensíveis aparecem como placeholders (`<USUARIO_ADMIN>`, `<SENHA_ADMIN>` etc.).

## Equipamentos

| Equipamento | Modelo | Função |
| --- | --- | --- |
| Firewall | **SonicWall SOHO 250W** (sem licença) | Gateway das VLANs, zonas e regras de acesso |
| Switch | **3Com Baseline 2928-SFP Plus** | Switching L2, VLANs, trunks e portas de acesso |

## Visão geral da topologia

```text
Internet ── (WAN) ── SonicWall ── X0 ── trunk (porta 1) ── Switch ── VLANs 2–16, 50, 300
```

## Resumo do ambiente

- **16 VLANs**: TI, Comercial, Financeiro, Controladoria, Fábrica, Marketing, Fiscal, Contabilidade, Manutenção, Vendas, Wi-Fi Visitantes, RH, Faturamento, Diretoria, Câmeras e Wi-Fi Funcionários.
- **Endereçamento:** `10.10.<VLAN>.0` para a maioria dos setores, `172.16.20.0` para câmeras e `192.168.10.0` para o Wi-Fi de funcionários.
- **Uplink:** porta `1/0/1` do switch em trunk para o SonicWall.
- **Wi-Fi:** portas `1/0/17–24` em trunk (VLANs 1, 12 e 300).
- **Spanning Tree:** RSTP habilitado.

## Estrutura do repositório

```text
.
├── README.md                    # Este arquivo
└── Documetação SonicWall.md     # VLANs, endereçamento, portas, config do switch e pontos de atenção
```

## Documentação

📄 **[Documentação completa da rede](Documetação%20SonicWall.md)**, que inclui:

- Plano de VLANs e endereçamento
- Mapa de portas do switch
- Zonas e interfaces do SonicWall
- Configuração completa do switch
- Pontos de atenção e melhorias sugeridas
- Parâmetros de monitoramento via SNMP

## Objetivos de estudo

- [x] Criar VLANs e zonas por setor
- [x] Configurar trunk entre switch e firewall
- [ ] Definir regras de acesso entre zonas
- [ ] Isolar o Wi-Fi de visitantes (somente internet)
- [ ] Monitorar firewall e switch com Zabbix/Grafana via SNMPv3
- [ ] Endurecer o switch (desativar telnet, restringir trunk, desligar portas sem uso)

## Segurança

Não versione credenciais. Use um gerenciador de senhas e, se necessário, um `.gitignore` para arquivos locais com dados sensíveis:

```text
*.secret
*.env
credenciais*
```

## Licença

Defina a licença do repositório (por exemplo, MIT) conforme sua preferência.

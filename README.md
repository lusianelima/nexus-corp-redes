# 🌐 Nexus Corp: infraestrutura de rede entre matriz e filial

Projeto de rede WAN no **Cisco Packet Tracer** que conecta a matriz e a filial de uma empresa fictícia por meio de um provedor (ISP). Cada site usa um protocolo de roteamento interno diferente, e os dois se comunicam por BGP.

Desenvolvido como projeto acadêmico da disciplina de **Redes de Computadores 2**, no curso de Ciência da Computação do IFCE Campus Aracati (2025).

![Topologia com matriz, provedor e filial](img/topologia.png)

## O que foi implementado

| Recurso | Como foi usado |
|---|---|
| **RIPv2** | Roteamento interno da matriz |
| **OSPF** | Roteamento interno da filial, em área única (área 0) |
| **BGP** | Comunicação entre matriz, provedor e filial, cada um em seu sistema autônomo |
| **NAT estático** | Publicação dos servidores web na rede externa |
| **PAT** | Saída dos computadores de cada site por um único IP público |
| **DMZ** | Sub-rede separada para o servidor web de cada site |
| **DHCP** | Entrega automática de endereços aos clientes |
| **DNS** | Acesso aos servidores web por nome |
| **Wi-Fi** | Acesso sem fio nos dois sites |

## Endereçamento

O endereçamento usa VLSM: `/27` nas redes locais, `/30` nos enlaces entre roteadores e `/29` nas conexões com o provedor.

| Rede | Matriz | Filial |
|---|---|---|
| Usuários / Vendas | `192.168.9.0/27` | `192.168.10.0/27` |
| Wi-Fi | `192.168.9.32/27` | `192.168.10.32/27` |
| Administração / TI | `192.168.9.64/27` | `192.168.10.64/27` |
| DMZ | `192.168.9.96/27` | `192.168.10.96/27` |
| Conexão com o provedor | `203.0.113.64/29` | `203.0.113.72/29` |
| IP público do servidor web | `203.0.113.67` | `203.0.113.75` |
| IP público dos clientes (PAT) | `203.0.113.69` | `203.0.113.76` |

## Roteamento

### Matriz com RIPv2

A versão 2 foi necessária porque envia a máscara junto com as rotas, o que permite usar VLSM. O comando `no auto-summary` evita que as sub-redes sejam resumidas em uma única rota.

Na tabela abaixo, as rotas marcadas com `R` foram aprendidas por RIP:

![Tabela de rotas da matriz](img/rotas-matriz-rip.png)

### Filial com OSPF

O OSPF foi configurado em área única. O estado `FULL` mostra que o roteador principal da filial sincronizou as informações de rede com os quatro vizinhos:

![Vizinhos OSPF em estado FULL](img/vizinhanca-ospf.png)

As rotas marcadas com `O` foram aprendidas por OSPF:

![Tabela de rotas da filial](img/rotas-filial-ospf.png)

### Conexão entre os sites com BGP

| Local | Sistema autônomo |
|---|---|
| Provedor | AS 65000 |
| Matriz | AS 65001 |
| Filial | AS 65002 |

Rotas estáticas para `Null0` mantêm os blocos resumidos na tabela de rotas, para que possam ser anunciados ao provedor de forma estável.

![Sessão BGP da matriz com o provedor](img/resumo-bgp.png)

## NAT e DMZ

Os servidores web ficam em uma DMZ, separados das redes dos usuários. O NAT estático associa cada servidor a um IP público fixo, enquanto os demais computadores compartilham um único IP por PAT.

Na filial, o servidor `192.168.10.100` aparece externamente como `203.0.113.75`:

![Traduções NAT na filial](img/traducoes-nat.png)

## Testes

**Cliente da filial recebendo endereço por DHCP**

![Configuração recebida por DHCP](img/cliente-dhcp.png)

**Nome do site da filial resolvido pelo DNS**

![Consulta DNS com nslookup](img/nslookup.png)

**Site da filial acessado pelo nome**

![Página da filial aberta no navegador](img/acesso-web-dns.png)

**Ping da matriz para o servidor da filial**

![Ping para o IP público da filial](img/ping-matriz-filial.png)

**Caminho percorrido da matriz até a filial**

![Traceroute da matriz para a filial](img/traceroute-matriz-filial.png)

## 🔍 O problema mais difícil

**Sintoma:** o ping da matriz para o IP público do servidor da filial chegava ao provedor, mas não completava.

**Investigação:** no modo de simulação do Packet Tracer, vi que o roteador do provedor enviava requisições ARP para descobrir o endereço MAC de `203.0.113.75`. O roteador da filial não respondia, porque esse IP existia apenas no NAT e não estava em uma interface física.

**Solução:** configurei no provedor rotas estáticas `/32` apontando para o próximo salto. Assim, ele deixou de depender do ARP para alcançar esse endereço.

**Limitação:** mesmo com a correção, o simulador ainda apresentou instabilidade ocasional no tráfego de retorno do NAT.

**O que aprendi:** acompanhar o pacote salto a salto ajuda a separar um erro de configuração de uma limitação do simulador.

## RIPv2 e OSPF na prática

| | RIPv2 | OSPF |
|---|---|---|
| **Tipo** | Vetor de distância | Estado de enlace |
| **Métrica** | Número de saltos, até 15 | Custo, baseado na largura de banda |
| **Atualizações** | Tabela completa a cada 30 segundos | Enviadas quando há mudanças, com renovação periódica |
| **Indicado para** | Redes pequenas | Redes maiores, com divisão em áreas |

## Como abrir

1. Instale o [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer), na versão 8.2.2 ou mais recente.
2. Baixe o arquivo [`nexus-corp.pkt`](nexus-corp.pkt) e abra no programa.
3. Aguarde as conexões ficarem verdes e os protocolos trocarem as rotas.
4. Em um computador da matriz, abra **Desktop → Web Browser** e acesse `http://www.filial.nexuscorp.com`.

Para ver o roteamento, use estes comandos nos roteadores principais:

```
show ip route
show ip ospf neighbor
show ip bgp summary
show ip nat translations
```

## Autora

**Lusiane Lima** · [GitHub](https://github.com/lusianelima) · [LinkedIn](https://www.linkedin.com/in/lusiane-lima3/)

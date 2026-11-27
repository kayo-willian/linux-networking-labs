# Lab 01 · Descoberta de rede no Linux

[English](../../../../docs/labs/01-own-network-recon/README.md) · [Índice dos laboratórios](../../README.md) · [Início](../../../README.md) · [Próximo laboratório](../02-diagnostico-de-wi-fi/README.md)

## Objetivo

Aprender a "ler" a configuração de rede da minha própria máquina Ubuntu usando comandos de terminal, sem alterar nada inicialmente, apenas observando e entendendo o que já existe. Este é o primeiro passo antes de configurar qualquer coisa em um sistema Linux real e complementa os laboratórios do Packet Tracer, desta vez em uma máquina real em vez de um simulador.

## Ambiente

- Máquina: Ubuntu, usuário `kayo`
- Interface: `enp2s0` (cabeada, Ethernet), gerenciada por `netplan`
- Rede: `192.168.1.0/24` (rede doméstica)

## Comandos executados

### `ip addr show`
Lista todas as interfaces de rede da máquina e seus endereços atribuídos.

```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: enp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:e0:4c:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    altname enxXXXXXXXXXXXX
    inet 192.168.1.230/24 brd 192.168.1.255 scope global dynamic noprefixroute enp2s0
       valid_lft 81216sec preferred_lft 81216sec
    inet6 2xxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx/64 scope global dynamic noprefixroute
       valid_lft 259028sec preferred_lft 172628sec
    inet6 fe80::xxxx:xxxx:xxxx:xxxx/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

**Observação:** `lo` é a interface de loopback, presente em todas as máquinas; não é uma placa física, apenas se comunica consigo mesma (`127.0.0.1`). A interface real aqui é `enp2s0`, com IP `192.168.1.230/24`, marcado como `dynamic`, indicando que veio do DHCP, assim como os PCs no Packet Tracer obtêm seus endereços automaticamente do roteador. Há também um endereço IPv6 atribuído automaticamente, algo que não apareceu nos laboratórios do Packet Tracer.

Eu usaria esse comando quando precisasse verificar rapidamente qual IP uma máquina possui no momento e qual interface ela está usando.

### `ip route show`
Mostra a tabela de roteamento da máquina, incluindo o gateway padrão.

```
default via 192.168.1.1 dev enp2s0 proto dhcp src 192.168.1.230 metric 100
192.168.1.0/24 dev enp2s0 proto kernel scope link src 192.168.1.230 metric 100
```

**Observação:** A linha `default via 192.168.1.1` equivale ao gateway que eu configurava manualmente nos PCs do Packet Tracer, mas aqui ele também veio do DHCP (`proto dhcp`). Esta é a versão Linux de `show ip route` nos roteadores Cisco, vista da perspectiva de um host em vez de um roteador.

Eu usaria esse comando quando precisasse confirmar qual gateway uma máquina está usando ou diagnosticar por que ela não consegue alcançar destinos fora da própria rede.

### `ip neigh show`
Mostra as entradas de vizinhos IPv4 (ARP) e IPv6 (NDP) em cache para dispositivos na rede local. Os identificadores de hardware na saída capturada estão parcialmente mascarados.

```
192.168.1.1 dev enp2s0 lladdr 48:ed:e6:xx:xx:xx STALE
192.168.1.37 dev enp2s0 lladdr 4c:57:39:xx:xx:xx STALE
fe80::xxxx:xxxx:xxxx:xxxx dev enp2s0 lladdr 48:ed:e6:xx:xx:xx router REACHABLE
```

**Observação:** É exatamente o conceito da tabela ARP dos laboratórios de rede: endereços IP associados a endereços MAC. `192.168.1.1` é o roteador (marcado como `router` na linha IPv6); `192.168.1.37` é outro dispositivo na LAN. `STALE` significa que a entrada ainda está em cache, mas não foi confirmada recentemente, o que não indica necessariamente um problema.

Eu usaria esse comando para verificar se uma máquina já descobriu outro dispositivo na mesma rede ou obter o endereço MAC de um dispositivo sem abrir suas configurações.

### `cat /etc/resolv.conf`
Mostra qual servidor DNS a máquina está configurada para utilizar.

```
nameserver 127.0.0.53
options edns0 trust-ad
search home
```

**Observação:** Isso me confundiu inicialmente: `127.0.0.53` não é um servidor DNS remoto, mas um resolvedor stub local gerenciado por `systemd-resolved`. O DNS upstream real (provavelmente atribuído pelo roteador via DHCP) fica por trás dele. Para ver o servidor DNS efetivo, eu precisaria executar `resolvectl status`, como mencionado no próprio arquivo.

Eu usaria esse comando para verificar a configuração DNS, mas agora sei que, em versões modernas do Ubuntu, posso precisar de `resolvectl status` para obter a resposta efetiva.

### `hostname -i` e `hostname -I`

A transcrição registra a consulta com `-i` minúsculo, que resolve o hostname. A opção `-I` maiúscula lista os endereços configurados.

```
kayo@ubuntu:~$ hostname -l
hostname: invalid option -- 'l'
Usage: hostname [-b] {hostname|-F file} ...
```

Digitei `-l` por engano (L minúsculo em vez de I maiúsculo). Em seguida executei `hostname -i`:

```
kayo@ubuntu:~$ hostname -i
192.168.1.230
```

**Observação:** Nesta sessão, o resultado correspondeu ao IP exibido por `ip addr show`. Para scripts ou verificações rápidas, lembre-se de que `hostname -i` resolve o hostname, enquanto `hostname -I` lista os endereços configurados.

### `nmcli device status`
Mostra o estado de cada interface de rede em uma visão mais amigável e resumida que `ip addr`.

```
DEVICE  TYPE      STATE                   CONNECTION
enp2s0  ethernet  conectado               netplan-enp2s0
lo      loopback  connected (externally)  lo
```

**Observação:** Confirma que `enp2s0` está conectada e gerenciada por um perfil de conexão do `netplan`. Esta seria minha primeira ferramenta se eu quisesse apenas saber rapidamente se a interface está ativa e conectada, sem ler toda a saída de `ip addr`.

## Problema encontrado e como resolvi

O único contratempo foi digitar `hostname -l` (L minúsculo) em vez de `hostname -I` (I maiúsculo), o que gerou um erro de opção inválida e imprimiu a ajuda de uso do comando. Não foi um problema real de rede, apenas um erro de digitação, mas é um bom lembrete de que as opções no Linux diferenciam maiúsculas de minúsculas: `-i` e `-I` fazem coisas diferentes (`-i` resolve o hostname, `-I` lista os IPs configurados). A execução de `hostname -i` funcionou e retornou o endereço esperado.

## O que aprendi

- `ip addr show`, `ip route show` e `ip neigh show` correspondem diretamente a conceitos já aprendidos nos laboratórios do Packet Tracer: endereçamento de interfaces, gateway padrão e tabela ARP, vistos de um host real em vez de um roteador ou PC simulado.
- DNS em versões modernas do Ubuntu não é tão simples quanto ler um arquivo: `/etc/resolv.conf` normalmente aponta para um resolvedor stub local (`127.0.0.53`) gerenciado por `systemd-resolved`, e é necessário consultar `resolvectl status` para ver o DNS upstream real.
- `nmcli device status` é uma maneira mais rápida de verificar se uma interface está ativa e conectada sem analisar toda a saída de `ip addr`.
- As opções de comandos diferenciam maiúsculas e minúsculas: `hostname -i` e `hostname -I` não são equivalentes.

## Nota técnica e limites do registro

Este é um registro histórico de observação, não um teste novo. `ip neigh show` exibe vizinhos IPv4 (ARP) e IPv6 (NDP). O resultado de `hostname -i` depende da resolução do hostname; não substitui a listagem de endereços de interfaces. A saída de `resolvectl status` não foi registrada nesta sessão.

[Índice dos laboratórios](../../README.md) · [Início](../../../README.md) · [Próximo laboratório](../02-diagnostico-de-wi-fi/README.md)

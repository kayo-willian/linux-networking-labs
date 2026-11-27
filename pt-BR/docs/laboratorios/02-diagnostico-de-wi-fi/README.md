# Lab 02 · Diagnóstico de Wi-Fi no Linux com Realtek RTL8188FU (RTL8188FTV)

[English](../../../../docs/labs/02-wi-fi-troubleshooting/README.md) · [Índice dos laboratórios](../../README.md) · [Início](../../../README.md) · [Laboratório anterior](../01-descoberta-de-rede/README.md)

## Visão geral

Este laboratório documenta um caso real de diagnóstico de Wi-Fi no Ubuntu, envolvendo um adaptador USB Realtek RTL8188FTV que era reconhecido pelo sistema e conseguia listar as redes disponíveis, mas não conseguia se associar a nenhuma delas. O caso foi resolvido identificando o driver genérico em uso (`rtl8xxxu`), compilando um driver específico do chipset (`rtl8188fu`) via DKMS e validando a conectividade nos testes registrados.

> **Nota de privacidade:** todos os SSIDs, endereços MAC, IPs, senhas, UUIDs e outros identificadores neste README foram sanitizados. Os valores foram substituídos por exemplos fictícios, mantidos tecnicamente coerentes entre si para preservar a lógica do diagnóstico.
>
> As saídas de terminal abaixo são mantidas conforme o registro original, incluindo mensagens em português (idioma do sistema no laboratório). A narrativa e as explicações estão em português brasileiro.

## Objetivo do laboratório

Diagnosticar e corrigir uma falha de conexão Wi-Fi em um adaptador USB Realtek no Ubuntu, determinar se a causa era o driver, a configuração do NetworkManager, as credenciais ou o ambiente de rede e validar que o tráfego de Internet dos testes passava exclusivamente pela interface Wi-Fi.

## Ambiente

| Item | Detalhe |
|---|---|
| Sistema operacional | Ubuntu (kernel `7.0.0-29-generic`) |
| Gerenciador de rede | NetworkManager (`nmcli`) |
| Adaptador USB Wi-Fi | Realtek RTL8188FTV 802.11b/g/n 1T1R 2.4G (ID USB `0bda:f179`) |
| Interface Ethernet | `enp2s0` |
| Interface Wi-Fi | `wlan0` (renomeada neste documento, veja a nota abaixo) |
| Driver original | `rtl8xxxu` (genérico, integrado ao kernel) |
| Driver final | `rtl8188fu` (compilado via DKMS) |
| Ferramentas | `git`, `dkms`, `build-essential`, `linux-headers` |

> O nome real da interface no ambiente original seguia o padrão `wlx<MAC>`, ou seja, incluía o endereço MAC físico do adaptador no próprio nome. Para evitar expor esse endereço, a interface foi renomeada de forma consistente para `wlan0` em todo este documento.

## Problema inicial

O adaptador USB foi corretamente detectado pelo kernel, e a interface Wi-Fi conseguia examinar e listar redes próximas normalmente. Entretanto, todas as tentativas de conexão falhavam, tanto na rede doméstica quanto em uma rede de testes dedicada criada especificamente para isolar o problema.

Esse comportamento é um sinal clássico no diagnóstico de Wi-Fi em Linux: **ver uma rede não é o mesmo que conseguir se associar a ela**. A interface física funciona para varredura, mas a camada de autenticação/associação falha, o que geralmente aponta para um problema de driver ou firmware em vez de um erro de configuração do usuário.

## Identificação do hardware

```
$ lsusb

Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 002 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
Bus 002 Device 029: ID 05e3:0606 Genesys Logic, Inc. USB 2.0 Hub
Bus 002 Device 030: ID 0bda:f179 Realtek Semiconductor Corp. RTL8188FTV 802.11b/g/n 1T1R 2.4G WLAN Adapter
Bus 002 Device 031: ID 0a12:0001 Cambridge Silicon Radio, Ltd Bluetooth Dongle (HCI mode)
```

`lsusb` confirmou o chipset exato do adaptador: Realtek RTL8188FTV (ID `0bda:f179`), informação essencial para encontrar o driver correto posteriormente.

## Identificação das interfaces de rede

```
$ ip link

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00

2: enp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    link/ether 02:00:00:00:00:02 brd ff:ff:ff:ff:ff:ff

14: wlan0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DORMANT
    link/ether 02:00:00:00:00:01 brd ff:ff:ff:ff:ff:ff
```

A interface Wi-Fi (`wlan0`) aparecia como `UP`, mas em estado `DORMANT` sem portadora (`NO-CARRIER`), indicando que a interface existia, mas não havia associação ativa com nenhum ponto de acesso.

## Investigação com NetworkManager

```
$ nmcli device status

DEVICE   TYPE      STATE                   CONNECTION
enp2s0   ethernet  connected               netplan-enp2s0
lo       loopback  connected (externally)  lo
wlan0    wifi      disconnected            --
```

```
$ nmcli device wifi list

IN-USE  BSSID              SSID              MODE   CHAN  RATE        SIGNAL
        02:AA:BB:CC:DD:01  HomeNetwork       Infra  4     130 Mbit/s  100
        02:AA:BB:CC:DD:02  NeighborNetwork1  Infra  7     130 Mbit/s  74
        02:AA:BB:CC:DD:03  --                Infra  4     130 Mbit/s  54
        02:AA:BB:CC:DD:04  NeighborNetwork2  Infra  4     130 Mbit/s  50
        02:AA:BB:CC:DD:05  NeighborNetwork3  Infra  1     1170 Mbit/s 47
        02:AA:BB:CC:DD:06  --                Infra  1     1170 Mbit/s 47
        02:AA:BB:CC:DD:07  NeighborNetwork4  Infra  7     270 Mbit/s  47
```

A varredura confirmou que a rede-alvo (`HomeNetwork`) estava visível com intensidade de sinal máxima (100), tornando menos provável a hipótese de alcance insuficiente ou problema de antena neste caso, sem descartá-la apenas por esse resultado.

## Tentativas de conexão

A primeira tentativa direta falhou devido a um parâmetro de segurança ausente:

```
$ nmcli device wifi connect "HomeNetwork" password "<REDACTED_WIFI_PASSWORD>"

Erro: 802-11-wireless-security.key-mgmt: propriedade está faltando.
```

A segunda abordagem foi criar manualmente o perfil de conexão, definindo explicitamente `key-mgmt` e a senha:

```
$ nmcli connection add type wifi ifname wlan0 con-name "HomeNetwork" ssid "HomeNetwork"
$ nmcli connection modify "HomeNetwork" wifi-sec.key-mgmt wpa-psk
$ nmcli connection modify "HomeNetwork" wifi-sec.psk "<REDACTED_WIFI_PASSWORD>"
$ nmcli connection up "HomeNetwork"

Erro: Ativação da conexão falhou: Não foi possível encontrar a rede Wi-Fi
Dica: use "journalctl -xe NM_CONNECTION=<uuid> + NM_DEVICE=wlan0" para obter mais detalhes.
```

Para investigar a hipótese de problema nas credenciais, criei uma rede de testes pessoal (`TestHotspot`) e a utilizei como controle:

```
$ nmcli device wifi connect "TestHotspot" password "<EXAMPLE_WIFI_PASSWORD>" ifname wlan0

Erro: nenhuma rede com SSID "TestHotspot" foi encontrada.
```

```
$ nmcli connection add type wifi ifname wlan0 con-name "TestHotspot" ssid "TestHotspot"
$ nmcli connection modify "TestHotspot" wifi-sec.key-mgmt wpa-psk
$ nmcli connection modify "TestHotspot" wifi-sec.psk "<EXAMPLE_WIFI_PASSWORD>"
$ nmcli connection modify "TestHotspot" 802-11-wireless.bssid "02:AA:BB:CC:DD:10"
$ nmcli connection up "TestHotspot"

Erro: Ativação da conexão falhou: Não foi possível encontrar a rede Wi-Fi
```

O mesmo erro se repetiu mesmo em uma rede de testes totalmente controlada por mim, tornando menos provável a hipótese de senha incorreta/configuração de rede e apontando para um problema em uma camada inferior da pilha (driver/firmware).

## Investigação do BSSID

Para eliminar a hipótese de ambiguidade entre vários pontos de acesso compartilhando o mesmo SSID, a conexão foi fixada em um BSSID específico:

```
$ nmcli connection modify "HomeNetwork" 802-11-wireless.bssid "02:AA:BB:CC:DD:01"
$ nmcli connection up "HomeNetwork"

Erro: Ativação da conexão falhou: Não foi possível encontrar a rede Wi-Fi
```

O erro persistiu de forma idêntica mesmo ao fixar o BSSID exato, tornando menos provável a hipótese de roaming/ambiguidade de APs e reforçando a hipótese de falha de autenticação/associação no nível do driver.

## Logs do NetworkManager

```
$ sudo journalctl -u NetworkManager -b --no-pager | tail -100

device (wlan0): Activation: (wifi) access point 'HomeNetwork' has security, but secrets are required.
device (wlan0): state change: config -> need-auth
device (wlan0): Activation: (wifi) connection 'HomeNetwork' has security, and secrets exist. No new secrets needed.
Config: added 'key_mgmt' value 'WPA-PSK WPA-PSK-SHA256 FT-PSK SAE FT-SAE'
Config: added 'psk' value '<hidden>'
device (wlan0): supplicant interface state: disconnected -> authenticating
device (wlan0): supplicant interface state: authenticating -> disconnected
device (wlan0): supplicant interface state: disconnected -> scanning
device (wlan0): supplicant interface state: scanning -> authenticating
device (wlan0): supplicant interface state: authenticating -> disconnected
...
device (wlan0): Activation: (wifi) association took too long, failing activation
device (wlan0): state change: config -> failed (reason 'ssid-not-found')
device (wlan0): Activation: failed for connection 'HomeNetwork'
device (wlan0): state change: failed -> disconnected
```

O padrão se repetia ciclicamente: `disconnected → scanning → authenticating → disconnected`, sem avançar para `configuring`/`ip-config`, até atingir o tempo limite e falhar com o motivo `ssid-not-found`. Esse é o sintoma central: o supplicant reconhece a rede durante a varredura, mas nunca conclui o handshake de autenticação, comportamento típico de um driver com suporte parcial ao chipset.

## Identificação do driver

```
$ sudo ethtool -i wlan0

driver: rtl8xxxu
version: 7.0.0-29-generic
firmware-version: N/A
bus-info: 2-1.6.2:1.0
supports-statistics: yes
```

O driver ativo era `rtl8xxxu`, um driver genérico integrado ao kernel para diversos chipsets Realtek. Ele reconhecia o hardware e permitia a varredura; o diagnóstico indicou suporte incompleto ao RTL8188FTV neste ambiente, explicando a falha de associação recorrente.

## Identificação do kernel

```
$ uname -r

7.0.0-29-generic
```

Identificar o kernel em execução é importante porque o DKMS compila o módulo especificamente contra os headers da versão ativa. Um módulo compilado para um kernel diferente não será carregado normalmente.

## Investigação dos módulos

```
$ lsmod | grep -E 'rtl8xxxu|rtl8188fu|r8188eu'

rtl8xxxu    315392  0
mac80211   1933312  1 rtl8xxxu
cfg80211   1536000  2 mac80211,rtl8xxxu
```

Foi confirmado que, dos três drivers consultados, apenas `rtl8xxxu` estava carregado. Essa saída não comprova se módulos alternativos (`rtl8188fu`, `r8188eu`) estavam disponíveis, mas não carregados.

## Instalação do driver

```
$ apt policy rtl8188fu-dkms

Nota: Não é possível encontrar o pacote rtl8188fu-dkms
```

O pacote `rtl8188fu-dkms` não foi encontrado nos repositórios Ubuntu configurados no host de testes; por isso, o driver substituto foi compilado manualmente a partir do código-fonte via DKMS.

```
$ sudo apt update
$ sudo apt install -y git dkms build-essential linux-headers-$(uname -r)

git já é a versão mais nova (1:2.53.0-1ubuntu1).
dkms já é a versão mais nova (3.2.2-1ubuntu1).
build-essential já é a versão mais nova (12.12ubuntu2.26.04.2).
linux-headers-7.0.0-29-generic já é a versão mais nova (7.0.0-29.29).
Resumo: Atualizando: 0, Instalando: 0, Removendo: 0, Não atualizando: 4
```

Todas as dependências necessárias (`git`, `dkms`, `build-essential` e headers do kernel ativo) já estavam presentes no sistema.

## Código-fonte do driver

O driver foi obtido do projeto open source **rtl8188fu** (kelebek333), mantido especificamente para o chipset RTL8188FU/RTL8188FTV.

```
$ git clone https://github.com/kelebek333/rtl8188fu.git

Cloning into 'rtl8188fu'...
Receiving objects: 100% (997/997), 9.21 MiB
Resolving deltas: 100% (512/512), done.
```

## DKMS

**DKMS (Dynamic Kernel Module Support)** é um framework que automatiza a recompilação de módulos de kernel de terceiros sempre que o kernel é atualizado, evitando a necessidade de recompilar manualmente o driver a cada nova versão.

O processo exigiu algumas tentativas antes de funcionar corretamente (consulte [Erros encontrados](#erros-encontrados)):

```
$ cd rtl8188fu
$ sudo dkms status

rtl8188fu/1.0: added
```

```
$ sudo dkms build rtl8188fu/1.0

Sign command: /usr/bin/kmodsign
Signing key: /var/lib/shim-signed/mok/MOK.priv
Public certificate (MOK): /var/lib/shim-signed/mok/MOK.der
Building module(s).................................. done.
Signing module /var/lib/dkms/rtl8188fu/1.0/build/rtl8188fu.ko
```

```
$ sudo dkms install rtl8188fu/1.0

Installing /lib/modules/7.0.0-29-generic/updates/dkms/rtl8188fu.ko.zst
Running depmod.... done.
```

```
$ sudo dkms status

rtl8188fu/1.0, 7.0.0-29-generic, x86_64: installed
```

## Erros encontrados

O diagnóstico não foi linear, e os erros abaixo fazem parte do processo real:

| Erro | Causa | Resolução |
|---|---|---|
| `sudo: './dkms-install.sh': command not found` | O projeto não fornece um script de instalação com esse nome | Usar diretamente o fluxo padrão do `dkms` (`dkms install`) |
| `Error! Could not find module source directory` | `dkms install ./rtl8188fu` foi executado de dentro do próprio diretório do módulo, produzindo um caminho relativo inválido | Voltar ao diretório home (`cd ~`) e referenciar `./rtl8188fu` a partir dele |
| Compilação interrompida com `Ctrl+C` (`^C`) | Interrupção manual durante a compilação inicial | Foi necessário verificar o estado com `dkms status` antes de tentar novamente |
| `Error! DKMS tree already contains: rtl8188fu/1.0` | Nova tentativa de `dkms install` após o módulo já estar registrado (embora a compilação anterior tivesse sido interrompida) | Verificar o estado real com `dkms status` em vez de reinstalar do zero |
| Estado `added` (não `built`/`installed`) em `dkms status` | O registro do módulo ocorre antes da compilação; a interrupção deixou o módulo "registrado, mas não compilado" | Executar explicitamente `dkms build` e depois `dkms install` para o módulo já registrado |

Esses erros mostram exatamente por que `dkms status` é uma ferramenta central: informa em qual etapa do ciclo (`added` → `built` → `installed`) o módulo se encontra, permitindo retomar do ponto correto em vez de começar novamente.

## Substituição do driver

Com `rtl8188fu` compilado e instalado, o driver genérico `rtl8xxxu` foi colocado na blacklist para evitar conflito entre os dois módulos disputando o mesmo hardware:

```
$ echo "blacklist rtl8xxxu" | sudo tee /etc/modprobe.d/rtl8xxxu.conf

blacklist rtl8xxxu
```

```
$ sudo update-initramfs -u

update-initramfs: Generating /boot/initrd.img-7.0.0-29-generic
```

```
$ sudo reboot
```

## Reinicialização e validação

Após a reinicialização, o driver ativo na interface era `rtl8188fu`:

```
$ sudo ethtool -i wlan0

driver: rtl8188fu
version: 7.0.0-29-generic
firmware-version:
bus-info: 2-1.6.2:1.0
supports-statistics: no
```

## Validação do Wi-Fi

```
$ nmcli device status

DEVICE  TYPE      STATE                   CONNECTION
enp2s0  ethernet  connected               netplan-enp2s0
wlan0   wifi      connected               HomeNetwork
lo      loopback  connected (externally)  lo
```

```
$ nmcli device wifi list

IN-USE  BSSID              SSID              MODE   CHAN  RATE        SIGNAL
   *    02:AA:BB:CC:DD:01  HomeNetwork       Infra  4     130 Mbit/s  94
        02:AA:BB:CC:DD:02  NeighborNetwork1  Infra  7     130 Mbit/s  84
        02:AA:BB:CC:DD:04  NeighborNetwork2  Infra  4     130 Mbit/s  50
```

Com o novo driver, a mesma rede que falhava constantemente (`HomeNetwork`) associou-se e conectou-se normalmente, sem alteração de senha, SSID ou configuração do NetworkManager. Isso sustenta o diagnóstico de que o driver era responsável no ambiente testado, e não a configuração da rede.

## Configuração IP

```
$ ip addr show wlan0

2: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP
    link/ether 02:00:00:00:00:01 brd ff:ff:ff:ff:ff:ff
    inet 192.168.50.222/24 brd 192.168.50.255 scope global dynamic noprefixroute wlan0
       valid_lft 86123sec preferred_lft 86123sec
    inet6 <IPv6_REDACTED>/64 scope global temporary dynamic
    inet6 <IPv6_REDACTED>/64 scope global dynamic mngtmpaddr noprefixroute
    inet6 <IPv6_REDACTED>/64 scope link noprefixroute
```

A interface recebeu normalmente um endereço IPv4 via DHCP (`192.168.50.222/24`). Os endereços IPv6 foram omitidos deste documento por privacidade.

## Validação do roteamento

```
$ ip route

default via 192.168.50.1 dev enp2s0 proto dhcp src 192.168.50.230 metric 100
default via 192.168.50.1 dev wlan0 proto dhcp src 192.168.50.222 metric 600
192.168.50.0/24 dev enp2s0 proto kernel scope link src 192.168.50.230 metric 100
192.168.50.0/24 dev wlan0 proto kernel scope link src 192.168.50.222 metric 600
```

Com ambas as interfaces ativas, havia duas rotas padrão simultâneas, com prioridade para Ethernet devido à métrica menor (100 contra 600). Isso é importante para o teste de isolamento abaixo: com Ethernet ainda conectada, um `ping` bem-sucedido por si só não comprova que o tráfego passa pelo Wi-Fi.

## Testes de conectividade

```
$ ping -c 4 8.8.8.8

PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=109 time=72.3 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=109 time=179 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=109 time=95.0 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=109 time=73.8 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
```

```
$ ping -c 4 google.com

PING google.com (<IPv6_REDACTED>) 56 data bytes
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 43.929/44.369/44.747/0.304 ms
```

Conectividade IPv4 direta e resolução DNS confirmadas. O endereço IPv6 retornado pela consulta de `google.com` foi omitido por privacidade.

## Teste de isolamento da Ethernet

Para validar que o tráfego de Internet dos testes registrados estava passando pelo Wi-Fi e não estava "oculto" pela Ethernet (que tinha métrica menor e, portanto, prioridade), a interface Ethernet foi desconectada manualmente:

```
$ nmcli device disconnect enp2s0

Dispositivo "enp2s0" desconectado com sucesso.
```

```
$ nmcli device status

DEVICE  TYPE      STATE                   CONNECTION
wlan0   wifi      connected               HomeNetwork
lo      loopback  connected (externally)  lo
enp2s0  ethernet  disconnected            --
```

```
$ ip route

default via 192.168.50.1 dev wlan0 proto dhcp src 192.168.50.222 metric 600
192.168.50.0/24 dev wlan0 proto kernel scope link src 192.168.50.222 metric 600
```

Com a Ethernet completamente fora do caminho, restava apenas a rota por `wlan0`:

```
$ ping -c 4 8.8.8.8

PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=109 time=106 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=109 time=73.9 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=109 time=72.6 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=109 time=72.9 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
```

```
$ ping -c 4 google.com

PING google.com (<IPv6_REDACTED>) 56 data bytes
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 45.409/45.924/46.136/0.300 ms
```

Com Ethernet desconectada, a conectividade IPv4 e a resolução DNS continuaram funcionando, demonstrando que o tráfego de Internet observado nos testes passava **exclusivamente pelo Wi-Fi**, agora utilizando o driver `rtl8188fu`.

## Validação final

| Teste | Resultado |
|---|---|
| Adaptador USB detectado | PASS |
| Interface Wi-Fi detectada | PASS |
| Redes detectadas | PASS |
| Conexão inicial (driver `rtl8xxxu`) | FAIL |
| Driver identificado | PASS |
| Driver específico instalado (`rtl8188fu` via DKMS) | PASS |
| `rtl8188fu` carregado | PASS |
| Conexão Wi-Fi | PASS |
| Endereço IPv4 obtido | PASS |
| Rota padrão pelo Wi-Fi | PASS |
| Conectividade com a Internet | PASS |
| Resolução DNS | PASS |
| Ethernet desconectada | PASS |
| Internet somente pelo Wi-Fi | PASS |

## Lições de diagnóstico

1. Detectar hardware não significa que o driver funciona plenamente.
2. Ver uma rede Wi-Fi não garante associação bem-sucedida.
3. Logs são essenciais para diagnosticar problemas no NetworkManager; neste caso, `ssid-not-found` após uma varredura completa foi compatível com falha de autenticação/associação, mas a mensagem sozinha não exclui problemas de sinal ou configuração.
4. Identificar o módulo ativo do kernel (`ethtool -i`) é uma etapa inicial crítica de diagnóstico.
5. DKMS permite compilar e acompanhar módulos externos para o kernel em execução.
6. Um ping bem-sucedido com Ethernet conectada não comprova que o Wi-Fi transporta o tráfego; métricas de roteamento podem ocultar o caminho real.
7. Desconectar Ethernet oferece uma validação mais forte da conectividade Wi-Fi no cenário testado.
8. O diagnóstico deve ser orientado por evidências: fixar o BSSID, criar uma rede de testes controlada e consultar `dkms status` entre as tentativas foram etapas que ajudaram a restringir hipóteses uma a uma, em vez de adivinhar.

## Habilidades demonstradas

- Diagnóstico em Linux
- NetworkManager
- `nmcli`
- `iproute2`
- `ethtool`
- `journalctl`
- Módulos de kernel
- DKMS
- Diagnóstico de Wi-Fi
- Gerenciamento de drivers
- Roteamento
- Testes de conectividade
- Testes de DNS
- Diagnóstico pela linha de comando

## Conclusão

O problema inicial, um adaptador Wi-Fi detectado, mas incapaz de se associar a qualquer rede, foi resolvido identificando corretamente o driver ativo (`rtl8xxxu`), substituindo-o por um driver específico do chipset (`rtl8188fu`, compilado via DKMS) e validando a conectividade, inclusive por meio de um teste de isolamento que demonstrou que o tráfego de Internet testado passava exclusivamente pela interface Wi-Fi. O caso reforça a importância de diagnosticar na camada correta (driver) em vez de insistir em ajustes de configuração quando os sintomas (varredura funciona, associação falha) apontam para outra causa.

## Nota técnica e limites do registro

Este é um registro histórico, não uma garantia de compatibilidade com kernels atuais ou com outros adaptadores. Um sinal forte, a mensagem `ssid-not-found` ou a presença de um módulo em `lsmod` não comprovam isoladamente a causa da falha nem a disponibilidade de outros módulos. A conclusão se apoia na sequência de evidências deste caso, especialmente a troca do driver e o teste de isolamento. Os comandos de blacklist, atualização do initramfs e reinicialização alteram o host; antes de repeti-los, verifique a compatibilidade e mantenha um caminho alternativo de acesso. O driver externo não teve sua segurança nem sua compatibilidade futura avaliadas neste registro.

[Créditos de desenvolvimento](../../../README.md#créditos-de-desenvolvimento) · [Índice dos laboratórios](../../README.md) · [Início](../../../README.md) · [Laboratório anterior](../01-descoberta-de-rede/README.md)

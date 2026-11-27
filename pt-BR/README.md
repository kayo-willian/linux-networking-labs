# Laboratórios de Redes no Linux

<div align="center">

[![Read in English](https://img.shields.io/badge/READ%20IN%20ENGLISH-0B3D91?style=for-the-badge)](../README.md)
[![Documentação técnica](https://img.shields.io/badge/DOCUMENTA%C3%87%C3%83O%20T%C3%89CNICA-1E293B?style=for-the-badge)](docs/README.md)

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP-2563EB?style=flat-square)
![NetworkManager](https://img.shields.io/badge/NetworkManager-475569?style=flat-square)
[![Licença MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-2563EB?style=flat-square)](../LICENSE)

**Hosts Linux reais, saídas reais de terminal e redes investigadas com evidências.**

</div>

Uma coleção crescente de laboratórios práticos de redes que exploram sistemas Linux reais, passando dos ambientes simulados do Cisco Packet Tracer para a configuração de redes no Linux.

Cada laboratório documenta os comandos executados, as saídas reais coletadas, os problemas que encontrei ao longo do caminho e o que realmente aprendi ao resolvê-los, não apenas o resultado final.

## Laboratórios

| Laboratório | O que o registro abrange |
| --- | --- |
| [01 · Descoberta de rede no Linux](docs/laboratorios/01-descoberta-de-rede/README.md) | Leitura da interface cabeada do Ubuntu, rota DHCP, cache de vizinhos e resolvedor DNS local. |
| [02 · Diagnóstico de Wi-Fi USB Realtek](docs/laboratorios/02-diagnostico-de-wi-fi/README.md) | Falha de associação, erros de compilação DKMS, substituição do driver e isolamento da Ethernet para validar o Wi-Fi. |

## Escopo técnico

| Área | Evidência registrada |
| --- | --- |
| Interfaces e endereçamento | Estado das interfaces, endereços IPv4/IPv6, DHCP |
| Roteamento e descoberta de vizinhos | Gateway padrão, métricas de rotas, entradas ARP/NDP |
| Resolução de nomes | Configuração do resolvedor DNS local e testes de conectividade DNS |
| Diagnóstico sem fio | Identificação USB, logs do NetworkManager, identificação de módulos do kernel e DKMS |
| Validação | Troca de driver, associação, DHCP, roteamento e isolamento da Ethernet |

## Documentação

- [Índice da documentação técnica](docs/README.md)
- [Índice da documentação em inglês](../docs/README.md)
- [Laboratórios relacionados no Packet Tracer](https://github.com/kayo-willian/packet-tracer-labs)

Os laboratórios numerados estão em `docs/labs/`; as versões completas em português brasileiro estão em `pt-BR/docs/laboratorios/`, a partir da raiz do repositório. Cada idioma aponta para o outro. As transcrições de terminal, erros e resultados registrados são preservados; são observações históricas, não novos testes nem garantias universais de compatibilidade.

## Créditos de desenvolvimento

No Lab 02, o ChatGPT (GPT-5.6 Luna) auxiliou na interpretação das saídas dos comandos e dos logs do NetworkManager, na formulação de hipóteses sobre falhas de associação, na identificação do problema do driver, na instalação via DKMS e na resolução de seus erros, na revisão do teste de isolamento da Ethernet e na organização do registro. Executei e validei os comandos na minha própria máquina Ubuntu.

## Licença

[MIT](../LICENSE).

[Estudos de Redes - Dia 30/11/26]

# Redes: Dia 01 (30/11/2026) 

## Modelo OSI

O modelo OSI é um padrão que organiza a comunicação em rede. Ele possui 7 camadas, descritas aqui da 7ª até a 1ª:

| Camada | Nome | Função | PDU | Exemplos | Equipamentos | Resumo |
|---|---|---|---|---|---|---|
| 7º | Aplicação | Interface de rede para softwares e usuários finais | Dados/Mensagens | HTTP, HTTPS, FTP, SMTP, POP3, DNS | Gateways, firewalls de aplicação | Ponte direta entre os programas que usamos todo dia |
| 6º | Apresentação | Formatação, tradução, criptografia e compressão de dados | Dados | JSON, HTML, CSV, TLS/SSL, JPEG | Gateways | Tradutor e segurança |
| 5º | Sessão | Estabelece, mantém, sincroniza e encerra sessões entre aplicações | Dados | NetBIOS, RPC, SMB, NFS | Gateways | Organizador de chamada |
| 4º | Transporte | Entrega ponta a ponta, controle de fluxo e confiabilidade | Segmento (TCP) e datagrama (UDP) | TCP, UDP | Firewalls, load balancers | Serviço de entrega, a logística da rede |
| 3º | Rede | Endereçamento lógico e roteamento entre redes diferentes | Pacote | IPv4, IPv6, ICMP, OSPF, BGP | Roteadores, switches layer 3 | Coloca o endereço de origem e de destino, como numa encomenda |
| 2º | Enlace de dados | Endereçamento físico (MAC), controle de acesso ao meio e detecção de erros na mesma rede | Quadro (frame) | Ethernet, Wi-Fi (IEEE 802.11), MAC, LLC | Switches, bridges e placas de rede | Entregador local que usa o MAC para levar os dados na mesma rede |
| 1º | Física | Transmissão de bits brutos por sinais elétricos, ópticos ou de rádio | Bit | Cabos (par trançado, fibra óptica), Bluetooth, NFC, rádio | Hubs, repetidores, cabos e conectores | A estrada por onde os dados viajam em forma de impulsos e ondas |

## Modelo TCP/IP

O modelo TCP/IP é o que a internet usa de fato. Tem 4 camadas, que agrupam as 7 do OSI:

| Camada TCP/IP | Equivale no OSI | Função | PDU | Exemplos | Equipamentos | Resumo |
|---|---|---|---|---|---|---|
| Aplicação | 7, 6 e 5 | Interface com o usuário, formatação dos dados e controle de sessão | Dados | HTTP, HTTPS, DNS, FTP, SMTP, DHCP, TLS | Gateways, firewalls de aplicação | Onde os programas conversam com a rede |
| Transporte | 4 | Entrega ponta a ponta, controle de fluxo e confiabilidade | Segmento (TCP) e datagrama (UDP) | TCP, UDP | Firewalls, load balancers | A logística da entrega, que garante (TCP) ou não (UDP) que chegou |
| Internet | 3 | Endereçamento lógico e roteamento entre redes | Pacote | IPv4, IPv6, ICMP, OSPF | Roteadores, switches layer 3 | O endereço de origem e destino da encomenda |
| Acesso à rede | 2 e 1 | Endereçamento físico (MAC) e transmissão dos bits no meio | Quadro (frame) e bit | Ethernet, Wi-Fi, ARP | Switches, placas de rede, cabos | A entrega local e a estrada física |


## Tipos de Dados ( data types ) :
|---|---|

| 1° | Dados Volubtários ( Volunteer data ) | Dados que você fornece de maneira consciente, sabendo o que está fornecendo e para quem.
| 2° | Dados Inferidos ( Infered Data ) | Dados que estão sendo coletados pela susas atividades, Como utilização de cartões de crédito ( mostrando onde está, onde a compra foi feita e o padrão de consumo)
| 3° | Dados de observação ( Observed Data ) | Dados que são gerados pela captura de informações individuais, por exemplo serviço de localização do celular.

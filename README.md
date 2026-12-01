# LAB-Redes-e-Cyber
Repositório de documentos para atualização diária na progressão de estudos


Objetivo 
Realizar a criação de um portfolio e aprofundar os conhecimentos em redes e Cybersecurity, a ideia não é virar um especialista amanhã, mas documentar e projetar em passos como vou me desenvolvendo e não perder o ritmo (ou foco)

[Rotina]

Primeiro dia 30/11/26 - O que fiz neste grande primeiro dia, Realizei o estudo da Base de redes e Cybersecurity. 

Abaixo mais detalhado para consultas futuras.

Redes --> Tabela OSI e TCP/IP, modelos de transmissão e tipos de data.

Tabela OSI em resumo é uma tabela de padronização para maneira de comunicação, a mesma possuí 7 Layers, irei descrever do 7° até o 1°

| Camada | Nome | Função | PDU | Exemplos | Equipamentos

| 7° | Aplicação | Interface de rede para softwares e usuários finais | Dados/Mensagens | HTTP,HTTPS,FTP,SMTP,POP3,DNS | Gateways, Firewalls de aplicação. Resumo : Ponte direta entre os programas que usamos todo dia.
| 6° | Apresentação | Formatação, Tradução, Criptografia e Compreensão de dados | Dados | Json,HTML,CSV,TLS/SSL,JPEG | Gateways Resumo: Tradutor e Segurança.
| 5° | Sessão | Estabelece, mantem, sincroniza e encerra sessões entre aplicações | Dados | NetBIos, RPC, SMB, NFS | Gateways Resumo : Organizador de chamada.
| 4° | Transporte | Entrega ponta a ponta, controle de fluxo e confiabilidade | Segmento (TCP) e Datagrama ( UDP) | TCP e UDP | Firewalls, Loadbalancers Resumo : Serviço de entrega / Logística de rede
| 3° | Rede | Endereçamento lógico e roteamento entre diferentes Redes | Pacote | Ipv4,Ipv6,ICMP,OSPF,BGP | Roteadores, Switches Layer 3  Resumo : Coloca o endereço de origem e de destino (igual uma encomenda)
| 2° | Enlace de dados | Endereçamento físico (MAC), Controle de acesso ao meio e detecção de erros da mesma rede | Quadro (Frame) | Ethernet, Wifi (IEEE 802.11) MAC, LLC | Switches, Bridges e placas de rede Resumo : Entregador local que usa o endereço MAC para levar os dados na mesma rede.
| 1° | Física | Transmissão de bits brutos por sinais elétricos, ópticos ou rádio | Bit | Cabos (par trançado, fibra óptica), Bluetooth, NFC, sinais de rádio | Hubs, Repetidores, cabos e conectores Resumo : A estrada por onde os dados viajam em forma de impulsos e ondas.



 
Cybersecurity --> Tipos de dados Corporativos, Cubo de McCumber e alguns tipos de invasões.  

Tipos de dados : 

1. dados Tradicionais --> Detalhes de compra e vendas, atividades de operações organizacionais básicas
2. Propriedades intelectuais --> Marcas registradas, patentes. 
3. Dados Financeiros --> Número de conta, CVV, movimentações, investimentos e afins.


Cubo de Mccumber :
9 elementos do cubo: 

3 princípios (confidencialidade, integridade e disponibilidade)  : 

1. Confidencialidade --> é um conjunto de regras que evita a divulgação de dados sensíveis para pessoas, recursos ou processos não autorizados. Os métodos incluem, Criptografia de dados, processo de identidade e autenticação de dois fatores
2. Integridade --> Garante que as informações ou os processos do sistema sejam protegidos contra modificações intencionais ou acidentais. Uma maneira de garantir a integridade é usar a função Hash ou soma de verificação
3. Disponibilidade -- > Significa que os ousuários autorizados conseguem acessar os sistemas de dados de onde estiverem e quando precisarem. Mantendo sistemas operacionais e Softarwares atualizados [NUNCA ESQUEÇA O BACKCUP]

3 estados dos dados (armazenamento, transmissão e processamento) : 

1. Armazenamento --> Refere-se a dados armazenados na memória ou em um dispositivo de armazenamento permanten ( ex : Disco rigido ) ou uma unidade de estado sólido em repouso.
2. Transmissão --> Referese a dados que trafegam entre sistemas de informações ( dados em transito)
3. Processamento --> O processamento refere-se aos dados que estão sento utilizados para executar uma operação ( Como atualizar um registro da banca de dados) [dados em processo]

3 salvaguardas (tecnologia, políticas e pessoas) : 

1. Tecnologia --> Se refere a soluções de software e Hrdware
2. Políticas --> Se refere a medidas administrativas para informar e conscientizar o lado humano, criando uma base de informações para que se tenha um padrão de respostas para incidentes. 
3. Conscientização --> Treinamento e educação, são as medidas adotadas por uma organização para garantir que usuários tenham o conhecimento sobre as possíveis ameaçãs e ações que podem tomar para proteger as informações.

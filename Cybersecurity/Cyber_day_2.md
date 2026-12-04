# Cybersecurity: 04/12/2026

Resumo do dia: tipos de malware, ataques de senha, dispositivos de segurança, tipos de firewall e sistemas IDS e IPS.

## Tipos de malware

| Tipo | Descrição |
|---|---|
| Spyware | Feito para rastrear e monitorar você: acompanha sua atividade on-line e pode registrar todas as teclas pressionadas, além de capturar quase todos os seus dados, incluindo informações pessoais confidenciais, como dados bancários on-line. Faz isso modificando as configurações de segurança do dispositivo, e muitas vezes se junta a um software legítimo ou a cavalos de troia |
| Adware | Normalmente instalado junto com algumas versões de software. Projetado para exibir anúncios automaticamente ao usuário, em geral pelo navegador (enche a tela de anúncios e normalmente vem com spyware) |
| Backdoor | Usado para obter acesso não autorizado, ignorando os procedimentos de autenticação. Com isso, hackers obtêm acesso remoto a recursos de uma aplicação e podem emitir comandos remotos no sistema. Funciona em segundo plano e normalmente é difícil de detectar |
| Ransomware | "Sequestra" a máquina, criptografando os dados e liberando-os apenas após o pagamento de um resgate |
| Scareware | Usa o medo do usuário para fazê-lo realizar uma ação específica, infectando o computador por meio de um executável que promete reverter a situação |
| Rootkit | Cria um backdoor no dispositivo para que invasores acessem remotamente, alterem privilégios e modifiquem arquivos do sistema ( difícil de ser detectado ) |
| Vírus | Programa que é executado e se replica em outros arquivos, podendo destruir arquivos ou fazer imagens aparecerem na tela (pode ser nocivo ou não) |
| Cavalo de Troia | Parece um software legítimo, mas, assim que executado, começa a explorar os privilégios do usuário |
| Worm | Malware que se replica de uma máquina para outra. Após a infecção inicial causada pelo usuário, não exige mais a participação dele e se espalha rapidamente pela rede |

## Outros ataques

| Ataque | Descrição |
|---|---|
| Man-in-the-middle (MITM) | O invasor assume o controle do dispositivo sem que o usuário saiba e redireciona os dados para o seu próprio dispositivo. Existe também a versão mobile, o MITMO |
| SEO poisoning | Usa plataformas de busca, como o Google, para direcionar usuários a páginas mal-intencionadas, impulsionando a página com palavras-chave e monitoramento de tendências |

## Tipos de ataques de senha

| Ataque | Descrição |
|---|---|
| Password spraying | Usa senhas comuns em vários usuários até conseguir acesso a alguma conta |
| Ataque de dicionário | Testa sistematicamente cada palavra de um dicionário, ou de uma lista de palavras frequentes, como senha, tentando invadir uma conta protegida |
| Força bruta (brute force) | Testa todas as combinações possíveis de letras, números e símbolos no espaço da senha até conseguir acesso |
| Rainbow table (arco-íris) | As senhas não são armazenadas em texto puro, e sim como hash (valor numérico que identifica os dados). O ataque usa uma tabela de hashes pré-computados e compara até encontrar uma correspondência |
| Interceptação de tráfego | Intercepta texto sem formatação ou criptografia durante uma comunicação para obter informações ou até acesso |

## Dispositivos de segurança

| Dispositivo | Descrição |
|---|---|
| Roteadores | Usados principalmente para interconectar segmentos de rede, mas geralmente também oferecem recursos básicos de filtragem de tráfego. Ajudam a definir quais computadores de um segmento podem se comunicar com quais outros segmentos |
| Firewall | Analisa melhor o tráfego de rede e identifica comportamentos mal-intencionados que precisam ser bloqueados. Pode aplicar políticas de segurança sofisticadas ao tráfego que passa por ele |
| IPS (prevenção de intrusão) | Usa um conjunto de assinaturas de tráfego para identificar e bloquear tráfego e ataques mal-intencionados |
| VPN (rede privada virtual) | Permite que funcionários remotos usem um túnel criptografado seguro em seus computadores móveis e se conectem com segurança à rede da empresa. Também pode interconectar filiais à rede central |

## Tipos de firewall

| Tipo | Descrição |
|---|---|
| Camada de rede | Filtra as comunicações com base nos endereços IP de origem e destino |
| Camada de transporte | Filtra as comunicações com base nas portas de origem e destino e nos estados das conexões |
| Camada de aplicação | Filtra as comunicações de acordo com o aplicativo ou programa em serviço |
| Sensível ao contexto (context-aware) | Filtra as aplicações com base no usuário, dispositivo, função, tipo de aplicativo e perfil de ameaça |
| Servidor proxy | Filtra solicitações de conteúdo da web, como URLs, nomes de domínio e tipos de mídia |
| Servidor proxy reverso | Fica na frente de servidores web e os protege, oculta, descarrega e distribui o acesso a eles |
| NAT (Network Address Translation) | Oculta ou mascara os endereços privados dos hosts da rede |
| Baseado em host | Filtra portas e chamadas de serviço em um único sistema operacional |

## IDS e IPS

| Sistema | Descrição |
|---|---|
| IDS (sistema de identificação de intrusão) | Pode ser um dispositivo dedicado ou uma ferramenta em um servidor, firewall ou sistema operacional, como Windows ou Linux. Varre os dados comparando com um banco de regras ou assinaturas de ataque, em busca de tráfego malicioso. Se detecta correspondência, registra a detecção e cria um alerta para o administrador. **Não toma nenhuma ação e, portanto, não impede o ataque: apenas notifica** |
| IPS (sistema de prevenção de intrusão) | Pode bloquear ou negar tráfego com base em uma regra ou em correspondência de assinatura |

Um dos sistemas de IDS/IPS mais famosos é o **Snort**.

[Dia 04/12/2026]

Resumo do dia : Tipos de Malwares,  Ataques de senhas, Dispositivos de segurança, Tipos de Firewall e Sistema IDS e IPS

Tipos de malware : 

Spyware : Feito para rastrear e monitorar você, monitorando sua atividade on-line e pode registrar todas as teclas que você presisona, bem como parturar quase todos os seus dados, incluindo informações pessoais confidenciais, como dados bancários Online.
Como ele faz isso  ? Modificando as configurações de segurança do seu dispositivos, muitas vezes o spyware se junta a um software legitmo ou a cabalos de troia. 

Adware : Normalmente instaldo com algumas versões de softare é projetado para fornecer anúncios automaticamente ao usuário, normalmente através de um navegador web ( ele enche sua tela de anuncions, normalmente vem com Spyware ). 

Backdoor : é usado para obter acesso não autorizado, ignorarndo os procedimento de autenticação. Como resultado, hackers podem obter acesso remoto a recursos em uma aplicação e emitir comandos de sistema remoto, Funciona em segundo plano (normalmenteé difíficl de se detectar)

Ramsonware : " Sequestra' sua maquina, criptografando os dados e liberando apenas após receber uma espécie da pagamento.

Scareware : Utiliza o medo do usuário para fazer o mesmo realizar uma ação especifica, infectando seu computador atráves de um executavel que promete reverter a situação. 

Rootkit : Este é responsável por criar um backdoor em seu dispositivo para que os invasores o utilizem acessando remotamente e alterando privilegios e modificar os arquivos dos sistemas. 

Vírus : É um progrmama de computdaro que é executado e se replica em outros arquivos, podendo destruir arquivos ou fazer imagens aparecerem em sua tela. ( pode ser nocivo ou não )

Cavalo de troia : Parece ser um software legitimo, mas assim que executado começa a explorar privilégios de usuário. 

Worms : Malware que se replica de uma maquia a outra, após a infecção inicial causada pelo usuário, não exigem a participação do usuário e se espalham rapidamente pela rede. 

Man in the middle ( MITM) : Invasor assume o dispositivo sem que o usuário saiba e redicericona os dados para seu dispositio ( este tipo de invasão também tem a versão Mobile MITMO)

SEO Poisoning : Utiliza plataformas de pesquisa como google, para realizar o direcionamento de usuários para paginas mal intencionadas. Faz isso impulsionando essa página através de palavras chaves de pesquisa e monitoramento de tedencias.

Tipos de ataques de senha : 

Password spraying : Utiliza senhas comuns em Varios usuários até conseguir acesso a alguma conta. 

Ataquece Dicionário : um hacker testa sistematicamente acada palavra do dicionário ou uma lista de palavaras com ferqueência, como senha na tentativa de invadir uma conta protegida por ela. 

Brute force attack ( ataque de força bruta) : Utiliza todas as combinações possíveis de letras, números e simbolos no espaço da senha até conseguir acesso.

Rainbow attack (Ataque Arco-iris) : Senhas em sistema não são armazenadas em texto sem formatação, mas sim em HASH (HASH = valores numericos que iedenitificam exclusivamente dados), O ataque arco-iris é quando se usa um dicinário de hashes pré computados e suas senhas fazendo uma comparação até que se tenha uma correspondência.

Interceptação de Trafego : Interceptar um texto sem formatação ou criptografia dentro de uma comunicação para obter informações ou até mesmo acesso. 


Dispositivos de segurança : 

Roteadores : Emboras os roteadores seja usados principalmente para interconectar vários segmentos de redes, eles geralmente também fornecem recusrsos básicos de filtragem de trafégo. Essas informações podem ajudá-lo a definir quais computadores de um detereminado segmento de rede pode se comunicar com quais segmentos de rede.

Firewall : os firewalls podem analisa melhor o rafégo de rede e identificar comportamentos mal intencionados que precisam ser bloqueados. Os firewalls podem ter politicas de segurança sofisticadas aplicadas no trafego que passa por eles. 

Sistema IPS (  prevensão de invasão ) : Os sistemas IPS usuam um conjunto de assinaturas de trafego que correspondem e bloqueiam tráfego e ataques mal-intencionados. 

Redes Privadas Virtuais ( VPN ) :  O sistema de VPN oernute que os funcionarios remotos usem um túnel cirptografado seguro em seus computadores móveis e se conectem com segurança à rede da empresa. O sistema VPN também pode interconectar com segurança a filias na rede central.

Tipos de Firewall : 

Firewall de camada de rede : isso filtra as comunicações com base nas endereços de IP de origem e destino

Firewall de camada de transporte : Filtras as comunicações com base nas portas de dados de origem e destino bem como nos estados de conexões

Firewall de camada de aplicação : Filtra as comunicações de acordo com um aplicativo/ programa em serviço

Firewall sensível ao contexto ( Context-aware ) : Filtra as aplicações com base no usuário, dispositivo, função, tipo de aplicativo e prefil de ameaça. 

Servidor Proxy : Filtras solicitações de conúda da web como URL'S, nomes de dmonio e tipos de midia

Servidor Proxy reverso : Colocados na frente de servidos web, os servidores proxy reversos protegem, ocultam, descarregam e distribuim o acesso aos servidores web. 

Network address Translation ( NAT ) firewall : Este firewall oculta ou mascara endereços privados dos hosts da rede. 

Firewall baseado em host : Filtra portas e chamdas de serviços em um único sistema operacional. 

Sistema IDS e IPS 

Sistema IDS ( Sistema de identifcação de intrusão ) : Pode ser um dispositivo dedidcado ou uma das várias ferramentas em um servidor, firewall ou até mesmo um sistema operacional de computador host, como windows ou linux, que faz a varredura de dados em um banco de dados de regras ou assinaturas de ataque, uma busca trafégo malicioso.
Se uma corresponcia for detectada o IDS registrará a detecção de registros e criara um alerta para o administrador de rede. Ele não tomara nenhuma ação portanto, não impedira o ataque. IDS apenas notifica.

Sistema IPS ( Sistema de prevenção de invasão ) : Um IPS pode bloquer ou negar tráfego com base um uma regre positiva o ucorresposndencia de assinatura. Um dos sistemas mais famosos de IDS/IPS é o SNORT

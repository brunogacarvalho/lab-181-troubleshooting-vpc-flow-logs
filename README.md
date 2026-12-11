# Lab 18 - Lab 181 - Troubleshooting a VPC (VPC Flow Logs)

Documentação do laboratório prático **Resolução de Problemas em VPCs e Análise de VPC Flow Logs**, realizado durante o programa **AWS re/Start** em parceria com a **Escola da Nuvem**.

## 1. Problema / Contexto

Em ambientes na nuvem, quando um site ou servidor para de responder ou bloqueia o acesso administrativo da equipe, o problema geralmente está nas regras de caminho da rede (rotas) ou nos bloqueios de segurança (firewalls). Além disso, sem registros de tráfego ativados, a equipe técnica fica sem visibilidade para descobrir de onde vêm as tentativas de invasão ou por que uma conexão foi recusada.

O desafio deste laboratório foi investigar um ambiente já montado onde o site da cafeteria não carregava no navegador e o acesso ao servidor via terminal estava bloqueado, além de ativar a auditoria de tráfego da rede para identificar conexões rejeitadas.

## 2. Objetivo

Diagnosticar e corrigir falhas de conectividade em uma rede virtual (**Amazon VPC**) utilizando exclusivamente comandos via terminal (**AWS CLI**), além de ativar os **VPC Flow Logs** para armazenar e filtrar registros de tráfego bloqueado (`REJECT`) no **Amazon S3**.

## 3. Solução

O diagnóstico e a correção foram executados em três etapas principais pela linha de comando a partir da instância `CLI Host`:

- **Auditoria de Tráfego (`VPC Flow Logs`):** Criação de um bucket dedicado no Amazon S3 (`flowlog######`) e ativação dos VPC Flow Logs na `VPC1` para registrar todo o tráfego (`ALL`) aceito e rejeitado nas interfaces de rede.
- **Correção de Rota Pública (Desafio #1):** Após verificar que a instância `Cafe Web Server` estava ativa e com portas liberadas, identificou-se que a tabela de rotas da sub-rede pública não possuía uma saída padrão para a internet. Foi adicionada a rota `0.0.0.0/0` apontando para o Internet Gateway, restabelecendo o carregamento do site no navegador.
- **Liberação de Bloqueio de Rede (Desafio #2) e Análise de Logs:** Remoção da regra restritiva no **Network ACL** (regra `40`) que impedia o acesso administrativo via EC2 Instance Connect, seguida pelo download, descompactação (`gunzip`) e filtragem (`grep`) dos logs no terminal para isolar pacotes `REJECT` e tentativas de conexão SSH na porta `22`.

## 4. Ferramentas

- **Amazon VPC e VPC Flow Logs:** Rede virtual isolada (`VPC1`), tabelas de rotas, Network ACLs e captura de fluxo de pacotes.
- **Amazon EC2 e Linux:** Instância administrativa (`CLI Host`) e servidor de aplicação (`Cafe Web Server`).
- **AWS CLI:** Diagnóstico e correção de rotas e regras de rede por linha de comando (`describe-instances`, `describe-route-tables`, `create-route`, `describe-network-acls`, `delete-network-acl-entry`).
- **Amazon S3:** Armazenamento centralizado dos arquivos compactados (`.gz`) gerados pelos VPC Flow Logs.
- **Utilitários Linux (`nmap`, `gunzip`, `grep`):** Varredura de portas, descompactação de arquivos de log e filtragem de registros de tráfego bloqueado (`REJECT`).

## 5. Resultado

Todos os problemas de conectividade foram resolvidos e auditados:
- Os VPC Flow Logs ficaram ativos (`ACTIVE`) na `VPC1`, gravando continuamente os eventos de tráfego no bucket S3.
- Após a inclusão da rota padrão para o Internet Gateway, o site voltou a responder imediatamente no navegador com a mensagem `"Hello From Your Web Server!"`.
- Após o ajuste no Network ACL, o acesso via EC2 Instance Connect ao `web-server` foi restabelecido, e a análise via `grep` comprovou o registro detalhado das tentativas de acesso bloqueadas (`REJECT`) com IP de origem, porta de destino e horário.

### Evidências

#### VPC Flow Logs ativos na VPC1 com destino ao Amazon S3
![VPC Flow Logs ativos na VPC1](images/01_vpc_flow_logs_active.png)

#### Servidor web acessível no navegador após correção da tabela de rotas
![Servidor web funcionando após ajuste de rota](images/02_web_server_working_route_fix.png)

#### Análise dos VPC Flow Logs filtrando pacotes rejeitados (REJECT)
![Filtragem de registros REJECT nos VPC Flow Logs](images/03_instance_connect_nacl_and_logs.png)

## 6. Aprendizados

- **Ordem lógica de diagnóstico em redes AWS:** Ao investigar uma falha de acesso a um servidor EC2, é fundamental seguir uma sequência estruturada: conferir primeiro se a instância está rodando, depois validar Security Groups, em seguida checar as **Route Tables** (se há caminho de ida e volta para a internet) e, por fim, inspecionar os **Network ACLs** (regras numeradas de bloqueio na sub-rede).
- **Diferença entre Security Group e Network ACL:** Enquanto o Security Group atua no nível da instância e permite apenas regras de liberação, o Network ACL atua no nível da sub-rede e suporta regras explícitas de bloqueio (`DENY`) avaliadas por ordem numérica.
- **Cuidado com o diretório ao filtrar logs no terminal:** Ao executar comandos de busca como `grep -rn REJECT .`, é essencial estar dentro da pasta onde os logs do S3 foram extraídos (`~/flowlogs`), evitando ler arquivos locais da pasta inicial do usuário.

## 7. Conteúdos Interativos

Acesse a [página do laboratório](https://brunogacarvalho.github.io/lab-181-troubleshooting-vpc-flow-logs/) para revisar os principais conceitos por meio de 8 flashcards interativos.

## 8. Créditos

Laboratório realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)

Laboratório realizado como parte da formação em Computação em Nuvem AWS.

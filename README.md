# Laboratório AWS — Amazon RDS Multi-AZ e Secrets Manager

Projeto de aprendizado prático sobre **bancos de dados relacionais gerenciados**, **alta disponibilidade** e **proteção de credenciais** na AWS. O laboratório cobre a criação de uma instância **Amazon RDS MySQL com implantação Multi-AZ**, armazenamento de credenciais no **AWS Secrets Manager**, rotação automática de senhas, conexão **SSL/TLS** e teste de **failover** com verificação da sincronização dos dados.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, ARN ou dado de conta real é publicado aqui.

## Objetivos

- Provisionar uma instância Amazon RDS MySQL com implantação Multi-AZ.
- Entender o funcionamento de replicação síncrona e failover automático.
- Criar e recuperar segredos de banco de dados com o AWS Secrets Manager.
- Ativar a rotação automática de senhas com uma função Lambda.
- Configurar criptografia em trânsito com SSL/TLS.
- Executar um teste de failover e validar a sincronização dos dados.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **RDS Multi-AZ** | Instância primária e réplica síncrona em Zonas de Disponibilidade diferentes |
| **Failover automático** | Promoção da réplica quando a primária é reiniciada ou falha |
| **Endpoint DNS** | Uso de um endpoint estável, sem depender do IP da instância |
| **Secrets Manager** | Armazenamento seguro das credenciais do banco |
| **Rotação de segredos** | Atualização periódica da senha por função Lambda |
| **SSL/TLS** | Criptografia do tráfego entre cliente e banco |
| **CloudWatch Logs** | Exportação de logs do mecanismo para observabilidade |

## Cenário

Uma aplicação precisa de um banco MySQL disponível mesmo durante falhas de infraestrutura. A solução usa uma instância RDS Multi-AZ, com endpoint DNS estável e réplica síncrona em outra AZ. As credenciais ficam no Secrets Manager, com rotação automática, e o cliente se conecta usando SSL/TLS. Um host de comandos (CommandHost) executa testes de conexão, valida o certificado e simula um failover com registro contínuo de heartbeats no banco.

## Arquitetura

![Arquitetura do laboratório RDS Multi-AZ com Secrets Manager](images/arquitetura-rds-multi-az.svg)

Fluxo resumido:

- O **CommandHost** recupera as credenciais no Secrets Manager e conecta no endpoint do RDS usando SSL/TLS.
- O **RDS MySQL Multi-AZ** mantém uma réplica síncrona em outra Zona de Disponibilidade.
- O **Secrets Manager** usa uma função **Lambda** para rotacionar a senha periodicamente.
- Os logs do banco são enviados ao **CloudWatch Logs** para auditoria e diagnóstico.

## Pré-requisitos

- Ambiente AWS com permissões para RDS, Secrets Manager, Lambda, EC2 e CloudWatch.
- Familiaridade básica com MySQL, bancos relacionais e alta disponibilidade.
- Acesso ao Console de Gerenciamento da AWS.
- Host de comandos (CommandHost) com AWS CLI, cliente MySQL e o certificado `global-bundle.pem` do RDS.

## Passo a passo (resumo da prática)

### 1) Criar o banco RDS MySQL Multi-AZ

1. Abrir **Aurora and RDS** → **Bancos de dados** → **Criar banco de dados**.
2. Selecionar **Configuração completa** e o mecanismo **MySQL**.
3. Em **Modelos**, escolher **Produção**.
4. Em **Disponibilidade e durabilidade**, selecionar **Implantação de instância Multi-AZ (2 instâncias)**.
5. Configurar:
   - **Identificador:** `RDSLabDB`
   - **Usuário mestre:** valor fornecido pelo laboratório
   - **Gerenciamento de credenciais:** autogerenciada
   - **Classe:** `db.t3.micro`
   - **Armazenamento:** SSD de uso geral (gp3)
6. Em conectividade, usar a VPC do laboratório, o grupo de sub-redes do banco, acesso público **Não** e o security group de banco fornecido.
7. Exportar os tipos de log disponíveis para o **CloudWatch Logs**.
8. Em configurações adicionais:
   - **Banco inicial:** `MyRDSLab`
   - **Backups automatizados:** habilitados, retenção de 10 dias
   - **Janela de manutenção:** domingo, 23:00 UTC, 1 hora
9. Criar o banco.

> O laboratório também disponibiliza uma instância pré-provisionada chamada `mydb` para permitir a continuidade das atividades enquanto a nova instância é criada.

### 2) Criar o segredo no Secrets Manager

1. Abrir **Secrets Manager** → **Armazenar um novo segredo**.
2. Escolher **Credenciais para um banco de dados do Amazon RDS**.
3. Informar usuário e senha do banco e selecionar a chave `aws/secretsmanager`.
4. Selecionar o banco `mydb`.
5. Definir um nome para o segredo, por exemplo `mydbsecret-<identificador>`.
6. Revisar e armazenar o segredo.

### 3) Recuperar o segredo

- Pelo console: abrir o segredo → **Visão geral** → **Recuperar o valor do segredo**.
- Pela AWS CLI, usando um identificador/ARN de exemplo:

```bash
aws secretsmanager get-secret-value \
  --secret-id <SECRET_ARN> \
  --version-stage AWSCURRENT
```

> Em produção, não armazene senhas em variáveis de ambiente nem em arquivos de configuração. O ideal é que a aplicação consulte o Secrets Manager em tempo de execução e use uma identidade IAM com permissão mínima.

### 4) Ativar a rotação automática

1. Na página do segredo, abrir a aba **Alternância**.
2. Editar a configuração e ativar a **alternância automática**.
3. Definir o intervalo de **30 dias**.
4. Selecionar a função Lambda de rotação fornecida pelo laboratório.
5. Salvar e acompanhar a configuração da rotação.

### 5) Conectar com SSL/TLS

No CommandHost, ajustar a permissão do certificado e conectar ao banco:

```bash
chmod 600 global-bundle.pem
mysql -h <ENDPOINT> \
  --ssl-ca=/caminho/global-bundle.pem \
  --ssl-verify-server-cert \
  -u <USUARIO> -P 3306 -p <BANCO>
```

Dentro do cliente MySQL, executar `STATUS;` e confirmar que a linha `SSL` mostra uma cifra em uso, por exemplo `TLS_AES_256_GCM_SHA384`. Isso indica que a conexão está criptografada e que o certificado do servidor foi validado.

### 6) Testar o failover Multi-AZ

1. No CommandHost, preparar o banco e a tabela de teste com o script auxiliar do laboratório.
2. Executar o script de teste de failover, que grava heartbeats continuamente.
3. No console do RDS, selecionar o banco `mydb` → **Ações** → **Reboot**.
4. Marcar **Reboot With Failover?** e confirmar.
5. Acompanhar no terminal o período de indisponibilidade e a retomada da conexão.
6. Observar no resumo do teste:
   - horário de início e fim da falha;
   - duração da indisponibilidade;
   - hostname do nó antes e depois do failover;
   - último registro de sincronização gravado.
7. Reconectar ao banco e consultar a tabela de sincronização para confirmar que os dados foram replicados para o novo nó primário.

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Instância RDS | Banco MySQL criado com implantação Multi-AZ |
| Secrets Manager | Segredo criado e recuperável pelo console e pela AWS CLI |
| Rotação | Senha atualizada automaticamente a cada 30 dias |
| SSL/TLS | `STATUS` mostra cifra em uso e certificado validado |
| Failover | Conexão cai temporariamente e volta no novo nó primário |
| Sincronização | Registros de heartbeat permanecem disponíveis após o failover |
| Logs | Eventos do banco visíveis no CloudWatch Logs |

## Boas práticas

- Usar Multi-AZ para reduzir indisponibilidade em falhas e manutenção.
- Não permitir acesso público ao banco; manter instâncias em sub-redes privadas.
- Armazenar credenciais no Secrets Manager e aplicar permissão mínima de leitura.
- Exigir SSL/TLS e validar o certificado do servidor nas conexões.
- Habilitar backups automatizados e testar a recuperação periodicamente.
- Monitorar logs, métricas e eventos de failover no CloudWatch.
- Nunca versionar senhas, chaves, ARNs sensíveis ou dumps de banco.

## Limpeza / encerramento

- Encerrar o ambiente de laboratório ao final da prática.
- Se estiver em uma conta própria, remover a instância RDS, o segredo e a função de rotação criados para o teste.
- Excluir snapshots manuais que não sejam mais necessários.
- Revisar recursos de EC2 e CloudWatch associados ao laboratório.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-rds-multi-az.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

---

**Data da atividade:** 13 de outubro de 2026.

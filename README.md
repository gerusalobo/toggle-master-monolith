# Deploy de Aplicação Monolitica na AWS com  EC2 + RDS

------

## **1. Identificação do Projeto**

- **Projeto:** Toggle Master
- **Fase:** 01 - MVP Monolítico e Infraestrutura AWS
- **Integrantes:** Turma 3DLC - Grupo 53
- **Data de Entrega:** [29/04/2026]

------

## **2. Análise de Arquitetura**

*ToggleMaster* é uma API de gerenciamento de Feature Flags desenvolvida em Python com Flask, conectada a um banco de dados PostgreSQL, e containerizada com Docker.

Caracteriza-se como um monólito, pois seus componentes estão organizados, executados e implantados como uma única unidade coesa, sem separação física ou lógica significativa entre domínios.

Esta conclusão pode ser alcançada a partir da análise das seguintes características observadas no projeto:

### 2.1 Codebase Único

A aplicação possui um único codebase centralizado, com ponto de entrada no arquivo [app.py](http://app.py), onde estão concentrados:

- Endpoints (camada de apresentação);
- Acesso a dados.

Não há separação clara em camadas ou módulos independentes. Esse padrão resulta em alto acoplamento e baixa modularidade.

**Ex:**

Mais de uma rota chama o mesmo método de conexão para realizar as transações no banco de dados. Caso esse método falhe, a maior parte do sistema seria comprometido.

```python
@app.route('/flags', methods=['GET'])
def get_flags():
    try:
        conn = get_db_connection() //Primeira chamada
        cur = conn.cursor(cursor_factory=RealDictCursor)
        cur.execute("SELECT name, is_enabled FROM flags ORDER BY name")
        flags = cur.fetchall()
    except Exception as e:
        return jsonify({"error": "Erro interno no servidor ao buscar as flags", "details": str(e)}), 500
    finally:
        if 'cur' in locals() and not cur.closed:
            cur.close()
        if 'conn' in locals() and not conn.closed:
            conn.close()
    return jsonify(flags), 200
@app.route('/flags/<string:name>', methods=['GET'])
def get_flag_status(name):
    try:
        conn = get_db_connection() //Segunda chamada
        cur = conn.cursor(cursor_factory=RealDictCursor)
        cur.execute("SELECT name, is_enabled FROM flags WHERE name = %s", (name,))
        flag = cur.fetchone()
    except Exception as e:
        return jsonify({"error": "Erro interno no servidor ao buscar a flag", "details": str(e)}), 500
    finally:
        if 'cur' in locals() and not cur.closed:
            cur.close()
        if 'conn' in locals() and not conn.closed:
            conn.close()
    if flag:
        return jsonify(flag), 200
    return jsonify({"error": "Flag não encontrada"}), 404
```

![image-20260530122924079](./image-20260530122924079.png)

*Estrutura de arquivos do projeto*

### 2.2 Deploy Único

O processo de build e deploy ocorre como uma única unidade:

- A aplicação é executada como um único serviço;
- Não há divisão em múltiplos artefatos implantáveis;
- Qualquer alteração exige redeploy completo.
- Trecho do docker-compose.yaml

```yaml
services:
  app:
    build: .
    ports:
      - "5000:5000"
```

Mesmo com uso de container, não há decomposição em serviços independentes, mantendo o modelo monolítico.

### 2.3 Banco de Dados Compartilhado

A aplicação utiliza um único banco de dados relacional (PostgreSQL), compartilhado por todos os componentes:

- Modelo centralizado de persistência;
- Forte consistência (ACID);
- Dependência direta entre lógica de aplicação e estrutura do banco.

Esse padrão reforça o acoplamento e impede escalabilidade independente de partes do sistema.

```yaml
db:
    image: postgres:13
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=togglemaster
    volumes:
      - postgres_data:/var/lib/postgresql/data/
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d togglemaster"]
      interval: 10s
      timeout: 5s
      retries: 5
```

### 2.4 Execução em Processo Único

Toda a aplicação roda em um único processo:

- Não há comunicação via rede entre componentes;
- Ausência de APIs internas ou mensageria;
- Chamadas são feitas de forma direta (in-process).

Esse modelo reduz complexidade, mas limita evolução para arquiteturas distribuídas.

### 2.5 Baixa Flexibilidade Tecnológica

A aplicação é totalmente implementada em Python, sem abstrações que permitam heterogeneidade tecnológica:

- Não há possibilidade de adoção de tecnologias distintas por domínio;
- Evolução tecnológica ocorre de forma acoplada.

### 2.6 Vantagens e Desvantagens para o MVP

### 2.6.1 Vantagens

| **Categoria**                              | **Descrição da Análise**                                     |
| ------------------------------------------ | ------------------------------------------------------------ |
| **Desenvolvimento mais rápido**            | A arquitetura simples permite iteração rápida dando espaço para focar mais em implementação do que em configuração e gerenciamento de infraestrutura. |
| **Deploy simples**                         | Um único container é o suficiente para subir a parte da aplicação. E outro para a base de dados. Um único artefato para build e deploy |
| **Debugging e testes mais diretos**        | Toda a stack em python e em um único serviço facilitam a depuração e os testes pois não é necessária uma rastreabilidade de um fluxo de informações complexo. |
| **Simplificação da consistência de dados** | Transações ACID no PostgreSQL garantem consistência imediata |

### 2.6.2 Desvantagens

| **Categoria**               | **Descrição da Análise**                                     |
| --------------------------- | ------------------------------------------------------------ |
| **Lock-in de tecnologia**   | A aplicação está presa a utilização de python e caso o sistema cresça, isto pode diminuir a flexibilidade na hora de contratar novas pessoas para o projeto. |
| **Acoplamento forte**       | Todo endpoint depende da mesma função `get_db_connection()`. Como consequência, uma mudança na schema do banco afeta todos os endpoints simultaneamente.único artefato para build e deploy |
| **Migração futura custosa** | Se o MVP virar sucesso e precisar virar microsserviços será necessária uma refatoração complexa e custosa. |

------

## **3. Análise dos 12-Factor App**

> **Objetivo:** Avaliar a aderência da aplicação aos princípios de aplicações modernas.

| **Fator**                  | **Status (Atende/Ajuste)**                                   | **Justificativa / Plano de Ação**                            |
| -------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **I. Codebase**            | Parcialmente Atende a necessidade atual, porém, existe uma oportunidade para ajuste, sendo ela, criar subdiretórios dentro do repo, sendo esses diretórios dedicados para arquivos de config (yml, xml, etc…) um outro diretório para scripts. | Esta sendo utilizado o GitHub para melhor controle de versões da aplicação e afins.O plano de ação neste caso é efetuar a criação dos diretórios mencionados na coluna 'Status' |
| **II. Dependencies**       | **PostgreSQL 14** escolhido para estabilidade e menor quebra de compatibilidade;  **EC2** usada por controle, flexibilidade e isolamento; **Gunicorn** como servidor WSGI para produção. | **Imediato:** criar `requirements.txt` travado; usar `venv` ou `poetry` para isolamento; configurar Gunicorn para produção; **Curto prazo:** gerar lockfile (`poetry.lock` ou `pip‑freeze`) e CI que valida instalação; **Médio prazo:** containerizar imagem Docker com dependências; publicar imagem no ECR; testar compatibilidade cliente/servidor PostgreSQL. |
| **III. Config**            | Parcialmente atende VPC com duas sub‑redes (pública/privada);  SG `proj-3DLCT-SG` permite SSH 22 apenas para IPs dos admins e TCP 5000 para API; SG `ec2-rds-1` permite 5432 apenas da EC2; RDS Single‑AZ em sub‑rede privada; sub‑rede privada criada por requisito de db‑group. | Mover secrets para **AWS Secrets Manager** ou **SSM Parameter Store**; injetar `DATABASE_URL` e credenciais via variáveis de ambiente na EC2; usar SSM Session Manager ou bastion para SSH; padronizar uso de `$PORT` e documentar nomes de SG. |
| **IV. Backing Services**   | Runtime Python - Atendido Gunicorn - Atendido Containerização (Docker) - Atendido | Python - Documentar versão; travar em CI; usar mesma versão na EC2/Docker. Gunicorn - Configurar `gunicorn` com `--workers` e systemd/service file. Containerização (Docker) - Containerização Local, configurar EKS |
| **V. Build, Release, Run** | Parcialmente atende Deploy atual é manual (`python app.py`); sem artefato/release formal. | Criar pipeline CI (GitHub Actions) que gera artefato/imagem, cria tag de release e documenta release ID. |
| **VI. Processes**          | Parcialmente atende App roda como processo único e pode manter estado local; não há workers configurados. | Rodar com **Gunicorn** (`--workers`), tornar stateless; mover persistência para RDS/S3;  gerenciar processo com systemd. |
| **VII. Port Binding**      | App escuta porta 5000; não padroniza `$PORT` nem bind `0.0.0.0`. | Ajustar para `--bind 0.0.0.0:$PORT`; usar variável `PORT` via env;  documentar SG para porta. |
| **VIII. Concurrency**      | Parcialmente atende Sem estratégia de concorrência;  single worker/process. | Definir workers (`gunicorn --workers N`), avaliar worker class (sync/async);  planejar ASG/ALB em fases futuras. |
| **IX. Disposability**      | Parcialmente atende Sem handling de SIGTERM; startup/shutdown não otimizados;  sem health checks. | Implementar trap SIGTERM, shutdown gracioso, endpoints `/health` e `/ready`; usar systemd with Restart policies. |
| **X. Dev/Prod Parity**     | Diferenças entre local e EC2 (DB, envs, serviços); `.env` local usado. | Padronizar ambiente com Docker/AMI; usar same DB schema; CI roda testes de integração contra staging RDS. |
| **XI. Logs**               | Logs gravados em arquivos locais; sem streaming centralizado. | Emitir logs para stdout; configurar CloudWatch Logs na EC2; padronizar formato (JSON) para observabilidade. |
| **XII. Admin Processes**   | Tarefas administrativas executadas manualmente via SSH; sem processo one‑off formal. | Executar migrations e comandos one‑off via SSM Run Command ou `docker run --rm`;  documentar procedimentos e permissões. |


------

## **4. Infraestrutura e Decisões Técnicas**

> **Objetivo:** Detalhar as escolhas de provisionamento na AWS.

### 4.1 Problemas identificados:

Instalação e Ativação:

- Durante a instalação em ambiente Ubuntu 24.04 numa t3.micro foi necessário ativar essa biblioteca para permitir a instalação dos requerimentos:
  - libpq-dev python3-dev build-essential

Erro identificado:

![image-20260530122950008](./image-20260530122950008.png)

O PostgreSQL 13 usado no docker na fase de teste local, não estava disponível para seleção no RDS por ter terminado o suporte, dessa forma, usamos no RDS o PostreSQL 14, por entendermos que tinha menos alterações que um 17.

Para fazer o teste de conexão com o banco e validar as configurações de segurança, instalamos o postgresql na EC2

```bash
sudo apt install postgresql-client -y
```

E acessamos o banco diretamente:

```bash
psql -h "proj-3dclt-rds-db.cs5ayiqio5aa.us-east-1.rds.amazonaws.com" -U postgres -d postgres -p 5432
```

![image-20260530123003369](./image-20260530123003369.png)

Apesar de acessar o banco, a tabela de flags ainda não foi criada.

É necessário nesse momento rodar o comando de export das credenciais de conexão com o banco:

```bash
exportDB_HOST='proj-3dclt-rds-db.cs5ayiqio5aa.us-east-1.rds.amazonaws.com'
exportDB_NAME='postgres'
exportDB_USER='postgres'
exportDB_PASSWORD=<senha>
```

E na sequencia, para criar a tabela no banco da aplicação foi usado o seguinte comando:

```bash
flask init-db
```

![image-20260530123017038](./image-20260530123017038.png)

- Ao tentar rodar o gunicorn tivemos um erro.

```bash
gunicorn --bind 0.0.0.0:5000 app:app
```

![image-20260530123027491](./image-20260530123027491.png)

Para ajustá-lo precisamos rodar o comando abaixo para instalar o setuptools antigo, pq removeram o `pkg_resources` da nova versão e o gunicorn 20 ainda depende dele:

```bash
python -m pip install "setuptools<81"python -c "import pkg_resources; print('OK')"
```

Para rodar o gunicorn no venv foi necessário ajustar o comando:

```bash
venv/bin/gunicorn --bind 0.0.0.0:5000 app:app
```

Dessa forma foi possível acessar a aplicação externamente:

![image-20260530123044808](./image-20260530123044808.png)

![image-20260530123051596](./image-20260530123051596.png)

### 4.2 Lições Aprendidas

Aprendemos que não é possível mudar uma máquina de rede, ou alterar o IP de uma subnet, precisando recriar as máquinas.

### 4.3 Decisões Tomadas

Foi decidido usar uma EC2 para suportar a aplicação em Python e o RDS para o banco.

O PostgreSQL 13 usado no docker na fase de teste local, não estava disponível para seleção no RDS por ter terminado o suporte, dessa forma, usamos no RDS o PostreSQL 14, por entendermos que tinha menos alterações que um 17.

Foi estruturado uma única VPC, com 3 subnets, sendo 2 privadas e uma pública, onde o EC2 foi colocado na pública com a aplicação web, conectado a um internet gateway para acesso externo, e o banco RDS no grupo de subnets privadas em duas AZ com acesso apenas via SG do EC2.

Foram configurados 3 Security Groups:

No EC2 temos:

- proj-3DLCT-SG com rotas de entrada:
  - SSH 22 para os IPs dos Administradores
  - TCP 5000 para o acesso a API
- ec2-rds-1 que faz a conexão direta com o SG do RDS: rds-ec2-1, pela porta 5432 para o acesso ao postgres.

![image-20260530123104812](./image-20260530123104812.png)

No Banco RDS:

- rds-ec2-1 que faz a conexão direta com o SG do EC2: ec2-rds-1, pela porta 5432 para o acesso ao postgres.

![image-20260530123118641](./image-20260530123118641.png)

A VPC, foi configurada com 2 sub-redes privadas e uma publica:

![image-20260530123126668](./image-20260530123126668.png)

A necessidade da segunda subrede-privada foi para a criação do db-group que exigia duas sub-regiões apesar do banco selecionado ser o Single-AZ.

> *“Your request to create DB instance proj-3dclt-rds-db didn't work. You can't create a db.t3.micro database instance because no subnets exist in Availability Zones with sufficient capacity for VPC and storage type : gp2 for db.t3.micro. Please first create at least one new subnet; choose from these Availability Zones: us-east-1c, us-east-1a, us-east-1d, us-east-1b, us-east-1f.”*

![image-20260530123140865](./image-20260530123140865.png)

Por esse deploy ter por finalidade os testes do MVP da Aplicação, foi decidido não usar IP fixo ou domínio para não onerar o teste, mas apenas um Internet Gateway permitindo o acesso a API de pela rede pública.

### **4.4 Gestão de Credenciais**

Por ser um MVP decidimos não usar o cofre de senhas, e foi usado o procedimento de exportação de credenciais na ativação da aplicação.

```bash
exportDB_HOST='proj-3dclt-rds-db.cs5ayiqio5aa.us-east-1.rds.amazonaws.com'
exportDB_NAME='postgres'
exportDB_USER='postgres'
exportDB_PASSWORD=<senha>
```

### **4.5 Procedimento de Ativação da Aplicação após instalação/reinicialização da EC2**

Rodar os export das credenciais do Banco.

E rodar os comandos de ativação da aplicação:

```bash
source venv/bin/activate
venv/bin/gunicorn --bind 0.0.0.0:5000 app:app
```

------

## **5. Estimativa de custo e comparação**

Para a estimativa de custo, foram selecionados os recursos mínimos e necessários e a região com o menor custo operacional, para ter o menor gasto durante os testes do MVP.

Como a Amazon EC2 é um serviço “On-Demand”, seus custos foram calculados com base na utilização de 100% dos recursos alocados, ou seja, caso forem consumidos apenas 50% dos recursos, o usuário pagará apenas 50% do valor mostrado.

A região **US EAST (N. Virginia)** se destacou devido ao seu baixo custo operacional e melhor latência.

![image-20260530123154447](./image-20260530123154447.png)

Para fim de comparação, também foi calculado os custos de hospedagem na região **South America (São Paulo)** que tem o maior custo entre as regiões.

![image-20260530123212737](./image-20260530123212737.png)

Nas configurações atuais, observou-se um aumento de aproximadamente 92% no custo mensal da hospedagem, sendo grande parte desse incremento atribuída ao Amazon RDS.

## **6. Links e Evidências**

### 6.1 Arquitetura AWS Cloud

[TechChalenge1_AWS_GL.drawio](https://drive.google.com/file/d/1puaJ190sXVsqhgGgqJaT9oKKyCFhProZ/view?usp=sharing)

![image-20260530123222885](./image-20260530123222885.png)

### 6.2 Video

https://www.youtube.com/watch?v=g09v1336vjU

<div align="center">
  
  <h1>🚀 Automação Serverless: Lambda e S3 (Completo)</h1>

  <p>
    Este projeto demonstra a criação de um fluxo de trabalho serverless robusto e automatizado na AWS, utilizando <strong>AWS Lambda</strong> para processamento sob demanda e <strong>Amazon S3</strong> como fonte de eventos e armazenamento.
    <br>
    O principal objetivo é processar dados ou arquivos de forma assíncrona, garantindo escalabilidade e baixo custo.
  </p>

  <p>
    <img src="https://img.shields.io/badge/AWS-Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white" alt="AWS Lambda Badge">
    <img src="https://img.shields.io/badge/Amazon-S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white" alt="Amazon S3 Badge">
    <img src="https://img.shields.io/badge/IAC-CloudFormation-orange?style=for-the-badge&logo=amazoncloudformation&logoColor=white" alt="CloudFormation Badge">
    <img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python Badge">
  </p>
</div>

<br>

<h2 id="caso-de-uso-exemplo">🎯 Caso de Uso (Exemplo: Processamento de Imagens)</h2>

<p>A arquitetura implementa um sistema de processamento de mídia: sempre que um novo arquivo (imagem) é carregado no bucket de entrada, a Lambda é acionada para **redimensionar** e **otimizar** a imagem, armazenando o resultado no bucket de saída.</p>

<h3 id="arquitetura-e-fluxo">Arquitetura e Fluxo de Eventos</h3>

<ol>
  <li><strong>Upload:</strong> Usuário envia uma imagem (<code>full-res.jpg</code>) para o <code>S3-INPUT-BUCKET</code>.</li>
  <li><strong>Trigger:</strong> O S3 emite um evento <code>ObjectCreated</code>.</li>
  <li><strong>Execução:</strong> A Lambda Function é acionada, lendo o objeto.</li>
  <li><strong>Processamento:</strong> O código Python redimensiona a imagem usando uma biblioteca (ex: Pillow).</li>
  <li><strong>Output:</strong> A imagem processada é salva no <code>S3-OUTPUT-BUCKET</code> (ex: <code>resized/full-res.jpg</code>).</li>
  <li><strong>Log:</strong> Registros de execução são enviados ao CloudWatch.</li>
</ol>


<h2 id="pre-requisitos">📋 Pré-requisitos</h2>

<p>Para construir e implantar este projeto, você precisará:</p>

<ul>
  <li><a href="https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html">AWS CLI</a> (Configurado com credenciais válidas).</li>
  <li><a href="https://www.python.org/downloads/">Python</a> (Versão 3.x).</li>
  <li><a href="https://pip.pypa.io/en/stable/installation/">PIP</a> e <a href="https://docs.aws.amazon.com/lambda/latest/dg/lambda-python-how-to-create-deployment-package.html#lambda-python-package-dependencies">ferramentas de empacotamento</a>.</li>
</ul>

<h2 id="estrutura-do-repositorio">📁 Estrutura do Repositório</h2>

<pre><code>.
├── lambda_function/
│   ├── index.py              # Código Python da Lambda Function
│   └── requirements.txt      # Dependências do Python (ex: Pillow, boto3)
├── infrastructure/
│   └── cloudformation.yaml   # Template IaC para provisionar todos os recursos
├── scripts/
│   ├── deploy-iac.sh         # Script para automatizar o deploy do CloudFormation
│   └── package-lambda.sh     # Script para criar o pacote .zip da Lambda
└── README.md
</code></pre>

<h2 id="implantacao-deployment">⚙️ Implantação (Deployment)</h2>

<p>Siga os passos para preparar o código e provisionar a infraestrutura.</p>

<h3 id="1-preparar-a-funcao-lambda">1. Preparar a Função Lambda</h3>

<p>O código da Lambda Function precisa ser compactado junto com suas dependências (bibliotecas de terceiros):</p>

<pre><code># Instala as dependências no diretório local e cria o .zip
sh scripts/package-lambda.sh
</code></pre>

<h3 id="2-variaveis-de-ambiente-e-parametros">2. Variáveis de Ambiente e Parâmetros</h3>

<p>O template <code>cloudformation.yaml</code> utiliza parâmetros para definir nomes de buckets e o nome da função, garantindo a reutilização.</p>

| Variável | Tipo | Descrição |
| :--- | :--- | :--- |
| <code>INPUT_BUCKET_NAME</code> | Parâmetro CFN | Nome do bucket que acionará a função. |
| <code>OUTPUT_BUCKET_NAME</code> | Variável Lambda | Definida no CloudFormation. Usada pelo <code>index.py</code> para saber onde salvar o resultado. |
| <code>IMAGE_QUALITY</code> | Variável Lambda | Parâmetro de configuração do código (ex: 80% de qualidade). |

<h3 id="3-executar-o-deploy-iac">3. Executar o Deploy IaC</h3>

<p>Implante a stack do CloudFormation, que fará o upload do arquivo <code>deployment-package.zip</code>, criará os buckets e configurará o trigger:</p>

<pre><code># Executa o deploy da stack
sh scripts/deploy-iac.sh
</code></pre>

<p>O script <code>deploy-iac.sh</code> deve incluir comandos para empacotar o template (se houver recursos locais, como o zip da Lambda) e executar o <code>aws cloudformation deploy</code>.</p>

<h2 id="permissoes-iam">🔐 Permissões IAM (Role da Lambda)</h2>

<p>É crucial que o IAM Role da Lambda Function possua as permissões mínimas necessárias (Princípio do Menor Privilégio).</p>

<pre><code>{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": "arn:aws:s3:::*INPUT_BUCKET_NAME*/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::*OUTPUT_BUCKET_NAME*/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "arn:aws:logs:*:*:*"
        }
    ]
}
</code></pre>

<h2 id="teste-e-monitoramento">✅ Teste e Monitoramento</h2>

<h3 id="teste-manual">Teste Manual</h3>
<p>Após o deploy, realize um teste de ponta a ponta:</p>
<pre><code># 1. Faça o upload de uma imagem de teste
aws s3 cp my-large-photo.png s3://[NOME-DO-BUCKET-INPUT]/

# 2. Verifique o bucket de saída
aws s3 ls s3://[NOME-DO-BUCKET-OUTPUT]/
</code></pre>

<h3 id="monitoramento">Monitoramento</h3>
<p>Todos os logs da execução da Lambda Function podem ser encontrados no **AWS CloudWatch** no grupo de logs <code>/aws/lambda/NomeDaSuaFuncao</code>.</p>

<h2 id="contribuicao">🤝 Contribuição</h2>

<p>Sinta-se à vontade para contribuir com melhorias, como otimizações de código, suporte a outros tipos de arquivo ou migração para o AWS CDK.</p>

<ol>
  <li>Faça um Fork do Projeto.</li>
  <li>Crie sua Feature Branch (<code>git checkout -b feature/sua-melhoria</code>).</li>
  <li>Commit suas Mudanças.</li>
  <li>Abra um Pull Request.</li>
</ol>

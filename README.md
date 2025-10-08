# -infraAWS-CloudFormation.-
Implementação de infraestrutura automatizada com AWS CloudFormation.
A AWS Cloud Formation nos permite criar, customizar, gerenciar e criar infraestrutura de forma automatizada com arquivos de texto escritos em YAML ou JSON.

Você descreve os recursos da infraestrutura (ex: Buckets S3, banco de dado, servidores etc.) Seja em JSON ou YAML.

EX: 
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: meu-bucket-s3

Esse é um template simples em formato YAML. Nele atráves do "Type" escolhemos os recursos (ex: S3, RDS etc.), o Properties você diz como esse recurso vai ser configurado. Como em qual região, nome, tamanho, permissões e muito mais. Existem muitas outras tags para definir o tipo de nome, chave de acesso.
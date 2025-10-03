 HydroPredict
Sistema Inteligente de Irrigação Preditiva com IA Híbrida (GA + MLP)
<p align="center"> <img width="1024" height="1024" alt="Logo 1" src="https://github.com/user-attachments/assets/a1e3fb3f-3d53-494b-a2b0-a81465224ad2" />


O HydroPredict é um Sistema Inteligente de Suporte à Decisão (SISD) desenvolvido para otimizar o manejo da irrigação em culturas de soja, milho e algodão.

O sistema utiliza uma IA Híbrida — combinando Algoritmos Genéticos (GA) e Redes Neurais Artificiais (MLP) — para prever, com até 72 horas de antecedência, a probabilidade de estresse hídrico severo nas plantas, medido pelo Potencial Hídrico Folhear (Ψfolha).

Com isso, o produtor pode agir de forma proativa, aplicando água na quantidade certa, reduzindo desperdícios de recursos (água e energia) e aumentando a produtividade.

 Objetivos

Prever o risco de estresse hídrico severo em até 72 horas de antecedência.

Otimizar o uso de água e energia elétrica em sistemas de irrigação.

Fornecer mapas de prescrição (VRT) para aplicação de água de forma localizada.

Tecnologias Utilizadas

Python → Treinamento do modelo de IA (GA + MLP).

TensorFlow / PyTorch / Scikit-learn → Frameworks de Machine Learning.

React.js → Interface Web responsiva (Dashboard).

Flask (Python) → API Gateway para comunicação entre Frontend e Backend.

AWS (Lambda, DynamoDB, S3) → Hospedagem em nuvem, ingestão de dados e escalabilidade.

IoT / Sensores de Solo → Coleta de dados locais de umidade e clima.

 Funcionalidades

✅ Coleta automática de dados climáticos via API (GFS/INPE).
✅ Integração com sensores IoT de solo e GPS de máquinas.
✅ Previsão do Ψfolha com IA híbrida a cada 6 horas.
✅ Dashboard com alertas visuais de risco preditivo.
✅ Geração de mapas de prescrição (VRT) para aplicação de água.
✅ Histórico de irrigações e previsões armazenados em banco de dados.

 Arquitetura (Modelo C4 — Contêiner)
[Frontend - React]  -->  [API Gateway - Flask]  -->  [Microservice de IA - Python/GA+MLP]
                                      |
                         [Data Ingestion Pipeline - AWS Lambda]
                                      |
                               [Banco de Dados - NoSQL]

 Mockup do Dashboard (Baixa Fidelidade)

Seção 1: Alerta principal (Risco Crítico, Moderado ou Baixo).

Seção 2: Gráfico de previsão do Ψfolha (real vs previsto).

Seção 3: Botão para gerar prescrição de irrigação.

Seção 4: Mapa da lavoura com zonas de risco.

 Estrutura do Repositório
HydroPredict/
│── assets/              # Logos, imagens, diagramas
│── docs/                # Documentação do projeto (RFC, relatórios)
│── backend/             # Código Python (GA + MLP + Flask)
│── frontend/            # Código React (Dashboard Web)
│── data/                # Exemplos de datasets sintéticos
│── LICENSE              # Licença do software (MIT)
│── README.md            # Este arquivo

 Licença

Este repositório contém duas licenças:

Documento (RFC/TCC) → Creative Commons BY 4.0

Código (Software HydroPredict) → MIT License

 Autor

Ricardo Falcão Schlieper
 Estudante de Engenharia de Software – Universidade Católica de Santa Catarina
 Contato: ricardo.schlieper@catolicasc.edu.br

 Status

Projeto em fase de prova de conceito (PoC) com dataset sintético.
Próximos passos: validação em campo e integração com sistemas reais de irrigação.

# Sistema Especialista para Triagem de Incidentes de TI

Projeto M2 da disciplina de Inteligencia Artificial I, desenvolvido com o Expert SINTA.

## Integrantes

- Paulo Felipe Torres
- Mel

## Tema

Sistema especialista para triagem de incidentes de TI corporativos.

## Objetivo

O objetivo do sistema e auxiliar na classificacao inicial de chamados de TI, identificando se o problema esta relacionado a credenciais, conectividade, infraestrutura local, sistema, servidor ou permissao.

## Problema Resolvido

Em ambientes corporativos, muitos chamados de TI chegam com informacoes incompletas. O sistema especialista conduz uma sequencia de perguntas e utiliza regras de producao para chegar a uma conclusao provavel.

## Usuario do Sistema

O sistema pode ser utilizado por colaboradores, alunos, funcionarios ou atendentes de suporte tecnico de primeiro nivel que precisam classificar um incidente antes de encaminhar o chamado.

## Conclusoes Possiveis

1. Problema de credenciais ou acesso;
2. Problema de conectividade ou infraestrutura local;
3. Problema no sistema, servidor ou permissao.

## Base de Conhecimento

O sistema possui:

- 21 perguntas;
- 26 regras de producao;
- variaveis de entrada;
- variaveis intermediarias;
- 3 conclusoes possiveis;
- encadeamento logico entre perguntas, indicios e diagnostico final.

## Ferramenta Utilizada

- Expert SINTA

## Estrutura do Repositorio

```text
sistema-especialista-triagem-ti/
|
|-- README.md
|-- documentacao/
|   |-- 01_VARIAVEIS.txt
|   |-- 02_PERGUNTAS.txt
|   |-- 03_REGRAS_ATUALIZADAS.txt
|   |-- 04_OBJETIVO_E_CONCLUSOES.txt
|   |-- 05_MAPA_MENTAL.txt
|   |-- 06_PASSO_A_PASSO_EXPERT_SINTA.txt
|
|-- apresentacao/
|   |-- ROTEIRO_VIDEO.txt
|
|-- projeto-expert-sinta/
|   |-- triagem_incidentes_ti.bcm
```

## Observacao Sobre o Arquivo do Expert SINTA

O arquivo `triagem_incidentes_ti.bcm` deve ser gerado pelo proprio Expert SINTA apos o cadastro das variaveis, perguntas, regras e objetivo.

Depois de salvar o projeto no Expert SINTA, coloque o arquivo `.bcm` dentro da pasta:

```text
projeto-expert-sinta/
```

## Roteiro de Execucao

1. Abrir o projeto no Expert SINTA;
2. Iniciar uma consulta;
3. Responder as perguntas apresentadas pelo sistema;
4. Verificar a conclusao apresentada;
5. Comparar a conclusao com os cenarios de teste.

## Autores

Paulo Felipe Torres e Mel.

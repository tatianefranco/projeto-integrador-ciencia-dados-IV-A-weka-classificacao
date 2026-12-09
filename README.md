# Projeto Integrador em Ciência de Dados II: controle de entrada e saída escolar

Simulador em Python do controle de entradas e saídas de alunos, professores e visitantes em uma escola. O projeto aplica estruturas de dados vistas no curso para resolver problemas típicos da portaria.

## Problema

Muitas escolas ainda registram entradas, saídas e horários de forma manual ou em planilhas. O simulador mostra como estruturas de dados podem organizar esse fluxo:

- **Fila** para o atendimento na portaria, na ordem de chegada.
- **Pilha** para o histórico de movimentações, com a opção de desfazer a última operação.
- **Lista encadeada ou tabela hash** para buscar um aluno ou visitante pela matrícula ou documento.

## Escopo

- Registrar entrada e saída de pessoas, com horário.
- Atender a fila da portaria e informar o tempo de espera.
- Desfazer a última movimentação registrada.
- Buscar uma pessoa pela matrícula em tempo aproximadamente constante.
- Gerar um relatório simples de movimentações por período.

## Dados

Os dados são gerados pelo próprio simulador, de forma aleatória e controlada, para permitir testes repetíveis. Nenhum dado pessoal real é usado.

## Complexidade

A análise de complexidade de cada operação será documentada em `docs/`.

## Como executar

```bash
git clone https://github.com/tatianefranco/projeto-integrador-ciencia-dados-II-controle-acesso.git
cd projeto-integrador-ciencia-dados-II-controle-acesso
pip install -r requirements.txt
python -m pytest tests/
```

## Estrutura

```
├── README.md
├── requirements.txt
├── src/       implementação das estruturas e do simulador
├── tests/     testes automatizados
├── docs/      relatório de complexidade
└── imagens/   capturas ou gráficos, se houver
```

## Tecnologias

Python, pytest.

## Status

Em desenvolvimento.

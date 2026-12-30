# Controle de Caixa — Coral Harmonia

Sistema web funcional para controle de caixa do **Coral Harmonia Perenal (Paratibe II)**, com banco de dados SQLite.

## O que o sistema faz

- **Resumo Geral**: consolidado mensal/anual (Soprano, Contralto, Tenor, Baixo, Contribuição, Lanches, Entradas, Saídas e Saldo).
- **Dashboard / Relatório**: indicadores, gráfico mensal (entradas x saídas), entradas por fonte, despesas por categoria, relatório consolidado, exportação CSV e impressão/salvar em PDF.
- **Vozes (Soprano/Contralto/Tenor/Baixo)**: cadastro de membros e lançamento de recebimentos mensais.
- **Contribuição e Lanches**: controle mensal por nome.
- **Saídas**: registro de despesas (data, descrição, categoria, valor, observações).
- Edição inline (clique no valor para alterar) com salvamento automático.
- Dados persistidos em banco SQLite (`controle_caixa.db`).

## Como executar

1. Abra a pasta do projeto:
   `C:\Cantos na igreja\controle-caixa-coral`

2. Execute (duplo clique):
   - `run.bat`

   Ou pelo terminal:
   ```bat
   python app.py
   ```

3. Abra no navegador:
   - http://localhost:5000

## Requisitos

- Python 3.10+ (testado com Python 3.14)
- Pacotes: `Flask` e `openpyxl` (já presentes no ambiente)

Caso precise instalar:
```bat
pip install -r requirements.txt
```

## Banco de dados e importação

- Banco: `controle_caixa.db` (criado automaticamente na primeira execução).
- Na primeira execução, se o banco estiver vazio, o sistema importa automaticamente os dados da planilha:
  `C:\Cantos na igreja\Controle_Caixa_Coral_Harmonia(Resumo Geral) - Atualizado.xlsx`

Para reimportar do zero: apague o arquivo `controle_caixa.db` e execute o sistema novamente.

## Estrutura

- `app.py` — backend Flask + API + criação/importação do banco
- `templates/index.html` — interface
- `static/style.css` — estilos
- `static/app.js` — lógica do frontend
- `controle_caixa.db` — banco de dados SQLite (gerado)

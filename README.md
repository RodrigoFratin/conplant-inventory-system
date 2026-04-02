# Conplant Bio - Sistema de Gestão de Insumos e Produção

## 📋 Sobre o Projeto
Este projeto foi desenvolvido para resolver gargalos operacionais na empresa **Conplant**, focada na produção de kits de multiplicação (200 L e 500 L). O objetivo principal é automatizar o controle de estoque de sais e embalagens, evitando atrasos na entrega por falta de insumos.

## 🛠️ Funcionalidades
- **Cadastro de Insumos:** Controle de estoque inicial, mínimo e atual com alertas visuais (Kanban).
- **Fichas Técnicas Dinâmicas:** Explosão de materiais automática para diferentes modelos de kits.
- **Cálculo de Custos e Lucro:** Atualização em tempo real da margem líquida baseada na flutuação de preços dos fornecedores.
- **Registro de Movimentação:** Baixa automática de estoque através de lançamentos de produção.

## 📊 Arquitetura Lógica
O sistema utiliza fórmulas avançadas de busca e matrizes para conectar diferentes bancos de dados:
- `VLOOKUP` / `PROCV`: Para busca de preços unitários.
- `SUMPRODUCT` / `SUMIFS`: Para o motor de cálculo de baixa de estoque proporcional.
- **Formatação Condicional:** Para gestão visual de estoque crítico.

## 🚀 Próximos Passos
- [ ] Migração para Google Sheets.
- [ ] Implementação de interface mobile via **AppSheet**.
- [ ] Dashboards de indicadores (KPIs) de produção.

# Painel de Indicadores de Saúde
Painel web responsivo para consulta de indicadores fictícios de saúde no Brasil. A aplicação permite comparar dados por região, visualizar séries mensais, cobertura vacinal, ocupação de UTI e internações por faixa etária.
## Acesso
- **Aplicação publicada:** https://mariocarvalhobr.github.io/dadossaude/
- **Repositório:** https://github.com/MarioCarvalhoBr/dadossaude
## Recursos
- Indicadores principais em cartões (KPIs)
- Carrossel automático de destaques
- Filtro por região
- Gráficos de atendimentos, internações, dengue, vacinação e UTI
- Tabela comparativa com ordenação por coluna
- Temas claro e escuro
- Layout responsivo para computador e dispositivos móveis
## Tecnologias
- HTML5
- CSS3
- JavaScript
- [Chart.js](https://www.chartjs.org/) 4.4.1
- Dados em JSON
## Estrutura
```text
.
├── index.html  # Estrutura da página
├── styles.css  # Estilos e temas
├── script.js   # Leitura dos dados, filtros e gráficos
└── data.json   # Base fictícia dos indicadores
```
## Executar localmente
Não é necessário instalar dependências nem gerar arquivos de build.
Como a aplicação usa `fetch` para carregar `data.json`, abra o projeto por meio de um servidor HTTP:
```bash
python3 -m http.server 8000
```
Depois, acesse http://localhost:8000.
## Atualizar os dados
Edite o arquivo `data.json`. Os principais campos são:
- `titulo`: título do painel
- `ano`: ano de referência
- `fonte`: descrição da fonte exibida no rodapé
- `meses`: nomes dos meses
- `vacinas`: vacinas exibidas no painel
- `metaVacinal`: meta de cobertura vacinal
- `faixasEtarias`: faixas usadas nas internações
- `regioes`: população e indicadores de cada região
Os dados atuais são **fictícios** e foram gerados somente para fins de demonstração.
## Deploy
O projeto está publicado com GitHub Pages em:
**https://mariocarvalhobr.github.io/dadossaude/**
Após enviar alterações para o branch configurado no GitHub Pages, aguarde a conclusão do deploy automático. Os arquivos do projeto devem permanecer na raiz do repositório.

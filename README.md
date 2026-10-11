# Sales Dashboard — Front-end

Interface web de acompanhamento de vendas conectada à API do projeto **dashboard-api**.

**Tecnologias:** HTML · CSS · JavaScript · Chart.js  
**Status:** Demonstração de integração front-end / back-end.

## Funcionalidades da interface
- Indicadores de quantidade de vendas, receita, unidades e ticket médio.
- Gráficos de receita por categoria e por data.
- Formulário de cadastro de venda.
- Tabela de vendas com opção de exclusão.

## Como executar
1. Inicie a [Dashboard API](https://github.com/fgscarvalho37-a11y/dashboard-api).
2. Confirme o endereço da API no código do arquivo `index.html` (constante `API`). O valor atual é `http://localhost:8082/api/sales`.
3. Abra `index.html` com um servidor local (por exemplo, a extensão Live Server do VS Code).

```bash
git clone https://github.com/fgscarvalho37-a11y/dashboard-front.git
cd dashboard-front
python -m http.server 5500
```

Abra `http://localhost:5500`. A API precisa estar ativa e permitir requisições a partir da origem utilizada.

## Back-end
[Ver repositório dashboard-api](https://github.com/fgscarvalho37-a11y/dashboard-api).

Desenvolvido por [Felipe Gomes](https://github.com/fgscarvalho37-a11y).
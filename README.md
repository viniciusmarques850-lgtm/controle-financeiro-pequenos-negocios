# 💰 Controle Financeiro para Pequenos Negócios

Sistema web simples para registrar entradas e saídas e acompanhar o resultado do mês, pensado para pequenos negócios que ainda controlam o dinheiro em caderno ou planilha solta.

🌐 **[Acessar a demo online](https://controle-financeiro-pequenos-negocios-jmxwjl9cghxhgink8xicev.streamlit.app/)**

![Tela principal do sistema](docs/prints/tela-principal.png)

## 🎯 O problema

Muitos pequenos negócios não sabem quanto realmente sobra no fim do mês. O controle manual dificulta ver onde está o lucro e onde está o prejuízo.

## ✅ Funcionalidades

- Cadastro de entradas e saídas, com descrição, valor e categoria
- Exclusão de lançamentos pela interface
- Resumo do mês: entradas, saídas e saldo
- Filtro por mês e ano
- Gráfico de gastos por categoria

## 🛠️ Tecnologias

- Python
- SQLite (banco de dados)
- Streamlit (interface web)
- Matplotlib (gráficos)

## 🚀 Como rodar localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/viniciusmarques850-lgtm/controle-financeiro-pequenos-negocios.git
   cd controle-financeiro-pequenos-negocios
   ```
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Rode o sistema:
   ```bash
   streamlit run app.py
   ```

## ⚠️ Sobre a demo online

A demo é pública e serve para testar. Não insira dados reais, e os dados cadastrados podem ser perdidos quando o aplicativo reinicia.

## 🗺️ Próximos passos

- [ ] Padronizar as categorias (hoje "Fixo" e "fixo" são tratadas como diferentes)
- [ ] Exportar o resumo do mês em CSV ou PDF
- [ ] Validar campos e valores
- [ ] Adicionar testes

## 📝 Sobre

Projeto desenvolvido por [Vinicius Marques](https://www.linkedin.com/in/vinicius-marques2) para praticar Python aplicado a um problema real, durante as férias da faculdade.

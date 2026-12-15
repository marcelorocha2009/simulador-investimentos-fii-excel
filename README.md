# 📊 Simulador de Investimentos em Fundos Imobiliários (FIIs)

Projeto desenvolvido em Excel como parte do desafio do **Bootcamp Santander - Excel com IA e Claude** na [DIO](https://dio.me). 

A planilha funciona como um simulador prático e dinâmico para planejamento financeiro, projeção de patrimônio acumulado, cálculo de dividendos mensais e sugestão de alocação de carteira em Fundos Imobiliários de acordo com o perfil do investidor.

---

## 🎯 Funcionalidades da Planilha

* **Configurações Iniciais:** Define o salário base, o rendimento esperado da carteira e calcula automaticamente uma sugestão de aporte mensal de 30%.
* **Simulador de Investimento Mensal:** Permite ajustar o valor do aporte mensal, o prazo em anos e a taxa de rendimento mensal para projetar o patrimônio acumulado e a renda passiva (dividendos mensais).
* **Projeção de Cenários:** Tabela comparativa que exibe a evolução do patrimônio e dos dividendos em horizontes de **2, 5, 10, 20 e 30 anos**.
* **Alocação por Perfil de Investidor:** Busca dinâmica (utilizando chave composta `Perfil-Tipo FII`) que ajusta automaticamente os percentuais e valores sugeridos para os perfis **Conservador**, **Moderado** e **Agressivo**.
* **Diversificação por Segmento de FII:** Distribui o aporte mensal entre 6 categorias de fundos: *Papel, Tijolo, Híbridos, FOFs, Desenvolvimento e Hotelarias*.
* **Visualização Gráfica:** Gráfico de pizza 3D para acompanhamento visual da distribuição percentual da carteira.

---

## 🛠️ Recursos e Técnicas Utilizadas

* **Fórmulas Financeiras e Lógicas:** Cálculos de juros compostos para projeção de patrimônio e dividendos.
* **Funções de Pesquisa e Referência:** Uso de chaves compostas (`Perfil-Tipo FII`) para cruzamento de dados entre a tabela de parâmetros e o simulador.
* **Design e UI no Excel:** Identidade visual personalizada com banner temático de Fundos Imobiliários, formatação condicional/estruturada por blocos e gráficos dinâmicos.

---

## 📂 Estrutura do Repositório

* `*.xlsx`: Arquivo principal da planilha com todas as fórmulas, tabelas de parâmetros e gráficos.
* `banner-fiis.png`: Arte visual desenvolvida para o cabeçalho do painel.

---

## 🚀 Como Usar

1. Baixe o arquivo `.xlsx` deste repositório.
2. Abra no Microsoft Excel.
3. Na seção **Configurações** e **Investimento Mensal**, altere os valores de *Salário*, *Aporte Mensal*, *Prazo (Anos)* e *Taxa de Rendimento* conforme a sua realidade.
4. Selecione o seu **Perfil** (*Conservador*, *Moderado* ou *Agressivo*) para atualizar automaticamente os valores sugeridos para cada tipo de Fundo Imobiliário e o gráfico da carteira.

---

Desenvolvido por **Marcelo Rocha** | [GitHub](https://github.com)

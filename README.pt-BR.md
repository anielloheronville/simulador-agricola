# simulador-agricola: Simulador de Janela de Plantio

[English](README.md) | **Português**

Simulador de Monte Carlo que estima produtividade, margem bruta e probabilidade de prejuízo para cada data de semeadura candidata de soja ou milho na região de Lucas do Rio Verde, Mato Grosso.

> **Status:** protótipo de 2025; as ideias daqui continuam em um sistema mais novo e privado de decisão de plantio.

## Visão geral

A ferramenta responde a uma pergunta de planejamento: **qual data de semeadura dá a melhor margem para o risco assumido?** Para cada data de semeadura em uma janela definida pelo usuário, ela gera centenas de safras climáticas sintéticas e roda um balanço hídrico diário da cultura para cada uma. O estresse hídrico nos estádios reprodutivos vira perda de produtividade, e o app resume as distribuições resultantes de produtividade e margem bruta.

Construído com Dash em agosto de 2025. A interface está em português.

## Principais funcionalidades

- **Varredura da janela de plantio.** As datas de semeadura ficam espaçadas de 7 a 30 dias dentro de um intervalo (padrão: 1º/10/2025 a 15/01/2026, a cada 15 dias).
- **Monte Carlo por data.** Cada data recebe de 10 a 1.000 safras simuladas (padrão 200).
- **Parâmetros da cultura e econômicos.** Escolha soja ou milho e defina a duração do ciclo (90–180 dias), a temperatura base, os limiares de GDU, o fator de resposta Ky, a produtividade potencial (sc/ha), o custo (R$/ha) e o preço (R$/sc).
- **Resumo executivo.** Mostra a melhor data de semeadura (maior margem média) com sua margem média, produtividade média e probabilidade de prejuízo.
- **Gráficos.** Distribuições de produtividade e margem (box plots), GDU médio vs. dias de estresse, dias de estresse por estádio fenológico e margem média vs. probabilidade de prejuízo.
- **Análise de sensibilidade.** Varia preço, custo ou produtividade potencial de −50% a +50%, em passos de 5%, sobre a última execução e plota a margem média e a probabilidade de prejuízo.
- **Seletor de tema.** Cinco temas Bootswatch.
- **Assistente com LLM (ainda fora da interface).** `gemini_integration.py` tem funções para um relatório executivo e para perguntas e respostas sobre os resultados com o Google Gemini. Nenhuma página as chama ainda.

## Stack

Python · Dash (multipágina) · Dash Bootstrap Components · Plotly · pandas · NumPy · python-dotenv · google-generativeai (opcional) · gunicorn

## Estrutura do projeto

```
simulador-agricola/
├── app.py                       # app Dash: barra lateral, seletor de tema, stores compartilhados
├── simulation_engine.py         # gerador de clima, ETo FAO-56, balanço hídrico, laço de Monte Carlo
├── gemini_integration.py        # funções opcionais do Gemini (ainda não usadas por nenhuma página)
├── pages/
│   ├── home.py                  # painel principal: entradas, cálculo de produtividade/margem, KPIs, gráficos
│   └── sensitivity_analysis.py  # sensibilidade a preço / custo / produtividade potencial
└── requirements.txt
```

## Como executar

Requer Python 3. O bytecode versionado foi gerado com Python 3.13.

```bash
git clone https://github.com/anielloheronville/simulador-agricola.git
cd simulador-agricola
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

O `requirements.txt` lista `ddash`, um erro de digitação de `dash`. Existe no PyPI um pacote diferente, sem relação com este projeto, chamado `ddash`, então troque essa linha por `dash` antes de instalar:

```bash
pip install -r requirements.txt
python app.py                    # http://127.0.0.1:8050
```

Para rodar com um servidor de produção: `gunicorn app:server`.

**Configuração opcional:** `GOOGLE_API_KEY` (do ambiente ou de um arquivo `.env`). Só o `gemini_integration.py` usa essa variável.

## Metodologia

Para cada data de semeadura e cada simulação:

1. **Geração do clima** (`gerar_dados_climaticos_monte_carlo`). O clima diário é sorteado a partir de parâmetros mensais fixos no código para Lucas do Rio Verde. Um comentário no código diz que eles vieram de uma base horária do INMET (`Dados_Climaticos_Preenchidos.csv`), que não está neste repositório.
   - A ocorrência de chuva é um sorteio de Bernoulli com a probabilidade de dia chuvoso do mês, e o volume segue uma distribuição gama.
   - Tmin, Tmax, radiação solar e umidade relativa são sorteios normais. Em dias de chuva, suas médias se deslocam para valores mais frios, com menos radiação e mais umidade.
   - A velocidade do vento é sorteada de forma independente da chuva.
2. **Evapotranspiração de referência.** Penman-Monteith FAO-56 para latitude −13,05° e altitude de 380 m.
3. **Fenologia.** GDU diário = max(0, Tmédia − Tbase). O GDU acumulado define o estádio: vegetativo, depois florescimento, depois enchimento de grãos.
4. **Balanço hídrico do solo.** Um único reservatório guarda 150 mm na capacidade de campo e 50 mm no ponto de murcha, e começa cheio. ETc = Kc × ETo, com Kc = 0,5 no vegetativo e 1,15 no florescimento e no enchimento de grãos. Um dia conta como estresse hídrico quando resta menos de 40% da água disponível (armazenamento < 90 mm). Dias com estresse acumulam GDU pela metade.
5. **Produtividade e margem** (`pages/home.py`):
   - produtividade = Yp × (1 − min(Ky × dias de estresse reprodutivo ÷ duração do ciclo, 1))
   - margem = produtividade × preço − custo

   O ciclo tem duração fixa em dias. O GDU apenas define os limites dos estádios.
6. **Resumo por data de semeadura.** Margem média, produtividade média, probabilidade de prejuízo (fração das simulações com margem < 0) e média de dias de estresse.

A página de sensibilidade recalcula produtividade e margem a partir dos resultados de estresse já armazenados. Ela não roda a simulação climática de novo.

| Parâmetro padrão | Soja | Milho |
|---|---|---|
| Produtividade potencial Yp (sc/ha) | 85 | 120 |
| Custo de produção (R$/ha) | 4.500 | 3.800 |
| Preço (R$/sc) | 120 | 55 |
| GDU: início do estádio reprodutivo / enchimento de grãos | 800 / 1.200 | 700 / 1.100 |
| Ky | 1,10 | 1,20 |

As duas culturas usam por padrão temperatura base de 10 °C e ciclo de 130 dias.

## Dados

O app não lê dados externos durante a execução.

- **O clima é sintético.** Ele é gerado a partir dos parâmetros mensais fixos no código.
- **Os parâmetros econômicos são valores padrão** que o usuário pode editar. Não são cotações de mercado.

## Limitações conhecidas

São simplificações deliberadas do protótipo. Cada uma indica o que seria preciso para corrigi-la.

- **Sem persistência de dias secos/chuvosos.** A ocorrência de chuva é sorteada de forma independente a cada dia, o que subestima veranicos. Uma cadeia de Markov de primeira ordem, ou a reamostragem de safras históricas, capturaria essa persistência.
- **Resposta da produtividade.** O Ky é aplicado à fração de dias de estresse reprodutivo, e não ao déficit relativo de evapotranspiração (1 − ETa/ETm) usado no Boletim FAO de Irrigação e Drenagem 33. Acompanhar a ET real com um coeficiente de estresse (Ks, FAO-56) alinharia o cálculo à formulação padrão.
- **O estresse atrasa o relógio térmico.** Cortar o GDU pela metade nos dias de estresse é uma simplificação que alonga os estádios na seca.
- **Solo e cultura simplificados.** Um único reservatório fixo vale para todos os solos, o Kc tem só dois degraus, a ETc não é reduzida sob estresse e a duração do ciclo é fixa.
- **Não reprodutível.** Nenhuma semente aleatória é definida, então execuções repetidas dão resultados um pouco diferentes. Expor uma semente permitiria comparações exatas.
- **Desempenho.** A simulação percorre cada dia em Python/pandas, então execuções grandes são lentas. Vetorizar com NumPy resolveria isso.
- **Integração com LLM.** Nenhuma página chama o `gemini_integration.py`. Ele também usa o SDK `google-generativeai`, já descontinuado, e o modelo legado `gemini-1.5-flash`. Precisa do SDK atual `google-genai`, de um modelo atual e de ser ligado à interface.
- **Empacotamento.** O `requirements.txt` tem o erro `ddash` (veja Como executar), e arquivos compilados de `__pycache__` estão versionados.

## Próximos passos

- Calibrar o gerador de clima com dados históricos de estação e conferir suas estatísticas de veranico.
- Trocar a regra de dias de estresse por uma resposta Ky baseada em ET e validá-la contra produtividades observadas.
- Adicionar uma semente aleatória, vetorizar a simulação e criar testes unitários para a ETo e o balanço hídrico.

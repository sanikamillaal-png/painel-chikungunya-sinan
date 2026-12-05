# Painel de Monitoramento de Chikungunya — Região de Saúde Norte (DF)

Painel interativo em **R Shiny** para a vigilância da chikungunya a partir das bases do **SINAN**. Foi desenvolvido na **Sala de Situação de Saúde da Região de Saúde Norte do Distrito Federal** (NVEPI/DIRAPS – SES-DF), no âmbito da Residência Multiprofissional em Vigilância em Saúde (UnB).

É o painel "irmão" do [Painel de Dengue](https://github.com/sanikamillaal-png/painel-dengue-sinan). Os dois usam a mesma arquitetura e as mesmas planilhas de território e de plano de ação, mas este é adaptado às particularidades clínicas e epidemiológicas da chikungunya.

> ⚠️ **Este repositório não contém dados de pacientes.** As bases do SINAN (`.dbf`) têm dados pessoais e são protegidas pela LGPD (Lei nº 13.709/2018). Para usar o painel, cada equipe coloca as próprias bases na pasta `dados_historicos/`.

---

## Para que serve

O painel transforma o arquivo exportado do SINAN em informação para a tomada de decisão:

- Quantos casos prováveis e confirmados de chikungunya temos, e quantos óbitos?
- Quantos casos estão na **fase crônica** e precisam de acompanhamento na Atenção Primária?
- Que notificações estão **pendentes** de encerramento?
- Em qual **UBS/GSAP** de referência está cada caso?
- A semana atual está **dentro do esperado** ou acima do canal endêmico?

## Magnitude

| Item | Valor |
|---|---|
| Código | cerca de 2.650 linhas de R (`app.R` com 2.244 linhas) |
| Abas | 10 |
| Série histórica suportada | 2010 até o ano atual (um `.dbf` do SINAN por ano) |
| Território | 5 Regiões Administrativas (Planaltina, Arapoanga, Sobradinho, Sobradinho II e Fercal), 36 UBS e seus GSAP |
| Saídas | Painel interativo, mapa, tabelas exportáveis e **boletim epidemiológico em PDF** |

## Abas do painel

| Aba | O que mostra |
|---|---|
| **Visão Geral** | Indicadores-resumo: notificações, casos prováveis, confirmados, óbitos e pendências |
| **Perfil Epidemiológico** | Distribuição por sexo, raça/cor, faixa etária e gestantes |
| **Desfechos** | Classificação final, critério de confirmação, evolução e **fase clínica (aguda × crônica)** |
| **Pendências** | Notificações em aberto |
| **Território (UBS/GSAP)** | Casos por UBS e GSAP de referência |
| **Incidência (Boxplot por mês)** | Distribuição mensal da incidência por 100 mil habitantes, por RA |
| **Qualidade dos dados** | Completitude dos campos essenciais da ficha |
| **Mapa** | Mapa interativo (Leaflet) dos casos e das UBS |
| **Plano de Ação** | Ações do Plano de Contingência das Arboviroses (5W2H) com status automático |
| **Diagrama de Controle** | Canal endêmico dos últimos 10 anos com o ano atual sobreposto |

## Como foi pensado (lógica)

```
 SINAN (CHIKON*.dbf / .zip)     Planilhas de apoio (próprias ou do painel de dengue)
        │                                │
        ▼                                ▼
 1. Leitura + cache (.rds)     2. UBS, território, CNES, plano de ação
        │                                │
        └──────────────┬─────────────────┘
                       ▼
     3. Classificação (provável, confirmado, fase aguda/crônica, óbito)
                       ▼
     4. Territorialização (endereço → UBS → GSAP)
                       ▼
     5. Cálculos (incidência, canal endêmico, pendências, status do plano)
                       ▼
     6. Painel Shiny (10 abas)  +  Boletim em PDF
```

**1. Leitura com cache.** O painel lê todos os `.dbf` ou `.zip` de `dados_historicos/` e guarda o resultado processado em `cache/`. Na próxima abertura, os arquivos só são lidos de novo se algum deles tiver mudado (o painel compara nome, tamanho e data).

**2. Planilhas compartilhadas com a dengue.** O painel procura as planilhas de apoio primeiro na própria pasta e depois na pasta do painel de dengue (`../painel_dengue`). Assim a equipe mantém **uma única** planilha de UBS, de território e de plano de ação para as duas arboviroses. Neste repositório elas já vêm na pasta `modelos/`, então o painel também funciona sozinho.

**3. Classificação dos casos.** O painel segue a ficha do SINAN e o Guia de Vigilância em Saúde (Brasil, 2023):

- **Caso provável:** toda notificação exceto as descartadas (`CLASSI_FIN = 5`).
- **Chikungunya confirmada:** `CLASSI_FIN = 13`.
- **Fase clínica:** `CLINC_CHIK` (1 = aguda, 2 = crônica). A fase crônica corresponde a dor articular por mais de 3 meses e exige acompanhamento na APS (Brasil, 2017).
- **Óbito pelo agravo:** `EVOLUCAO = 2`. Óbitos em investigação (`EVOLUCAO = 4`) aparecem à parte.

**4. Territorialização.** Cada notificação é ligada a uma UBS de referência em duas etapas:

1. **Pelo endereço**, usando as regras de `territorio_ubs.xlsx` (expressões regulares montadas a partir da planilha oficial de territorialização).
2. **Pela coordenada** da residência (`ID_GEO1`/`ID_GEO2`), quando o endereço não bate com nenhuma regra. O painel escolhe a UBS mais próxima da mesma RA, até 5 km, com distância calculada por Haversine.

**5. Cálculos.**

- **Incidência mensal por RA** = (casos prováveis ÷ população estimada) × 100.000.
- **Diagrama de controle**, por semana epidemiológica de início dos sintomas (`DT_SIN_PRI`):
  - centro = **mediana**; faixa de normalidade = **Q1 a Q3**;
  - **LSC** = mediana + 1,5 × (Q3 − Q1); **LIC** = mediana − 1,5 × (Q3 − Q1), nunca abaixo de zero.
  - O ano epidêmico de **2016** e o ano atual são **retirados da linha de base**, para que o esperado não fique inflado por epidemias passadas.
  - Método baseado em Bortman (1999) e no critério de valores extremos de Tukey (1977).
- **Status do Plano de Ação:** calculado a partir do estágio atual do plano e dos prazos de cada ação.

**6. Boletim em PDF.** O `boletim_chik.R` gera um boletim epidemiológico com os números do painel e converte em PDF pelo Chrome ou pelo Edge (pacote `pagedown`).

## Estrutura do repositório

```
painel-chikungunya-sinan/
├── app.R                      # painel (UI + servidor)
├── boletim_chik.R             # geração do boletim em PDF
├── identificar_anos_dbf.R     # utilitário: descobre o ano de cada .dbf do SINAN
├── painel_chik.Rproj
├── www/                       # logos
├── modelos/                   # planilhas de apoio
│   ├── ubs_gsap_coordenadas.xlsx
│   ├── territorio_ubs.xlsx
│   └── plano_acao_arboviroses.xlsx   (estrutura vazia para preencher)
└── dados_historicos/          # (vazia) onde ficam os .dbf do SINAN — não vai para o GitHub
```

## Como replicar

1. **Instale o R, o RStudio e os pacotes:**

   ```r
   install.packages(c("shiny","dplyr","ggplot2","bslib","DT","tidyr","stringr","lubridate",
                      "data.table","stringi","readxl","foreign","leaflet","leaflet.extras",
                      "jsonlite","htmltools","pagedown"))
   ```

2. **Coloque as bases do SINAN** (`CHIKON*.dbf`) em `dados_historicos/`. Para descobrir o ano de cada arquivo, use o `identificar_anos_dbf.R`.
3. **Adapte as planilhas de `modelos/`** ao seu território. Ajuste também o bloco `CONFIGURAÇÃO` do `app.R`, a tabela `pop_norte` (população por RA) e o vetor `RA_PAINEL`.
4. Abra o `painel_chik.Rproj`, depois o `app.R`, e clique em **Run App**.

## Referências

- BRASIL. Ministério da Saúde. *Guia de Vigilância em Saúde*. 6. ed. Brasília: MS, 2023.
- BRASIL. Ministério da Saúde. *Chikungunya: manejo clínico*. Brasília: MS, 2017.
- BORTMAN, M. Elaboración de corredores o canales endémicos mediante planillas de cálculo. *Rev Panam Salud Publica*, v. 5, n. 1, p. 1-8, 1999.
- TUKEY, J. W. *Exploratory Data Analysis*. Reading: Addison-Wesley, 1977.
- DISTRITO FEDERAL. SES-DF. *Plano de Contingência para Respostas às Emergências em Saúde Pública por Dengue, Chikungunya e Zika*. Brasília, 2024.

## Autoria

**Kamilla Araújo Leite** — Sanitarista, Residência Multiprofissional em Vigilância em Saúde (UnB/FS).
Sala de Situação de Saúde da Região de Saúde Norte — NVEPI/DIRAPS, SES-DF.

Uma primeira versão deste painel foi elaborada por:

- **Luiza Sousa da Silva** — Médica veterinária, especialista em Vigilância em Saúde (UnB/HUB)
- **Bianca Mayra de Moraes Alves Fragoso** — Enfermeira, especialista em Vigilância em Saúde (UnB/HUB)

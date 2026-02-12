# Documentação - Arquivo dados.xlsx

## 📋 Visão Geral

O arquivo `dados.xlsx` é uma planilha Excel que contém um conjunto completo de dados e análises relacionadas ao estudo de carregamento de um **motor elétrico Toshiba de 50 CV (4 polos, 1777 rpm)**. Este documento apresenta **3.279 medições de corrente**, aplicação do método da linearização e análises de carregamento e econômica para determinação do nível de utilização do motor.

## 🎯 Objetivo

O arquivo tem como principal objetivo documentar e analisar o comportamento operacional de um motor Toshiba através de:
- Coleta e registro de 3.279 medições de corrente elétrica trifásica
- Aplicação do método da linearização para estimativa de carga
- Análise técnica do carregamento do motor e estratificação por faixas
- Avaliação de opções de substituição por motor adequadamente dimensionado
- Análise econômica comparativa de consumo energético

## 📊 Estrutura do Arquivo

O arquivo `dados.xlsx` está organizado em **5 planilhas (abas)**, cada uma com uma função específica:

### 1. **DadosLinearizacao**
Contém os coeficientes de linearização (A0 e B0) utilizados no método da linearização, organizados por número de polos do motor.

**Estrutura:**
| Polos | A0     | B0      |
|-------|--------|---------|
| 2     | 56.855 | -6.866  |
| 4     | 67.484 | -7.490  |
| 6     | 72.110 | -7.413  |
| 8     | 77.463 | -7.145  |

**Uso:** O motor analisado possui **4 polos**, portanto utiliza os coeficientes A0 = 67.484 e B0 = -7.490.

### 2. **DadosMotor**
Especificações técnicas completas do motor Toshiba analisado.

**Características do Motor:**
| Parâmetro               | Valor        | Descrição              |
|-------------------------|--------------|------------------------|
| Pn (cv)                 | 50,00        | Potência Nominal       |
| In (A)                  | 46,00        | Corrente Nominal       |
| Nn (rpm)                | 1.777,00     | Velocidade Nominal     |
| p                       | 4            | Número de Polos        |
| f (Hz)                  | 60,00        | Frequência             |
| Ns (rpm)                | 1.800,00     | Velocidade Síncrona    |
| I0 (A)                  | 17,56        | Corrente a Vazio       |
| H (h/ano)               | 2.500,00     | Operação (h/ano)       |

### 3. **MedicoesCorrente**
Base de dados com **3.279 medições** de corrente trifásica coletadas durante a operação do motor.

**Estrutura (4 colunas):**
- **Ia (A)**: Corrente na fase A
- **Ib (A)**: Corrente na fase B
- **Ic (A)**: Corrente na fase C
- **Iméd (A)**: Corrente média das três fases

**Estatísticas das Medições:**
- Total de medições: **3.279**
- Corrente média: **31,29 A** (±39,72 A)
- Corrente mínima: **17,80 A**
- Corrente máxima: **389,29 A** (pico de partida)
- Mediana: **25,80 A**
- 75º percentil: **28,41 A**

**Observação:** A corrente máxima de 389,29 A representa um pico de partida do motor (primeira linha de dados).

### 4. **CalculoLinearizacao**
Planilha com os resultados da aplicação do método da linearização sobre todas as 3.279 medições.

**Estrutura (4 colunas):**
- **Nt (rpm)**: Velocidade calculada do motor
- **Mt (cv/rpm)**: Torque específico
- **Pt (cv)**: Potência de trabalho calculada
- **L (%)**: Carregamento percentual do motor

**Método da Linearização Aplicado:**
A partir da corrente média medida, o método calcula o carregamento usando os coeficientes da aba DadosLinearizacao:

```
L (%) = (A0 × Iméd + B0) / 100
```

Para o motor de 4 polos:
```
L (%) = (67.484 × Iméd - 7.490) / 100
```

**Estatísticas do Carregamento:**
- Carregamento médio: **46,07%** (±119,04%)
- Carregamento mínimo: **0,83%**
- Carregamento máximo: **1.102,98%** (durante partida)
- Mediana: **29,22%**
- 75º percentil: **38,44%**

**Estatísticas da Potência:**
- Potência média: **23,03 CV** (±59,52 CV)
- Potência mínima: **0,42 CV**
- Potência máxima: **551,49 CV** (durante partida)
- Mediana: **14,61 CV**
- 75º percentil: **19,22 CV**

### 5. **DadosEstratificados**
Análise estratificada do carregamento do motor, dividindo as medições em faixas de carga e incluindo análise econômica com opções de substituição.

**Seção 1: Distribuição do Carregamento (com picos de partida)**

| Faixa de Carga | Frequência | % do Tempo | L médio (%) | Pt médio (CV) |
|----------------|------------|------------|-------------|---------------|
| 0% - 10%       | 465        | 14,18%     | 3,87%       | 1,94          |
| 10% - 20%      | 33         | 1,01%      | 15,01%      | 7,50          |
| 20% - 30%      | 1.205      | 36,75%     | 25,09%      | 12,55         |
| 30% - 40%      | 869        | 26,50%     | 34,67%      | 17,33         |
| 40% - 50%      | 321        | 9,79%      | 43,76%      | 21,88         |
| 50% - 60%      | 98         | 2,99%      | 54,28%      | 27,14         |
| 60% - 70%      | 59         | 1,80%      | 64,14%      | 32,07         |
| 70% - 80%      | 34         | 1,04%      | 74,77%      | 37,39         |
| 80% - 90%      | 25         | 0,76%      | 85,31%      | 42,65         |
| 90% - 100%     | 19         | 0,58%      | 94,38%      | 47,19         |
| 100% - 120%    | 46         | 1,40%      | 110,66%     | 55,33         |
| > 120%         | 105        | 3,20%      | 511,27%     | 255,64        |

**Resultados:**
- **Potência média ponderada: 23,03 CV**
- **Carregamento médio ponderado: 46,07%**

**Seção 2: Distribuição do Carregamento (sem picos de partida)**

Após remover **104 ocorrências** de picos de partida (região > 120%):

| Faixa de Carga | Frequência | % do Tempo | L médio (%) | Pt médio (CV) |
|----------------|------------|------------|-------------|---------------|
| 0% - 10%       | 465        | 15,15%     | 3,87%       | 1,94          |
| 10% - 20%      | 33         | 1,08%      | 15,01%      | 7,50          |
| 20% - 30%      | 1.205      | 39,26%     | 25,09%      | 12,55         |
| 30% - 40%      | 869        | 28,32%     | 34,67%      | 17,33         |
| 40% - 50%      | 321        | 10,46%     | 43,76%      | 21,88         |
| 50% - 60%      | 98         | 3,19%      | 54,28%      | 27,14         |
| 60% - 70%      | 59         | 1,92%      | 64,14%      | 32,07         |
| 70% - 80%      | 19         | 0,62%      | 74,77%      | 37,39         |

**Resultados (sem partidas):**
- **Potência média ponderada: 14,21 CV**
- **Carregamento médio ponderado: 28,42%**

**Seção 3: Opções de Substituição**

Análise comparativa de motores Toshiba com diferentes potências nominais:

| Pn (CV) | L (%)    | Rendimento (%) | Consumo (kWh/ano) | Datasheet |
|---------|----------|----------------|-------------------|-----------|
| 20      | 71,06%   | 91,84%         | 28.473,52         | [Link](https://toshiba.com/tic/wp-content/uploads/0204SDSC41A-P.pdf) |
| 25      | 56,85%   | 91,60%         | 28.546,52         | [Link](https://toshiba.com/tic/wp-content/uploads/0254SDSC41A-P.pdf) |
| 30      | 47,37%   | 90,87%         | 28.776,86         | [Link](https://toshiba.com/tic/wp-content/uploads/0304SDSC41A-P.pdf) |
| 40      | 35,53%   | 87,88%         | 29.755,84         | [Link](https://toshiba.com/tic/wp-content/uploads/0404SDSC41A-P.pdf) |
| 50      | 28,42%   | 87,55%         | 29.866,82         | [Link](https://toshiba.com/tic/wp-content/uploads/0504SDSC41A-P.pdf) |

**Observações:**
- O motor atual de **50 CV** opera com carregamento médio de **28,42%**, indicando superdimensionamento.
- A melhor opção seria um motor de **20 CV**, que operaria com **71,06%** de carga.
- O motor de 20 CV também apresenta o **menor consumo energético anual** (28.473,52 kWh/ano).
- **Economia potencial:** 1.393,30 kWh/ano (4,66%) ao substituir por motor de 20 CV.

## 🔧 Tecnologias e Métodos

### 📐 Método da Linearização Aplicado

O arquivo utiliza o **Método da Linearização** para estimar o carregamento do motor baseado nas medições de corrente. Este método assume uma relação aproximadamente linear entre a corrente consumida e a carga do motor.

**Fórmula Geral:**
```
L (%) = (A0 × Iméd + B0) / 100
```

Onde:
- `L (%)`: Carregamento percentual do motor
- `Iméd`: Corrente média medida (A)
- `A0`, `B0`: Coeficientes de linearização (dependem do número de polos)

**Coeficientes por Número de Polos:**

| Polos | A0     | B0      |
|-------|--------|---------|
| 2     | 56,855 | -6,866  |
| **4** | **67,484** | **-7,490** |
| 6     | 72,110 | -7,413  |
| 8     | 77,463 | -7,145  |

**Para o Motor Analisado (4 polos):**
```
L (%) = (67.484 × Iméd - 7.490) / 100
```

**Exemplo de Cálculo:**
```
Corrente medida: 25,80 A (mediana)
L (%) = (67.484 × 25.80 - 7.490) / 100
L (%) = (1741.09 - 7.490) / 100
L (%) = 17,34 / 100
L (%) = 0,173 → 17,3%
```

**Cálculo da Velocidade e Potência:**

A partir do carregamento, calcula-se:

1. **Velocidade do Motor (Nt):**
```python
Nt = Ns × (1 - (L × s))
```
Onde:
- `Ns`: Velocidade síncrona (1800 rpm para 4 polos)
- `s`: Escorregamento nominal

2. **Potência de Trabalho (Pt):**
```python
Pt = Pn × L
```
Onde:
- `Pn`: Potência nominal (50 CV)
- `L`: Carregamento (decimal)

**Precisão do Método:**
- ✅ Adequado para cargas entre 25% e 100%
- ⚠️ Menor precisão abaixo de 25% de carga
- ⚠️ Não aplicável durante partida (correntes muito elevadas)
- 📊 Erro típico: ±5% na faixa normal de operação

**Vantagens:**
- Método simples e rápido
- Requer apenas medição de corrente
- Não necessita de equipamentos complexos
- Adequado para análises preliminares

**Limitações:**
- Assume relação linear (aproximação)
- Sensível a variações de tensão
- Não considera harmônicas
- Precisão reduzida em baixíssimas cargas

## 📈 Principais Indicadores e Resultados

### 🎯 Resultados da Análise de Carregamento

**Motor Atual (50 CV):**
- ✅ Carregamento médio operacional: **28,42%** (sem picos de partida)
- ✅ Carregamento médio geral: **46,07%** (com picos de partida)
- ⚠️ **MOTOR SUPERDIMENSIONADO** - Opera majoritariamente entre 20-40% da capacidade
- 📊 **63,31%** do tempo de operação está entre 20% e 40% de carga
- 🔴 **15,15%** do tempo opera abaixo de 10% de carga (muito ineficiente)

**Distribuição do Tempo de Operação:**
- 0% - 30%: **55,49%** do tempo
- 30% - 50%: **38,78%** do tempo
- 50% - 70%: **5,11%** do tempo
- 70% - 80%: **0,62%** do tempo

### 💡 Recomendações Técnicas

**1. Substituição Recomendada:**
- Motor sugerido: **20 CV** (4 polos, Toshiba)
- Carregamento com motor de 20 CV: **71,06%**
- Melhoria significativa na eficiência operacional

**2. Benefícios da Substituição:**
- ✅ Operação na faixa ótima de eficiência (50-100%)
- ✅ Redução de perdas elétricas
- ✅ Maior fator de potência
- ✅ Menor consumo energético anual
- ✅ Melhor rendimento do motor

### 💰 Análise Econômica

**Consumo Energético Anual:**
| Motor        | Consumo (kWh/ano) | Economia vs. Atual |
|--------------|-------------------|--------------------|
| 50 CV (atual)| 29.866,82         | -                  |
| 20 CV        | 28.473,52         | **1.393,30 kWh/ano** |
| 25 CV        | 28.546,52         | 1.320,30 kWh/ano   |
| 30 CV        | 28.776,86         | 1.089,96 kWh/ano   |
| 40 CV        | 29.755,84         | 110,98 kWh/ano     |

**Economia Anual Estimada (motor 20 CV):**
- Redução de consumo: **4,66%** (1.393,30 kWh/ano)
- Economia financeira: **R$ 905,65/ano** (considerando tarifa de R$ 0,65/kWh)
- Economia em 10 anos: **R$ 9.056,50**

### ⚠️ Principais Problemas Identificados

1. **Superdimensionamento Severo**
   - Motor opera a 28,42% da capacidade nominal
   - Ideal seria operar entre 50-100%

2. **Baixa Eficiência Energética**
   - Rendimento atual: 87,55%
   - Rendimento com motor 20 CV: 91,84%
   - **Ganho de eficiência: 4,29 pontos percentuais**

3. **Desperdício de Energia**
   - 15,15% do tempo opera abaixo de 10% de carga
   - Perdas elevadas em baixo carregamento

4. **Picos de Partida**
   - 104 ocorrências com corrente > 120% da nominal
   - Maior pico: 389,29 A (8,46x a corrente nominal)

## ⚠️ Considerações Técnicas

### Limitações do Método
- A linearização é menos precisa em cargas muito baixas (< 25%)
- Variações de tensão podem afetar as medições
- Temperatura ambiente influencia o desempenho
- Harmônicos na rede podem distorcer resultados

## 💡 Principais Conclusões e Insights

### 🎯 Conclusões da Análise

1. **Superdimensionamento Confirmado**
   - Motor de 50 CV opera com apenas **28,42%** de carga média
   - Faixa ideal de operação: 50-100%
   - **Conclusão**: Motor está significativamente superdimensionado

2. **Perfil de Operação**
   - **55,49%** do tempo: Operação em carga muito baixa (0-30%)
   - **38,78%** do tempo: Operação em carga baixa (30-50%)
   - **5,73%** do tempo: Operação em carga adequada (>50%)
   - **Conclusão**: Processo tem demanda de potência relativamente constante e baixa

3. **Oportunidade de Eficiência Energética**
   - Redução potencial de **1.393 kWh/ano** (4,66%)
   - Melhoria de rendimento de **87,55%** para **91,84%**
   - **Conclusão**: Substituição por motor 20 CV é tecnicamente viável e economicamente interessante

4. **Qualidade da Operação**
   - Corrente média: **31,29 A** (68% da nominal)
   - Picos de partida bem controlados
   - Desequilíbrio entre fases dentro dos limites aceitáveis
   - **Conclusão**: Motor opera em boas condições, mas com capacidade ociosa

### 📊 Comparativo Motor Atual vs. Recomendado

| Aspecto                  | Motor 50 CV (Atual) | Motor 20 CV (Recomendado) | Melhoria    |
|--------------------------|---------------------|---------------------------|-------------|
| Carregamento Médio       | 28,42%              | 71,06%                    | +150%       |
| Rendimento              | 87,55%              | 91,84%                    | +4,29 p.p.  |
| Consumo Anual (kWh)     | 29.866,82           | 28.473,52                 | -4,66%      |
| Faixa de Operação       | Muito baixa         | Ideal                     | ✅          |
| Adequação à Carga       | Superdimensionado   | Adequado                  | ✅          |
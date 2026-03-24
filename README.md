# 📊 Documentação do Modelo — `duas_meninas`

> **Power BI Desktop · Modelo Semântico Tabular**
> Gerado em: 24 de março de 2026

---

## 1. Resumo do Modelo

| Propriedade | Valor |
|---|---|
| **Nome do Modelo** | duas_meninas |
| **Total de Tabelas** | 9 tabelas (excluindo tabelas de data locais) |
| **Total de Colunas** | 78 colunas |
| **Total de Relacionamentos** | 6 relacionamentos |
| **Total de Medidas DAX** | 15 medidas |
| **Tabela de Medidas** | `_Medidas` (tabela centralizada) |
| **Tabela Fato Principal** | `Dados` |
| **Calendário** | `CALENDARIO DAX` (gerado via DAX) |

---

## 2. Tabelas e Colunas

### 📋 Dados
> Tabela fato principal com os lançamentos de vendas, receitas e custos.

| Coluna | Tipo |
|---|---|
| Check | `Int64` |
| Cód | `Int64` |
| Fornecedor | `String` |
| Cliente | `String` |
| Cliente 1 | `String` |
| Cód Cliente 1 | `Int64` |
| Data Emissão NF | `DateTime` |
| Receita (R$) | `Double` |
| Custo sobre as Vendas (R$) | `Double` |
| PMV (R$/Kg) | `Double` |
| MC (R$) | `Double` |
| Cód_1 | `Int64` |
| Miúdos (R$) | `Double` |
| MC com Miúdo (R$) | `Double` |
| Boi | `Double` |
| Column5 | `DateTime` |

---

### 📋 Clientes
> Tabela dimensão com informações comerciais e financeiras por cliente.

| Coluna | Tipo |
|---|---|
| Cod | `Int64` |
| Nome | `String` |
| Vendedor | `String` |
| R$/Kg | `Double` |
| Total Custo sobre PMV(%) | `Double` |
| Comissão (%) | `Double` |
| Retorno Financeiro (%) | `Double` |
| PDD(%) + Embalagens (%) | `Double` |

---

### 📋 Tipo
> Tabela dimensão que classifica o tipo de produto/operação.

| Coluna | Tipo |
|---|---|
| Cód_1 | `Int64` |
| NomTipo | `String` |

---

### 📋 Tipo_Fornecedor
> Tabela dimensão que classifica o tipo de fornecedor.

| Coluna | Tipo |
|---|---|
| Cód | `Int64` |
| NomTipo | `String` |

---

### 📋 CALENDARIO DAX
> Tabela de datas calculada em DAX, utilizada para análises temporais.

| Coluna | Tipo |
|---|---|
| Date | `DateTime` |
| Ano | `Int64` |
| Mês | `Int64` |
| Nome do Mês | `String` |
| Mês Abrev | `String` |
| trimestre | `Int64` |
| Semestre | `String` |
| Dia | `Int64` |
| DiasSemana | `String` |
| SemanaAbrv | `String` |
| Ano-Mes | `String` |
| AnoMesOrdem | `Int64` |
| DiaSemanaOrdem | `Int64` |
| SemanaAno | `Int64` |
| MesAtual | `String` |

---

### 📋 xParametro
> Tabela auxiliar de parâmetros para controle dinâmico de campos e ordenação.

| Coluna | Tipo |
|---|---|
| xParametro | `String` |
| xParametro Campos | `String` |
| xParametro Pedido | `Int64` |

---

### 📋 DataAtualizacao
> Tabela com a data de atualização dos dados.

| Coluna | Tipo |
|---|---|
| data atualizada | `DateTime` |

---

### 📋 xSenha
> Tabela auxiliar de controle de acesso (senha digitada pelo usuário).

| Coluna | Tipo |
|---|---|
| xSenha | `Int64` |

---

### 📋 TB_Senha
> Tabela de controle de acesso com usuários e senhas cadastradas.

| Coluna | Tipo |
|---|---|
| Acesso | `String` |
| Senha | `Int64` |

---

## 3. Relacionamentos

Todos os relacionamentos possuem direção de filtro única (**One Direction**) e estão **ativos**. O modelo segue o padrão estrela com a tabela `Dados` como fato central.

| Tabela Origem | Coluna Origem | Tabela Destino | Coluna Destino | Cardinalidade |
|---|---|---|---|---|
| `Dados` | Data Emissão NF | `CALENDARIO DAX` | Date | Muitos → Um |
| `Dados` | Cód | `Tipo_Fornecedor` | Cód | Muitos → Um |
| `Dados` | Cód_1 | `Tipo` | Cód_1 | Muitos → Um |
| `DataAtualizacao` | data atualizada | `LocalDateTable (DataAtualizacao)` | Date | Muitos → Um |
| `Dados` | Column5 | `LocalDateTable (Column5)` | Date | Muitos → Um |
| `CALENDARIO DAX` | Date | `LocalDateTable (CALENDARIO DAX)` | Date | Muitos → Um |

---

## 4. Medidas DAX

As medidas estão organizadas principalmente na tabela `_Medidas`, com exceção das medidas de controle de acesso (`xSenha` e `Valor xSenha`).

---

### 4.1 Medidas Financeiras

#### `$ Receita`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | `R$ #,0.00` |

```dax
// Soma total da receita sem filtros
SUM( Dados[Receita (R$)] )
```

---

#### `$ Custos sobre Vendas`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | `R$ #,0.00` |

```dax
// Calculo total de custos sobre vendas
SUM( Dados[Custo sobre as Vendas (R$)] )
```

---

#### `$ MC`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | `R$ #,0.00` |

```dax
// Margem Contribuição
SUM( Dados[MC (R$)] )
```

---

#### `$ Miudos`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | `R$ #,0.00` |

```dax
// Soma total de miudos
SUM( Dados[Miúdos (R$)] )
```

---

#### `$ MC com Miudos`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | `R$ #,0.00` |

```dax
// Margem Contribuição com Miudos
SUM( Dados[MC com Miúdo (R$)] )
```

---

#### `$ Tickt Medio`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | `R$ #,0.00` |

```dax
// ticket medio mostra o valor medio mensal da empresa
DIVIDE( [$ Receita], [# Qtd Lancamentos], 0 )
```

---

### 4.2 Medidas Percentuais

#### `% MC vs Receita`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | `0.00%` |

```dax
// % da margem contribuição vs Receita
DIVIDE( [$ MC], [$ Receita], 0 )
```

---

#### `% Boi`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | `0.00%` |

```dax
// Divide MC com Miudos vs Receita
DIVIDE( [$ MC com Miudos], [$ Receita] , 0 )
```

---

#### `% Receita`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | `0.00%` |

```dax
VAR vTotal =
CALCULATE(
    [$ Receita],
    ALL( Dados ),
    VALUES( 'CALENDARIO DAX'[Ano-Mes] )
)

RETURN
DIVIDE( [$ Receita], vTotal, 0 )
```

---

#### `% Acumulado`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | `0.00%` |

```dax
VAR vTOTAL =
CALCULATE(
    [% Receita],
    WINDOW(
        1,
        ABS,
        0,
        REL,
        ALLSELECTED(Dados[Cliente 1]),
        ORDERBY([% Receita], DESC)
    )
)
RETURN
IF(
    ISBLANK( [$ Receita] ), BLANK(),
    vTOTAL
)
```

---

### 4.3 Medidas de Contagem e Ranking

#### `# Qtd Lancamentos`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Int64 |
| **Formato** | `0` |

```dax
// Quantidade de Notas Lançadas
COUNTROWS( Dados )
```

---

#### `RANK`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Int64 |
| **Formato** | Geral |

```dax
VAR vRANCK =
RANKX(
    ALL(Dados[Cliente 1]),
    [$ Receita],
    ,
    DESC,
    DENSE
)
RETURN
vRANCK
```

---

#### `# Rotulos Graficos`
| Propriedade | Valor |
|---|---|
| **Tabela** | `_Medidas` |
| **Tipo** | Double |
| **Formato** | Dinâmico (`formatStringExpression`) |

```dax
[$ Receita]
// formatStringExpression: fxFormatNumber( SELECTEDMEASURE() )
```

---

### 4.4 Medidas de Controle de Acesso

> Medidas utilizadas para autenticação e controle de acesso ao relatório por senha.

#### `Valor xSenha`
| Propriedade | Valor |
|---|---|
| **Tabela** | `xSenha` |
| **Tipo** | Int64 |
| **Formato** | `0` |

```dax
SELECTEDVALUE('xSenha'[xSenha], 0)
```

---

#### `xSenha`
| Propriedade | Valor |
|---|---|
| **Tabela** | `TB_Senha` |
| **Tipo** | String |
| **Formato** | Texto |

```dax
IF(
    HASONEFILTER( TB_Senha[Acesso] ) && xSenha[Valor xSenha] = MAX( TB_Senha[Senha] ),
    "HOME",
    "Senha Incorreta"
)
```

---

*Documentação gerada via Power BI MCP Server · duas_meninas · 24/03/2026*
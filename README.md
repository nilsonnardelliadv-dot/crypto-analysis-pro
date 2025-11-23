# 🚀 Crypto Analysis Pro

Sistema completo de análise técnica de criptomoedas com método Wyckoff e indicadores profissionais.

**⚠️ IMPORTANTE: Este é um sistema educacional para simulação. Não constitui recomendação de investimento. Todos os trades são fictícios.**

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Como Usar](#como-usar)
- [Indicadores Técnicos](#indicadores-técnicos)
- [Método Wyckoff](#método-wyckoff)
- [Sistema de Alertas](#sistema-de-alertas)
- [Simulador de Trading](#simulador-de-trading)
- [Gerenciamento de Tokens](#gerenciamento-de-tokens)
- [Exportação de Dados](#exportação-de-dados)
- [Troubleshooting](#troubleshooting)
- [Arquitetura do Sistema](#arquitetura-do-sistema)
- [Licença](#licença)

## 🎯 Visão Geral

Crypto Analysis Pro é um sistema web completo para análise técnica de criptomoedas, desenvolvido em um único arquivo HTML standalone. O sistema oferece:

- **6 Indicadores Técnicos Profissionais** (RSI, MACD, Bollinger Bands, ATR, Score de Confluência, Score de Assimetria)
- **Sistema Wyckoff Completo** com detecção automática de 6 sinais e 3 fases
- **Sistema de Alertas Inteligente** com alertas manuais, Fibonacci automático e 100% de lucro
- **Simulador de Trading** com P&L e histórico completo
- **Interface Moderna** com dark mode, responsiva e mobile-first
- **Integração TradingView** para análise avançada de gráficos
- **Exportação Excel/CSV** com filtros avançados

## ✨ Funcionalidades

### 1. Core Engine - Indicadores Técnicos

#### RSI Real (14 períodos)
- Cálculo profissional usando EMA (Exponential Moving Average)
- Identifica condições de sobrecompra (>70) e sobrevenda (<30)
- Base para decisões de entrada em posições

#### MACD (12/26/9)
- Moving Average Convergence Divergence
- Histograma para identificação de momentum
- Detecção de divergências para reversões

#### Bandas de Bollinger (20 períodos, 2σ)
- Identificação de volatilidade
- %B para posicionamento relativo
- Squeeze detection para breakouts

#### ATR (14 períodos)
- Average True Range para volatilidade
- Cálculo de stop loss adequado
- Gestão de risco por ativo

#### Score de Confluência Técnica (0-100)
- Combina 6 indicadores ponderados
- RSI (20 pontos)
- MACD (15 pontos)
- Bollinger Bands (15 pontos)
- Fase Wyckoff (25 pontos)
- Variação de Preço (15 pontos)
- Volume (10 pontos)

#### Score de Assimetria (0-100)
- Análise risco/retorno
- Baseado em high/low 24h
- Ajustado por RSI para oportunidades

### 2. Sistema Wyckoff

O método Wyckoff identifica a "pegada" dos grandes players (institucionais) no mercado através de 6 sinais principais:

#### Spring (Armadilha de Venda)
- **O que é**: Movimento falso abaixo do suporte seguido de recuperação rápida
- **Interpretação**: Grandes players eliminam vendedores fracos antes de subir
- **Ação**: Sinal de compra forte
- **Confiança típica**: 75%

#### SOS - Sign of Strength (Sinal de Força)
- **O que é**: Aumento de preço com volume acima da média
- **Interpretação**: Demanda institucional entrando
- **Ação**: Confirmação de tendência de alta
- **Confiança típica**: 70%

#### SC - Selling Climax (Clímax de Venda)
- **O que é**: Queda brusca com volume extremo
- **Interpretação**: Pânico no mercado, absorção institucional
- **Ação**: Possível fim da queda, preparação para acumulação
- **Confiança típica**: 80%

#### AR - Automatic Rally (Rally Automático)
- **O que é**: Recuperação rápida após selling climax
- **Interpretação**: Absorção completada, falta de vendedores
- **Ação**: Confirmação de fase de acumulação
- **Confiança típica**: 65%

#### UTAD - Upthrust After Distribution
- **O que é**: Movimento falso acima da resistência com volume fraco
- **Interpretação**: Armadilha para compradores, preparação para queda
- **Ação**: Sinal de venda ou saída
- **Confiança típica**: 75%

#### LPSY - Last Point of Supply
- **O que é**: Último ponto de oferta antes da queda
- **Interpretação**: Distribuição institucional completa
- **Ação**: Sinal de venda forte
- **Confiança típica**: 70%

#### Fases Wyckoff

**Acumulação**
- Grandes players coletando ativos
- Sinais: Spring, SOS, SC, AR
- Preço em região de baixa
- Momento ideal para compra

**Distribuição**
- Grandes players vendendo para o varejo
- Sinais: UTAD, LPSY
- Preço em região de alta
- Momento de cautela ou venda

**Neutro**
- Sem sinais claros
- Aguardar definição de fase

### 3. Sistema de Alertas

#### Alertas Manuais
- Crie alertas de preço-alvo (acima/abaixo)
- Adicione notas para contexto
- Notificação quando o preço for atingido

#### Alertas Fibonacci Automáticos
- 9 níveis calculados automaticamente:
  - 0% (mínima 7d)
  - 23.6% (retração fraca)
  - 38.2% (retração média)
  - 50% (retração forte)
  - 61.8% (golden ratio)
  - 78.6% (retração profunda)
  - 100% (máxima 7d)
  - 138.2% (extensão 1)
  - 161.8% (extensão 2)
  - 261.8% (extensão 3)
- Um clique para criar alerta em qualquer nível
- Distância percentual do preço atual

#### Alerta 100% de Lucro
- Dispara automaticamente quando posição dobra de valor
- Baseado em trades simulados
- Celebra conquistas importantes

### 4. Simulador de Trading

#### Registro de Operações
- **Compras**: Abre posições longas
- **Vendas**: Fecha posições e calcula P&L

#### Cálculo de P&L
- P&L em valor absoluto (USD)
- P&L percentual
- Fechamento automático de posições

#### Dashboard de Performance
- P&L total
- Trades ganhos vs perdidos
- Win rate
- Trades com 100%+ de lucro

#### Histórico Completo
- Todas as operações registradas
- Posições abertas vs fechadas
- Data, preço, quantidade, notas

### 5. Gerenciamento de Tokens

#### 30 Tokens Base (Protegidos)
```
BTC, ETH, SOL, BNB, XRP, ADA, AVAX, DOT, MATIC, LINK,
UNI, AAVE, ATOM, LTC, NEAR, ARB, OP, IMX, SUI, APT,
INJ, SEI, TIA, PENDLE, RENDER, FET, GRT, STX, KAS, TAO
```

#### Busca e Adição via CoinGecko
- Busque qualquer token listado no CoinGecko
- Adicione com um clique
- Dados atualizados em tempo real

#### Remoção de Tokens Customizados
- Tokens base são protegidos
- Tokens adicionados podem ser removidos
- Preferências salvas localmente

### 6. Interface e Experiência

#### Design Moderno
- CSS Grid e Flexbox
- Animações suaves
- Cards expansíveis
- Hover states

#### Dark Mode
- Paleta de cores otimizada
- Transições suaves
- Persistência de preferência
- Conforto visual

#### Responsivo 100%
- Mobile-first approach
- Suporta de 320px até 4K
- Touch-friendly
- Bottom sheets para mobile

#### Sistema de Filtros
- Busca textual (símbolo/nome)
- Filtro por fase Wyckoff
- Ordenação customizável (8 opções)
- Atualização em tempo real

### 7. Dashboards e Visualizações

#### Métricas Globais
- **BTC Dominance**: % do mercado
- **Fear & Greed Index**: Sentimento do mercado
- **Altseason Index**: 100 - BTC Dominance
- **Total Market Cap**: Capitalização total

#### Destaques do Mercado
- Top Gainer 24h
- Top Loser 24h
- Melhor Assimetria
- Menor RSI (sobrevenda)

#### Sparklines (Gráficos Miniatura)
- Canvas API
- 7 dias de histórico
- Verde para alta, vermelho para queda
- Visualização rápida de tendência

#### Integração TradingView
- Acesso direto aos charts avançados
- Análise técnica profissional
- Múltiplos timeframes

### 8. Exportação de Dados

#### Formato Excel/CSV
- Arquivo .csv compatível com Excel, Sheets, etc.
- Encoding UTF-8 com BOM

#### Filtros Avançados
- **Por Tipo**: Todos, Compras, Vendas, Fechados, Abertos
- **Por Data**: Range customizável
- **Por Ticker**: Filtro específico
- **Campos Opcionais**: Wyckoff, Score Técnico, ATR

#### Download Direto
- Um clique para exportar
- Nome de arquivo com timestamp
- Formato padrão do mercado

### 9. Integrações de API

#### CoinGecko API
```
Endpoint: /api/v3/coins/markets
Dados: Preço, Market Cap, Volume, Sparklines, Variações
Taxa de atualização: 60 segundos
```

#### Fear & Greed Index API
```
Endpoint: https://api.alternative.me/fng/
Dados: Índice 0-100, Classificação
Taxa de atualização: 60 segundos
```

#### Auto-Refresh
- Countdown visual
- Retry automático (até 3 tentativas)
- Exponential backoff
- Error handling robusto

## 📚 Como Usar

### Primeiro Acesso

1. **Abra o arquivo `index.html`** em qualquer navegador moderno (Chrome, Firefox, Safari, Edge)
2. **Aguarde o carregamento inicial** (2-3 segundos)
3. **Explore as métricas globais** no topo da página
4. **Role para baixo** para ver os cards de criptomoedas

### Navegando pelos Cards

1. **Clique em um card** para expandir e ver detalhes completos
2. **Veja os indicadores técnicos** na seção expandida
3. **Confira os níveis Fibonacci** com distâncias calculadas
4. **Use os botões de ação** na parte inferior do card expandido

### Criando Alertas

#### Alerta Manual
1. Expanda o card da criptomoeda desejada
2. Clique em **"🔔 Criar Alerta"**
3. Escolha o tipo (Acima/Abaixo)
4. Defina o preço-alvo
5. Adicione uma nota (opcional)
6. Clique em **"Criar Alerta"**

#### Alerta Fibonacci
1. Expanda o card da criptomoeda
2. Na seção "Níveis Fibonacci"
3. Clique no botão 🔔 ao lado do nível desejado
4. Alerta criado automaticamente

#### Gerenciando Alertas
1. Clique em **"🔔 Alertas"** no topo dos cards
2. Veja todos os alertas ativos e disparados
3. Remova alertas com o botão 🗑️

### Simulando Trades

#### Comprando
1. Expanda o card da criptomoeda
2. Clique em **"💰 Comprar"**
3. Ajuste o preço e quantidade
4. Adicione uma nota (opcional)
5. Confirme a compra

#### Vendendo
1. Expanda o card da criptomoeda
2. Clique em **"💸 Vender"**
3. Ajuste o preço e quantidade
4. O sistema calculará o P&L automaticamente
5. Confirme a venda

#### Visualizando Performance
1. Clique em **"💰 Trades"** no topo dos cards
2. Veja o P&L total
3. Confira trades ganhos vs perdidos
4. Analise posições abertas
5. Revise o histórico completo
6. Celebre os trades 100%+

### Adicionando Tokens

1. Clique em **"+ Adicionar Token"**
2. Digite o nome ou símbolo do token
3. Aguarde os resultados da busca (CoinGecko)
4. Clique em **"+ Adicionar"** no token desejado
5. O token será adicionado e os dados carregados

### Usando Filtros

#### Busca Textual
- Digite no campo "Buscar Token"
- Filtra por símbolo ou nome
- Atualização em tempo real (300ms debounce)

#### Fase Wyckoff
- Clique nos botões: Todos / Acumulação / Distribuição / Neutro
- Mostra apenas tokens na fase selecionada

#### Ordenação
- Use o dropdown "Ordenar Por"
- 8 opções disponíveis:
  - Score Técnico (Maior/Menor)
  - Assimetria (Maior/Menor)
  - Preço (Maior/Menor)
  - Variação 24h (Maior/Menor)

### Exportando Dados

1. Clique em **"📊 Exportar"**
2. Escolha o tipo de dados
3. Defina o range de datas (opcional)
4. Filtre por ticker específico (opcional)
5. Marque campos opcionais (Wyckoff, Score, ATR)
6. Clique em **"📥 Exportar CSV"**
7. O arquivo será baixado automaticamente

### Dark Mode

- Clique no botão **"🌙 Dark Mode"** no header
- A preferência é salva automaticamente
- Persiste entre sessões

### Acessando TradingView

1. Expanda o card da criptomoeda
2. Clique em **"📊 TradingView"**
3. Uma nova aba abrirá com o chart avançado

## 🔧 Indicadores Técnicos - Guia de Interpretação

### RSI (Relative Strength Index)

**Definição**: Oscilador de momentum que mede a velocidade e magnitude das mudanças de preço.

**Cálculo**: 
```
RSI = 100 - (100 / (1 + RS))
RS = Média de Ganhos / Média de Perdas (14 períodos com EMA)
```

**Interpretação**:
- **RSI > 70**: Sobrecomprado - Possível reversão de baixa
- **RSI 50-70**: Tendência de alta saudável
- **RSI 30-50**: Tendência de baixa ou consolidação
- **RSI < 30**: Sobrevenda - Possível reversão de alta

**Uso Prático**:
- Combine com fase Wyckoff de Acumulação
- RSI < 35 + Assimetria > 70 = Oportunidade ideal
- Evite comprar com RSI > 70

### MACD (Moving Average Convergence Divergence)

**Definição**: Indicador de tendência que mostra a relação entre duas médias móveis.

**Componentes**:
- **Linha MACD**: EMA(12) - EMA(26)
- **Linha de Sinal**: EMA(9) da linha MACD
- **Histograma**: MACD - Sinal

**Interpretação**:
- **Histograma > 0**: Momentum de alta
- **Histograma < 0**: Momentum de baixa
- **Cruzamento para cima**: Sinal de compra
- **Cruzamento para baixo**: Sinal de venda

**Divergências**:
- **Bullish**: Preço faz mínimas menores, MACD faz mínimas maiores
- **Bearish**: Preço faz máximas maiores, MACD faz máximas menores

### Bandas de Bollinger

**Definição**: Envelope de volatilidade com base em desvio padrão.

**Cálculo**:
- **Banda Média**: SMA(20)
- **Banda Superior**: SMA(20) + 2×σ
- **Banda Inferior**: SMA(20) - 2×σ
- **%B**: (Preço - Banda Inferior) / (Banda Superior - Banda Inferior)

**Interpretação**:
- **%B > 1**: Acima da banda superior (sobrecomprado)
- **%B 0.8-1.0**: Forte
- **%B 0.2-0.8**: Normal
- **%B 0-0.2**: Fraco
- **%B < 0**: Abaixo da banda inferior (sobrevenda)

**Squeeze Detection**:
- Bandas estreitas = Baixa volatilidade
- Preparação para breakout

### ATR (Average True Range)

**Definição**: Medida de volatilidade que considera gaps de preço.

**Cálculo**:
```
TR = max(High - Low, |High - Close anterior|, |Low - Close anterior|)
ATR = EMA(TR, 14)
```

**Uso Prático**:
- **Stop Loss**: 1.5 × ATR abaixo do preço de entrada
- **Take Profit**: 2-3 × ATR acima do preço de entrada
- **Tamanho de Posição**: Quanto maior o ATR, menor a posição

### Score de Confluência Técnica

**Definição**: Score proprietário que combina múltiplos indicadores.

**Ponderação**:
- RSI: 20 pontos (favorece sobrevenda)
- MACD: 15 pontos (favorece histograma positivo)
- Bollinger: 15 pontos (favorece %B baixo)
- Wyckoff: 25 pontos (favorece acumulação)
- Variação: 15 pontos (favorece quedas)
- Volume: 10 pontos (favorece volume alto)

**Interpretação**:
- **80-100**: Oportunidade excepcional
- **60-79**: Boa oportunidade
- **40-59**: Neutra
- **20-39**: Evitar
- **0-19**: Alto risco

### Score de Assimetria

**Definição**: Relação risco/retorno ajustada por RSI.

**Cálculo**:
```
Upside = (High24h - Preço Atual) / Preço Atual
Downside = (Preço Atual - Low24h) / Preço Atual
Assimetria = Upside / Downside
Score = min(100, Assimetria × Multiplicador RSI × 30)

Multiplicador RSI:
- RSI < 30: 1.5×
- RSI < 40: 1.3×
- RSI < 50: 1.1×
- RSI ≥ 50: 1.0×
```

**Interpretação**:
- **≥ 70**: Excelente relação risco/retorno
- **60-69**: Boa relação
- **50-59**: Razoável
- **< 50**: Desfavorável

## 🔍 Troubleshooting

### Dados não carregam

**Problema**: Cards mostram apenas skeleton loaders

**Soluções**:
1. Verifique sua conexão com a internet
2. Aguarde até 30 segundos (CoinGecko pode estar lento)
3. Pressione **F5** para recarregar a página
4. Abra o Console (F12) e verifique erros
5. Tente em modo anônimo (pode ser bloqueio de extensões)

### Alertas não disparam

**Problema**: Preço atingiu o alvo mas não houve notificação

**Soluções**:
1. Verifique se o alerta foi criado corretamente (botão "🔔 Alertas")
2. Confirme que o preço realmente atingiu o alvo
3. Os alertas são verificados a cada 60 segundos
4. Se a página estava fechada, reabra para verificar

### Trades não aparecem

**Problema**: Trades criados não aparecem no histórico

**Soluções**:
1. Verifique o LocalStorage (F12 > Application > LocalStorage)
2. Limpe o cache do navegador
3. Tente em modo anônimo
4. Verifique se o navegador permite LocalStorage

### Export CSV com caracteres estranhos

**Problema**: Caracteres especiais aparecem incorretamente no Excel

**Soluções**:
1. Abra o CSV no Excel via "Dados > De Texto/CSV"
2. Selecione encoding UTF-8
3. Use Google Sheets (melhor suporte a UTF-8)

### Dark Mode não persiste

**Problema**: Dark mode reseta ao recarregar a página

**Soluções**:
1. Verifique se LocalStorage está habilitado
2. Limpe cookies e tente novamente
3. Verifique se está em modo anônimo (não persiste)

### Auto-refresh parou

**Problema**: Countdown parou de funcionar

**Soluções**:
1. Recarregue a página (F5)
2. Clique em "🔄 Atualizar" manualmente
3. Verifique se há erro no Console (F12)

### API Rate Limit

**Problema**: Mensagem de erro "Too Many Requests"

**Soluções**:
1. CoinGecko tem limite de 50 chamadas/minuto (gratuito)
2. Aguarde 1 minuto antes de atualizar novamente
3. Reduza o número de tokens customizados
4. Use o auto-refresh de 60s (já otimizado)

## 🏗️ Arquitetura do Sistema

### Estrutura do Código

```
index.html (arquivo único)
├── <head>
│   ├── Meta tags & Title
│   ├── TradingView Script
│   └── <style> (CSS inline)
│       ├── CSS Variables (Light/Dark themes)
│       ├── Reset & Base styles
│       ├── Layout components
│       ├── Card styles
│       ├── Modal & Toast
│       ├── Responsive media queries
│       └── Utility classes
├── <body>
│   ├── Toast Container
│   ├── Header
│   │   ├── Title & Disclaimer
│   │   └── Controls (Theme, Refresh, Countdown)
│   ├── Main
│   │   ├── Global Metrics section
│   │   ├── Token Management section
│   │   ├── Filters section
│   │   ├── Market Highlights section
│   │   └── Crypto Cards section
│   ├── Floating Action Button
│   ├── Bottom Sheet (mobile tooltips)
│   └── <script> (JavaScript inline)
│       ├── Global Variables & State
│       ├── Utility Functions
│       ├── Technical Indicators
│       ├── Wyckoff Analysis
│       ├── Scoring Systems
│       ├── Fibonacci Calculations
│       ├── Sparkline Drawing
│       ├── API Functions
│       ├── Rendering Functions
│       ├── Alerts System
│       ├── Trading Simulator
│       ├── Export Functions
│       ├── Token Management
│       ├── Storage Functions
│       ├── Auto Refresh
│       ├── Event Listeners
│       └── Initialization
└── </body>
```

### Fluxo de Dados

```
1. Initialization
   └─> Load from LocalStorage (theme, tokens, alerts, trades)
   └─> Fetch APIs (CoinGecko, Fear & Greed)
   └─> Calculate indicators (RSI, MACD, Bollinger, ATR)
   └─> Analyze Wyckoff (phase, signals, confidence)
   └─> Calculate scores (Technical, Asymmetry)
   └─> Calculate Fibonacci levels
   └─> Render UI
   └─> Start auto-refresh

2. Auto-refresh (every 60s)
   └─> Fetch APIs
   └─> Recalculate everything
   └─> Check alerts
   └─> Re-render UI

3. User Actions
   ├─> Filter/Sort → Re-render cards
   ├─> Create Alert → Save to LocalStorage
   ├─> Execute Trade → Save to LocalStorage → Recalculate P&L
   ├─> Add Token → Save to LocalStorage → Fetch new data
   └─> Export CSV → Generate file → Trigger download
```

### State Management

```javascript
appState = {
    tokens: Array<string>,           // CoinGecko IDs
    cryptoData: Object<id, data>,    // Processed coin data
    alerts: Array<Alert>,            // All alerts
    trades: Array<Trade>,            // All trades
    filteredData: Array<Coin>,       // Current filtered view
    currentPhaseFilter: string,      // 'all', 'accumulation', etc.
    currentSort: string,             // Sort criteria
    searchTerm: string,              // Search filter
    autoRefreshInterval: number,     // Interval ID
    countdownInterval: number,       // Countdown ID
    refreshSeconds: number           // Countdown value
}
```

### LocalStorage Keys

```
crypto_theme        → 'light' | 'dark'
crypto_tokens       → Array<string> (CoinGecko IDs)
crypto_alerts       → Array<Alert>
crypto_trades       → Array<Trade>
```

### API Endpoints

```
CoinGecko Markets
GET https://api.coingecko.com/api/v3/coins/markets
?vs_currency=usd
&ids={comma-separated IDs}
&order=market_cap_desc
&sparkline=true
&price_change_percentage=24h,7d

CoinGecko Global
GET https://api.coingecko.com/api/v3/global

CoinGecko Search
GET https://api.coingecko.com/api/v3/search
?query={search term}

Fear & Greed Index
GET https://api.alternative.me/fng/
```

### Performance Optimization

- **Debouncing**: Search input (300ms)
- **Retry Logic**: API failures (3 attempts, exponential backoff)
- **Lazy Loading**: TradingView widgets (on demand)
- **Canvas Rendering**: Sparklines (native performance)
- **LocalStorage**: Minimize API calls
- **Single File**: No HTTP requests for assets
- **CSS Animations**: GPU-accelerated transforms

## 🎨 Personalização

### Adicionando Novos Indicadores

1. Abra `index.html`
2. Localize a seção `// ========== TECHNICAL INDICATORS ==========`
3. Adicione sua função de cálculo
4. Integre no `fetchCryptoData()` para calcular para cada moeda
5. Adicione ao card no `createCryptoCard()`
6. Opcionalmente, adicione peso ao `calculateTechnicalScore()`

### Modificando Cores (Light Mode)

```css
:root {
    --primary: #3b82f6;      /* Azul principal */
    --success: #10b981;      /* Verde sucesso */
    --warning: #f59e0b;      /* Laranja alerta */
    --danger: #ef4444;       /* Vermelho perigo */
    --bg-primary: #ffffff;   /* Fundo principal */
    --bg-secondary: #f8fafc; /* Fundo secundário */
    --bg-card: #ffffff;      /* Fundo dos cards */
    --text-primary: #0f172a; /* Texto principal */
    --text-secondary: #475569; /* Texto secundário */
    --text-muted: #94a3b8;   /* Texto desbotado */
}
```

### Modificando Cores (Dark Mode)

```css
[data-theme="dark"] {
    --primary: #60a5fa;      /* Azul claro */
    --success: #34d399;      /* Verde claro */
    --warning: #fbbf24;      /* Laranja claro */
    --danger: #f87171;       /* Vermelho claro */
    --bg-primary: #0f172a;   /* Fundo escuro */
    --bg-secondary: #1e293b; /* Fundo escuro secundário */
    --bg-card: #1e293b;      /* Cards escuros */
    --text-primary: #f1f5f9; /* Texto claro */
    --text-secondary: #cbd5e1; /* Texto claro secundário */
    --text-muted: #64748b;   /* Texto claro desbotado */
}
```

### Modificando Tokens Base

1. Localize `const BASE_TOKENS = [...]`
2. Adicione ou remova IDs do CoinGecko
3. Para encontrar IDs, use: https://www.coingecko.com/ (ID está na URL)

### Ajustando Auto-Refresh

```javascript
// Altere o intervalo (em milissegundos)
// 60000 = 60 segundos
appState.autoRefreshInterval = setInterval(() => {
    refreshData();
}, 60000); // Mude este valor
```

## 🛡️ Segurança e Privacidade

- ✅ **Sem Backend**: Tudo roda no browser
- ✅ **Dados Locais**: LocalStorage apenas
- ✅ **Sem Credenciais**: Não pede login/senha
- ✅ **APIs Públicas**: CoinGecko e Fear & Greed são gratuitas
- ✅ **Open Source**: Código visível e auditável
- ⚠️ **Cuidado**: Não use este sistema para decisões financeiras reais

## 📱 Compatibilidade

### Navegadores Suportados
- ✅ Chrome 90+ (recomendado)
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ⚠️ Opera (não testado extensivamente)
- ❌ Internet Explorer (não suportado)

### Dispositivos
- ✅ Desktop (1920×1080, 2560×1440, 4K)
- ✅ Laptop (1366×768, 1920×1080)
- ✅ Tablet (768×1024, 1024×1366)
- ✅ Mobile (320px+, 375×667, 414×896)

### Recursos Necessários
- JavaScript habilitado
- LocalStorage habilitado
- Conexão com internet
- Canvas API (para sparklines)

## 🚀 Deployment

### Opção 1: Arquivo Local
1. Baixe `index.html`
2. Abra no navegador
3. Pronto!

### Opção 2: GitHub Pages
1. Crie um repositório
2. Faça upload do `index.html`
3. Ative GitHub Pages nas configurações
4. Acesse via `https://seu-usuario.github.io/repo-name`

### Opção 3: Netlify
1. Faça upload do `index.html` no Netlify
2. Deploy automático
3. URL customizável

### Opção 4: Vercel
1. Importe o repositório no Vercel
2. Deploy automático
3. Domínio gratuito

## 📝 Licença

MIT License

Copyright (c) 2024 Crypto Analysis Pro

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/NovaFuncionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/NovaFuncionalidade`)
5. Abra um Pull Request

## 📧 Suporte

Para dúvidas, sugestões ou problemas:
- Abra uma Issue no GitHub
- Consulte a seção de Troubleshooting acima
- Revise o código-fonte (está todo comentado!)

## 🎓 Disclaimer Legal

**IMPORTANTE - LEIA COM ATENÇÃO**

Este software é fornecido apenas para fins educacionais e de simulação. Não constitui:

- ❌ Recomendação de investimento
- ❌ Consultoria financeira
- ❌ Análise profissional
- ❌ Garantia de lucros

**Uso por sua conta e risco**:
- Os trades são fictícios e simulados
- Os indicadores são educacionais
- Os alertas não constituem sinais de compra/venda
- Criptomoedas são ativos de alto risco
- Você pode perder todo o capital investido

**Consulte um profissional**:
Antes de investir, consulte um assessor financeiro certificado. Este sistema não substitui análise profissional.

## 🌟 Agradecimentos

- **CoinGecko**: API gratuita e confiável
- **Alternative.me**: Fear & Greed Index
- **TradingView**: Widgets de charts avançados
- **Comunidade Crypto**: Feedback e sugestões

---

**Desenvolvido com ❤️ para a comunidade crypto**

**Versão**: 1.0.0  
**Última Atualização**: Novembro 2024  
**Status**: ✅ Produção

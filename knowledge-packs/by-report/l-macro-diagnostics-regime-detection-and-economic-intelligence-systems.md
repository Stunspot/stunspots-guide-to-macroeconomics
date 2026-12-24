---
type: Playbook
title: "L. Macro Diagnostics, Regime Detection, and Economic Intelligence Systems — Operational Frameworks for Interpreting Macro Signals and Detecting Structural Transitions"
description: "Converts the canon into diagnostic practice: regime detection, signal interpretation, nowcasting, stress indicators, and intelligence systems."
tags:
  - macroeconomics
  - monetary-systems
  - macro
  - diagnostics
  - regime
  - detection
  - l-dia
status: stable
generated:
  by: "team:collaborative-dynamics"
  at: "2026-12-22T09:30:00Z"
verified:
  - by: "process:cd-canon-v1.1-reconciliation"
    at: "2026-12-22T09:30:00Z"
sources:
  - id: canon-k-cri
    resource: "/k-financial-instability-crisis-cascades-and-systemic-collapse-mechanics.md"
    title: "K. Financial Instability, Crisis Cascades, and Systemic Collapse Mechanics — Failure Propagation, Contagion Dynamics, and Macro-System Breakdown Patterns"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039281"
    title: "Stunspot’s Guide to Macroeconomics (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report L (13 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot’s Guide to Macroeconomics"
x-cd-canon-version: "1.2"
x-cd-report-code: "L"
x-cd-artifact-id: "L-DIA"
x-cd-volume: "Volume 4. J-M — Information Systems, Strategic Signaling, and Narrative Liquidity"
---
# L. Macro Diagnostics, Regime Detection, and Economic Intelligence Systems — Operational Frameworks for Interpreting Macro Signals and Detecting Structural Transitions

A fundamental challenge of macroeconomic diagnostics lies in the state-dependent nature of financial and real economy signals. An identical signal, such as a sharp depreciation of a currency or a rapid expansion of commercial credit, carries fundamentally divergent implications depending on the prevailing macroeconomic regime, active transmission channels, and systemic constraints. When a financial system is highly capitalized and unconstrained, a credit expansion reflects productive investment and real economic growth; conversely, within a highly leveraged, financially constrained regime, the same expansion can signal distress borrowing, speculative positioning, and a compounding build-up of systemic vulnerability. Macro diagnostics is therefore not the mechanical monitoring of isolated indicators. It is the disciplined extraction of regime-aware signals from noisy, high-dimensional datasets, oriented toward identifying structural transitions before they manifest as systemic crises.

This diagnostic task requires moving beyond static, linear frameworks that treat shocks as purely exogenous, unforecastable events. In reality, systemic vulnerability builds up endogenously during periods of loose financial conditions and low risk pricing. During these quiet periods, financial intermediaries and borrowers expand their balance sheets, accumulating leverage and funding mismatches. The resulting macro-financial imbalances do not immediately depress economic activity; rather, they act as latent systemic amplifiers. When an exogenous shock eventually strikes the system, these accumulated imbalances trigger non-linear feedback loops—such as forced deleveraging, asset fire sales, and credit contractions—which drastically amplify the initial shock and shift the entire economy into a stressed, constrained regime.

To operationalize economic intelligence under these conditions, analytical tools must be capable of endogenously identifying these regime transitions. This requires modeling the economy as a complex system characterized by non-linearities, threshold effects, and time-varying transition probabilities. By mapping the shifting relationships between financial constraints, credit acceleration, sovereign term structures, and offshore funding pressures, economists and policymakers can construct a dynamic, multidimensional diagnostic grid that converts raw data into decision-relevant macro-financial intelligence.

Governing this entire discipline is the core proposition: **macro diagnostics is the art of interpreting signals through regime context, transmission channels, and decision relevance**. Without a rigorous appreciation of the underlying regime, parsing a signal risks misinterpreting its structural direction and miscalibrating policy or portfolio responses.

## 1. Quantitative Engines of Regime Detection: Dynamic Factor and Vector Autoregressive Models

To detect structural turning points and assess systemic risk in real time, modern economic intelligence systems rely on advanced time-series architectures. Foremost among these are Regime-Switching Dynamic Factor Models (RS-DFMs) and Endogenous Regime-Switching Structural Vector Autoregressions (RS-SVARs). These methodologies allow analysts to process vast quantities of data while preserving the non-linear, state-dependent relationships that characterize macroeconomic regimes.

### Regime-Switching Dynamic Factor Models and the EM Algorithm

In high-dimensional environments where hundreds of economic indicators are released at varying frequencies, traditional econometric models suffer from the curse of dimensionality. RS-DFMs resolve this by assuming that a small set of unobserved, latent common factors drives the co-movements of a large number of observed macroeconomic variables. Mathematically, let `X_t` be an `N x 1` vector of observed, standardized macroeconomic indicators at time `t`. The static representation of the dynamic factor model is formulated as:

```text
X_t = Lambda * f_t + e_t
```

where `f_t` is a `K x 1` vector of latent dynamic factors (where `K << N`), `Lambda` is an `N x K` factor loading matrix, and `e_t` is an `N x 1` vector of idiosyncratic disturbances. To capture the non-linear dynamics of the business cycle, the dynamic behavior of the unobserved factors is modeled as a regime-switching process dictated by a latent state variable `S_t` (which can take discrete values such as `0` or `1`) representing expansionary or contractionary states:

```text
f_t = Phi(S_t) * f_{t-1} + eta_t
```

where `Phi(S_t)` is the state-dependent autoregressive transition matrix, and `eta_t ~ N(0, Sigma_eta)` represents the vector of normally distributed factor innovations.

Historically, estimating these models was computationally prohibitive due to the non-linear search space, requiring intensive numerical maximization techniques that frequently failed to converge when applied to large datasets. A critical computational breakthrough in regime-switching literature is the application of the Expectation-Maximization (EM) algorithm to RS-DFMs. The EM algorithm bypasses traditional numerical optimization by deriving closed-form solutions for parameter estimation in sequential steps:

1. **Expectation (E-Step):** Given a set of parameters, the algorithm estimates the unobserved latent factors `f_t` and the state probabilities `P(S_t = j | X_t)` using a filter-smoother apparatus.
2. **Maximization (M-Step):** The estimated factors and state probabilities are used to update the model parameters (`Lambda`, `Phi(S_t)`, `Sigma_eta`) via standard weighted linear regressions, leveraging the closed-form analytical solutions.

This approach delivers a superior trade-off between computational speed and estimation accuracy, making it highly practical for real-time nowcasting and backcasting exercises using vintage macro data. Empirical applications demonstrate that RS-DFMs estimated via the EM algorithm can endogenously match historical business cycle turning points, such as those designated by the National Bureau of Economic Research (NBER), often detecting these transitions well before formal committee announcements.

### Endogenous Regime-Switching SVARs and Financial Constraint States

While RS-DFMs excel at high-dimensional nowcasting, Structural Vector Autoregressive models with endogenous regime switching (RS-SVARs) are designed to isolate structural shocks and map their transmission across different states of the economy. A typical RS-SVAR with time-varying transition probabilities is specified as:

```text
Y_t = c(S_t) + A_1(S_t) * Y_{t-1} + ... + A_P(S_t) * Y_{t-P} + Omega(S_t) * epsilon_t
```

where `Y_t` is a vector of endogenous macro-financial variables, `S_t` represents the active regime, and `epsilon_t ~ N(0, I)` contains the structural shocks. The transition probabilities between states are not constant but are modeled as time-varying functions of endogenous economic state variables `Z_{t-1}`:

```text
P(S_t = j | S_{t-1} = i, Z_{t-1}) = Lambda(Z_{t-1}' * gamma_ij)
```

where `Lambda(.)` is a cumulative distribution function (such as the logistic function) and `Z_{t-1}` frequently includes measures of financial sector leverage, asset valuations, or credit spreads.

This framework is highly relevant for empirical macro-finance. Theoretical models of systemic risk—such as the balance sheet amplification mechanisms of Kiyotaki and Moore or the continuous-time financial instability models of Brunnermeier and Sannikov—demonstrate that financial shock transmission is highly non-linear. When financial institutions maintain low leverage and healthy capital cushions, a financial shock is easily absorbed, resulting in negligible real economic consequences. However, when leverage is highly elevated, a financial shock can push the system past a critical threshold into a "financial-constraint regime".

In this constrained state, the transition probability of remaining in a stressed regime rises endogenously. The transmission of financial shocks to the real economy undergoes a structural shift: the real effects are highly amplified as credit supply contracts, asset values decline, and fire-sale dynamics take hold. Empirical analyses of high-stress episodes in major advanced economies consistently confirm that financial shocks exert a far more severe, persistent contractionary impact on output and employment when the economy is in a financially constrained regime than when it is unconstrained.

| Operational Dimension | Regime-Switching Dynamic Factor Model (RS-DFM) | Endogenous Regime-Switching Structural VAR (RS-SVAR) |
| :---- | :---- | :---- |
| **Mathematical Core** | `X_t = Lambda * f_t + e_t` with state-dependent factor dynamics | `Y_t = c(S_t) + sum(A_p(S_t) * Y_{t-p}) + Omega(S_t) * epsilon_t` |
| **Transition Probability** | Constant transition probabilities (Markov-switching) | Time-varying, endogenous transition probabilities `P(S_t given Z_{t-1})` |
| **Data Dimensionality** | Extremely high (hundreds of series; dynamic big data vintages) | Low to moderate (typically 4 to 8 key structural macro variables) |
| **Estimation Method** | Expectation-Maximization (EM) algorithm with closed-form steps | Bayesian Markov Chain Monte Carlo (MCMC) with sign/zero identification |
| **Operational Output** | Real-time nowcasting, dynamic tracking of business cycle turning points | Structural shock identification, non-linear impulse responses, policy simulation |

## 2. Global Liquidity Physics and Offshore Balance Sheet Fragilities

Global liquidity reflects the overall ease of financing in international financial markets. Interpreting its dynamics requires tracking both the quantity of credit being extended and the pricing of synthetic funding across currency borders. Under the global dollar standard, offshore dollar funding markets act as the primary transmission channel of global monetary conditions.

### BIS vs. IMF Frameworks for Global Liquidity Monitoring

The Bank for International Settlements (BIS) and the International Monetary Fund (IMF) maintain complementary frameworks for analyzing global liquidity conditions.

The IMF's framework historically focuses on the funding side of the banking system, specifically analyzing bank balance sheet liabilities. It distinguishes between **core liabilities**—stable funding sources such as retail deposits that banks rely upon during normal periods—and **non-core liabilities**—unstable, short-term wholesale funding sourced from money market funds, other financial institutions, or international interbank markets. A rapid rise in non-core liabilities relative to core deposits is a classic early warning indicator of credit bubbles, over-leverage, and impending funding fragility.

Conversely, the BIS Global Liquidity Indicators (GLIs) focus primarily on the asset side, tracking the volume of credit extended to non-bank borrowers outside of the issuing currency area. The GLIs specifically monitor foreign currency credit denominated in the three major global reserve currencies: the US dollar, the euro, and the Japanese yen. This credit is delivered via two main channels:

1. **International Bank Lending:** Cross-border loans extended by globally active banks.
2. **International Bond Markets:** Sourced via the issuance of International Debt Securities (IDS).

Tracking these indicators is vital because a significant portion of offshore credit is denominated in US dollars, exposing foreign corporates, sovereigns, and financial institutions to exchange rate and rollover risks.

### The Dual Channels of Exchange Rate Transmission

The macroeconomic impact of global liquidity fluctuations is transmitted to domestic economies through two competing exchange rate channels:

* **The Trade Channel:** Standard open-economy macroeconomics posits that a depreciation of the domestic currency stimulates domestic economic activity by making exports cheaper and imports more expensive, thereby improving the net trade balance.
* **The Financial Channel:** Conversely, when domestic banks and non-bank corporations maintain substantial unhedged foreign currency liabilities (primarily denominated in USD), a depreciation of the domestic currency has a contractionary valuation effect.

As the domestic currency depreciates, the value of foreign currency liabilities rises relative to domestic assets and revenues. This balance sheet deterioration triggers a tightening of domestic financial conditions, reduces the borrowing capacity of local firms by worsening their leverage ratios, and forces domestic banks to pull back lending. Empirical evidence demonstrates that the financial channel of the exchange rate frequently dominates the trade channel, meaning that a dollar appreciation acts as a powerful global contractionary shock, particularly for emerging market economies (EMEs).

### Cross-Currency Basis Dynamics and Covered Interest Rate Parity Deviations

The primary price signal of stress in the global dollar funding architecture is the widening of the **cross-currency basis**. Theoretically, Covered Interest Rate Parity (CIP) is considered a fundamental arbitrage identity in international finance. Quoting `S_t` and `F_t` as units of foreign currency per 1 USD (consistent with Reports B, D, G, and K), CIP stipulates that the interest rate differential between two currencies in the cash market must offset the forward-to-spot exchange-rate ratio:

```text
CIP Equilibrium:       1 + r_t^USD = (1 + r_t^f) * (S_t / F_t)
With Basis Spread:     1 + r_t^USD = (1 + r_t^f + x_t) * (S_t / F_t)
Cross-Currency Basis:  x_t = (F_t / S_t) * (1 + r_t^USD) - (1 + r_t^f)
```

where `r_t^USD` is the cash US dollar funding rate, `r_t^f` is the foreign currency cash rate, `S_t` is the spot exchange rate (units of foreign currency per USD), `F_t` is the forward exchange rate, and `x_t` is the cross-currency basis. Under perfect capital mobility, any deviation from CIP would be instantly arbitraged away (`x_t = 0`).

When global banks and arbitrageurs face balance sheet constraints, CIP breaks down and `x_t` turns negative (`x_t < 0`), indicating that borrowing dollars synthetically (borrowing foreign currency and swapping it into dollars via FX derivatives) is strictly more expensive than borrowing dollars directly in the cash market.

Since 2008, a persistent negative USD basis has existed in major currency pairs, driven by structural and regulatory changes. These include:

1. **Monetary Policy Divergence:** Divergence between the Federal Reserve and other major central banks drives non-US investors to purchase US assets, increasing the demand to hedge foreign exchange risk via FX swaps.
2. **Post-Crisis Regulatory Reforms:** Enhanced capital requirements, leverage ratio constraints, and liquidity standards (such as Basel III) have reduced global banks' appetite for market-making and arbitrage trading, segmenting foreign exchange swap and money markets.

During acute crisis episodes (such as the Global Financial Crisis of 2008, the Eurozone Sovereign Debt Crisis of 2011, and the market turmoil of March 2020), the cross-currency basis widens dramatically to negative extremes, signaling a global "scramble for dollars".

```text
[Non-U.S. Banks & NBFIs] ---> (Fund USD Assets via Short-Term FX Swaps)
                                          |
                                          v
            [Dealer Balance Sheets Hit Basel III Leverage Limits]
              (Arbitrage constrained by regulatory leverage ratios)
                                          |
                                          v
           [Cross-Currency Basis (x_t) Widens Negatively; Severe Rollover Risk]
                         +----------------+----------------+
                         |                                 |
                         v                                 v
      [Standing Fed Swap-Line Access]          [No Standing Swap-Line Access]
          (Rapid Basis Recovery)           (Severe Funding Fragility & Cross-Border
                                                        Credit Cuts)
```

To counter this, the Federal Reserve utilizes standing swap lines with key central banks, allowing them to auction dollar funding directly to their domestic banking systems at a fixed spread over Overnight Indexed Swap (OIS) rates. Banks operating in jurisdictions with standing swap lines experience rapid normalization of synthetic dollar funding costs during stress events, whereas banks in non-swap jurisdictions remain highly vulnerable to rollover risk and are forced to cut cross-border lending, exporting financial distress back to their home economies.

## 3. The Systemic Liquidity Grid: Clearinghouse Procyclicality and Non-Bank Vulnerabilities

The rapid post-crisis expansion of non-bank financial institutions (NBFIs) has fundamentally altered the transmission of systemic liquidity shocks. Traditionally, liquidity monitoring focused primarily on the banking sector; however, modern economic intelligence must evaluate liquidity at a systemwide level, tracing how collateralized transactions and margin requirements link banks, NBFIs, and central clearinghouses.

### The Systemwide Liquidity Framework

To capture these dynamics, the IMF developed the Systemwide Liquidity (SWL) framework. Rather than treating sectors in isolation, the SWL framework uses highly granular balance sheet and asset encumbrance data to trace the continuous flow of liquidity and collateral among various economic agents.

A central focus of the SWL framework is the role of asset encumbrance. When an NBFI (such as a pension fund, insurance company, or hedge fund) enters into a repo transaction or posts collateral for a derivative position, those assets become encumbered and cannot be deployed to meet other liquidity obligations. If a correlated shock strikes the system, the SWL framework allows analysts to simulate how liquidity stress propagates across balance sheets, estimating each economic agent's contribution to systemic liquidity risk and mapping potential amplification mechanisms. This systemwide perspective is critical: during periods of stress, the quantitative dominance of private global liquidity over official safety nets means that localized liquidity shortfalls can quickly escalate into systemic insolvency.

### Clearinghouse Margin Dynamics as a Systemic Risk Amplifier

Central counterparties (CCPs) were widely mandated after the 2008 financial crisis to mitigate counterparty credit risk by stepping between bilateral transactions. While CCPs have successfully reduced contagion from counterparty defaults, they have endogenously concentrated and amplified systemic liquidity risk.

CCPs manage default risk by requiring clearing members to post two distinct types of margin:

* **Initial Margin (IM):** Collateral collected upfront when a position is opened to cover potential future exposure over a specified liquidation horizon. IM requirements are derived from risk models, such as Value-at-Risk (VaR) or Standard Portfolio Analysis of Risk (SPAN), which are sensitive to historical volatility.
* **Variation Margin (VM):** Settle-to-market or mark-to-market payments collected daily (or intraday) to cover actual realized price movements.

Because margin requirements are directly linked to market volatility, they are inherently procyclical. When volatility spikes, CCP models automatically trigger rapid, non-linear increases in both initial margin requirements and intraday variation margin calls. During the extreme volatility of early 2020, daily variation margin calls increased by over 115 billion dollars in aggregate, while initial margin requirements surged by 300 billion dollars.

This procyclicality is further amplified by specific operational and behavioral frictions:

* **Asymmetric Intraday Settlements:** In highly volatile markets, CCPs frequently issue large intraday variation margin calls to clearing members holding losing positions. However, the corresponding variation margin payouts to clearing members with profitable positions are often held by the CCP overnight and only distributed the following morning. This asymmetrical process temporarily traps massive volumes of high-quality liquid assets (HQLA) within the clearinghouse precisely when systemic liquidity is most needed.
* **Bank Liquidity Hoarding:** Clearing members (primarily global dealer banks) are obligated to meet these margin demands on behalf of their clients. Faced with large, unpredictable margin calls across multiple CCPs simultaneously, banks hoard cash and refuse to lend in the interbank market, causing interbank liquidity to dry up.
* **Systemic Feedback Loops:** When NBFIs cannot meet sudden margin calls with cash, they are forced to engage in fire sales of their most liquid assets (such as sovereign bonds), which depresses asset prices, drives up volatility, and triggers further margin hikes across the CCP network.

This dynamic was illustrated in the Nordic power market, where extreme volatility in the spread between Nordic and German power prices generated massive margin calls that overtaxed the liquidity resources of clearing members, demonstrating how localized clearinghouse liquidity demands can rapidly threaten systemic stability.

In response to these risks, regulatory frameworks have evolved toward enhancing margin transparency. For example, the European Union's EMIR 3.0 amendments mandate that CCPs and clearing members provide highly predictable, transparent margin-calculation models to prevent unexpected liquidity shocks and reduce procyclical pressures during periods of market stress.

## 4. The Credit Impulse Engine and Bank Intermediation Signals

Understanding the trajectory of the real economy requires distinguishing between the stock of credit, the flow of credit, and the credit impulse. While traditional economic analysis focuses on credit growth (the change in the stock), aggregate demand is driven by the flow of new credit.

### The Credit Impulse Framework

The concept of the **credit impulse**, pioneered by Michael Biggs and colleagues (Biggs, Mayer, & Pick, 2009), is defined as the change in new credit issued as a percentage of Gross Domestic Product (GDP). To formalize this relationship, let `C_t` represent the total stock of credit outstanding at time `t`. The flow of credit in a given period is the first difference of the stock:

```text
F_t = C_t - C_{t-1} = Delta C_t
```

The credit impulse is the change in the flow of credit, normalized by nominal GDP (`Y_t`):

```text
Credit Impulse_t = Delta F_t / Y_t = Delta^2 C_t / Y_t
```

The credit impulse is a highly predictive leading indicator for real economic growth and asset price dynamics because private investment and consumption are driven by spending decisions, which are funded by new borrowing.

If credit growth is positive but slowing down, the stock of credit is rising, but the flow of credit is contracting. Under this scenario, the credit impulse is negative, signaling a forthcoming drag on aggregate demand and economic growth. This framework explains why economic recoveries can occur even during a deleveraging process: if the pace of deleveraging slows (i.e., the negative flow of credit becomes less negative), the credit impulse turns positive, providing a substantial boost to demand.

### Tactical Asset Allocation and the Credit Impulse

The credit impulse acts as a primary cyclical driver for credit-sensitive asset classes. During positive credit impulse regimes, cyclical assets, small-cap equities, commodities, and emerging market assets tend to outperform. Conversely, a falling credit impulse signals defensive positioning.

| Macro-Policy Regime | Credit Impulse Signal | Tactical Allocation (Equities) | Fixed Income & Duration Strategy | Foreign Exchange (FX) Stance |
| :---- | :---- | :---- | :---- | :---- |
| **Monetary Easing** | **Rising Impulse** | Overweight cyclical sectors, growth stocks, and long-duration equities | Underweight duration; yields tend to rise alongside growth expectations | Short USD; long emerging market and cyclical currency crosses |
| **Monetary Easing** | **Falling Impulse** | Overweight defensive sectors (utilities, consumer staples, healthcare) | Overweight duration; expect falling yields and flight-to-safety | Long USD; expect defensive dollar strength and synthetic USD squeeze |
| **Monetary Tightening** | **Rising Impulse** | Maintain equity exposure, but begin rotating to high-quality, cash-rich firms | Gradual accumulation of duration as bond yields climb | Neutral FX bias; competing policy and credit impulses |
| **Monetary Tightening** | **Falling Impulse** | Maximum underweight risk assets; seek capital preservation in cash | Overweight long-duration sovereign bonds; rate cuts are imminent | Strong long USD bias; expect acute global dollar cash scramble |

### Isolating Bank Expectations: The SLOOS and E-CSI Frameworks

To anticipate shifts in the credit impulse, policymakers monitor bank lending behavior via the Federal Reserve’s Senior Loan Officer Opinion Survey (SLOOS). The SLOOS measures the "net percentage" of banks tightening lending standards (the percentage of banks tightening minus the percentage easing) and the net percentage of banks reporting stronger loan demand.

A persistent tightening of bank lending standards, particularly for Commercial and Industrial (C&I) loans, is a highly reliable leading indicator of credit contraction, business investment declines, and impending economic downturns. For instance, survey responses from the first quarter of 2026 revealed a modest net tightening of standards for C&I loans alongside basically unchanged borrower demand, reflecting a cautious risk stance among lending institutions.

However, standard SLOOS analysis cannot easily separate whether bank tightening is a passive response to worsening macroeconomic conditions or an active, independent credit supply shock. To solve this, researchers developed the **Expected Credit Supply Index (E-CSI)**. The E-CSI utilizes bank-specific responses to the SLOOS annual outlook questions (which query bank expectations for the upcoming year under the assumption that the economy evolves in line with consensus forecasts).

By regressing these outlook responses against publicly available macroeconomic forecasts, realized macro-financial conditions, and observable bank balance sheet characteristics, the E-CSI isolates the residual expectation shocks. These residual shocks reflect idiosyncratic belief changes, shifts in bank risk strategy, and expected regulatory changes that are orthogonal to the macroeconomy. Empirical testing demonstrates that while both the raw SLOOS outlook and the isolated E-CSI predict subsequent lending standards, the predictive power of the E-CSI is highly persistent, making it an indispensable tool for identifying independent credit supply contractions.

## 5. Sovereign Term Structures and Inflation-Liquidity Decomposition

Sovereign bond yields are a primary transmission channel of monetary policy and a key indicator of macroeconomic risk. However, raw yields confound two distinct economic forces: expectations of future monetary policy and the term premium. Isolating these components is essential for interpreting bond market signals.

### The Adrian, Crump, and Moench (ACM) Model

Traditional affine term structure models require complex non-linear optimization to estimate the latent factors and risk prices. This process is highly sensitive to initial conditions, prone to converging on local minima, and computationally infeasible when dealing with many pricing factors.

To overcome these limitations, Tobias Adrian, Richard Crump, and Emanuel Moench (ACM) proposed an alternative estimation methodology based on sequential linear regressions. The ACM model fits yield curves precisely, delivering consistent estimates without requiring numerical optimization.

The ACM model assumes that a `K x 1` vector of pricing factors `X_t` (typically derived from the principal components of the yield curve) evolves under the physical probability measure `P` according to a first-order Vector Autoregression (VAR):

```text
X_{t+1} - mu_X = Phi * (X_t - mu_X) + v_{t+1}
```

where `v_{t+1} ~ N(0, Sigma)` is the vector of pricing factor innovations. The stochastic discount factor `M_{t+1}` that prices all assets in the economy is defined as:

```text
M_{t+1} = exp( -r_t - 0.5 * lambda_t' * lambda_t - lambda_t' * Sigma^(-1/2) * v_{t+1} )
```

where `r_t = delta_0 + delta_1' * X_t` is the risk-free short rate, and `lambda_t` represents the time-varying, affine market prices of risk:

```text
lambda_t = Sigma^(-1/2) * (lambda_0 + lambda_1 * X_t)
```

The ACM model estimates these parameters in three highly efficient linear regression steps:

1. **First Step:** Estimate the VAR parameters (`Phi`, `mu_X`) of the pricing factors via Ordinary Least Squares (OLS) to obtain the factor innovations `v_hat_{t+1}` and residual covariance matrix `Sigma_hat`.
2. **Second Step:** Regress the historical monthly excess returns of sovereign bonds of various maturities on lagged factors `X_{t-1}` and the estimated innovations `v_hat_t`. This provides estimated factor risk exposures ("betas") for each maturity.
3. **Third Step:** Perform a cross-sectional regression of the excess return coefficients onto the estimated betas to solve for the market price of risk parameters (`lambda_0`, `lambda_1`).

Once these parameters are estimated, the observed yield of a bond with maturity `n` (denoted as `y_t^(n)`) can be decomposed into two distinct components:

```text
y_t^(n) = (1 / n) * sum_{i=0..n-1} E_t[r_{t+i}] + TP_t^(n)
```

The first term is the **risk-neutral expected yield**, which represents the average short-term policy rate expected to prevail over the life of the bond. The second term is the **term premium** (`TP_t^(n)`), which represents the additional compensation required by investors to bear interest rate and macroeconomic risks.

```text
                          [Observed Sovereign Yield y_t^(n)]
                                          |
                     +--------------------+--------------------+
                     |                                         |
                     v                                         v
      [Risk-Neutral Expected Yield]                    [Term Premium TP_t^(n)]
      - Policy rate expectations                       - Interest rate volatility risk
      - Macroeconomic forecasts                        - Duration & liquidity risk
      - Expected inflation path                        - Inflation risk premium
```

### Decomposing Real vs. Nominal Yields and Inflation Expectations

The ACM framework can be extended to model nominal and real yield curves (derived from Inflation-Indexed TIPS) simultaneously. By doing so, the nominal yield can be decomposed into its constituent elements:

```text
Nominal Yield = Expected Real Rate + Real Term Premium + Expected Inflation + Inflation Risk Premium + Liquidity Premium
```

This granular decomposition is highly valuable for evaluating the transmission of monetary policy and structural transitions:

* **Interpreting Policy Shifts:** During conventional monetary tightening cycles, a rise in nominal long-term yields can be driven by a rising expected path of future policy rates or a widening term premium. The ACM decomposition allows analysts to distinguish between these cases. Conversely, when long-term yields fall despite rate hikes, the model can determine if this reflects falling policy expectations or a compressed term premium.
* **Decomposing Breakeven Inflation:** The breakeven inflation rate (the difference between nominal and real yields) is often used as a proxy for inflation expectations. However, ACM decomposition demonstrates that far-in-the-future forward breakevens are often driven primarily by variations in the inflation risk premium and the TIPS liquidity premium, rather than shifts in actual expected inflation.
* **Evaluating Unconventional Monetary Policy:** Applying the ACM framework to the Federal Reserve’s Large-Scale Asset Purchases (LSAPs) reveals that quantitative easing lowered nominal yields primarily by compressing real term premia (by absorbing duration and liquidity risk from the market), rather than shifting expectations of future short rates.
* **Macro Risk Sensitivity:** Correlating ACM term premia with macroeconomic indicators shows that the inflation risk premium rises alongside forecaster disagreement regarding future inflation and surges during periods of elevated interest rate volatility.

### Money Market Transitions: LIBOR Cessation and Repo Market Dislocation

The plumbing of short-term interest rates provides critical real-time signals of systemic liquidity pressures. Historically, the **LIBOR-OIS spread** served as the primary barometer of banking sector credit and funding risk. Following the formal cessation of all USD LIBOR panels on June 30, 2023, the financial system transitioned to the Secured Overnight Financing Rate (SOFR) as the primary benchmark.

Unlike LIBOR, which was an unsecured rate capturing bank credit risk, SOFR is a secured rate reflecting transactions in the Treasury repurchase agreement (repo) market. Interpreting short-term rate spreads now requires separating secured repo dynamics (SOFR-OIS) from unsecured overnight funding (EFFR-OIS).

Furthermore, structural imbalances can cause secured rates to dislocate from central bank policy targets. In the euro area, massive excess liquidity coupled with a severe shortage of high-quality collateral (such as scarce German and French government bonds) drove repo rates significantly below the ECB's deposit facility rate (DFR). This collateral scarcity prevented an orderly pass-through of policy rate hikes to secured markets, resulting in a widened €STR-DFR spread and negative short-term EURIBOR-OIS spreads, demonstrating how collateral bottlenecks can distort the transmission of monetary policy.

## 6. Private Credit and Shadow Intermediation: The Mechanics of Opaque Failures

The rapid post-crisis expansion of the private credit market has created a major shadow banking sector that operates outside public disclosure standards. Private credit primarily comprises **Direct Lending**—bespoke senior secured corporate loans made directly to middle-market firms—and **Asset-Based Finance (ABF)**—non-corporate debt backed by physical or financial assets such as auto loans, aircraft leases, or consumer receivables. While private credit offers attractive yields and low volatility, its opaque nature poses unique systemic risks that require specialized forensic diagnostic tools.

### The Valuation Lag and Mark-to-Model Smoothing

Unlike public debt markets where yields and prices are continuously updated via exchange trading, private credit assets are highly illiquid and are not publicly traded. Consequently, their valuations are "mark-to-model," derived from internal DCF calculations, historical assumptions, and manager-disclosed inputs.

This creates a substantial **valuation lag**. During periods of rising interest rates or deteriorating macroeconomic conditions, the true economic value of these loans falls. However, private credit managers frequently fail to adjust their asset valuations in a timely manner, resulting in artificially smoothed valuations that do not reflect actual credit quality or market realities.

This valuation lag is driven by structural incentives:

1. **Asset Management Fees:** Managers charge fees based on the net asset value (NAV) of the fund. Writing down the face value of a loan directly reduces management fees and reported performance metrics.
2. **Retail Access and Capital Flows:** The growth of retail-oriented, semi-liquid vehicles (such as Business Development Companies, or BDCs) makes managers highly sensitive to performance marks. A significant write-down could trigger retail panic, leading to massive redemption demands.

### Liquidity Mismatches and Gating Dynamics

The rapid expansion of semi-liquid credit funds and BDCs has introduced a structural liquidity mismatch into the private credit market. These funds allow retail and high-net-worth investors to request periodic redemptions (for instance, quarterly up to 5% of NAV). However, the underlying assets—highly bespoke, illiquid corporate loans—cannot be quickly liquidated to meet these cash requirements.

If redemption requests exceed the fund’s cash buffers during a market downturn, managers are forced to apply **gates** to limit withdrawals, preserving asset values but locking up investor capital.

This gating dynamic has major systemic implications:

* **Discount to Book Value:** When BDCs and semi-liquid vehicles apply gates or face mounting credit pressures, their publicly traded shares begin to trade at steep discounts to their reported book value. By February 24, 2026, BDCs were trading near their largest discounts to NAV since the post-COVID recovery, signaling that public markets had lost confidence in the accuracy of reported private credit marks.
* **The Rise of Payment-in-Kind (PIK) Debt:** Under macroeconomic stress, floating-rate private loans often overtax the debt service capacity of middle-market borrowers. Rather than defaulting, borrowers negotiate with managers to transition to **Payment-in-Kind (PIK)** agreements. Under PIK terms, the borrower pays interest not in cash, but by issuing additional debt. While this prevents immediate default and allows the manager to report continuous interest income, the share of PIK loans in BDC portfolios has risen toward post-COVID highs, signaling that corporate cash flows are deteriorating and underlying asset marks are increasingly fragile.


```text
             [Borrower Cash-Flow Strain Under Elevated Floating Rates]
                                        |
                    +-------------------+-------------------+
                    |                                       |
                    v                                       v
       [PIK Toggle / Amendment]                   [Explicit Payment Default]
    (Interest capitalized; paper               (Immediate write-down required)
        NAV remains inflated)
                    |
                    v
    [Valuation Lag / Opaque Portfolios] <--- (SEC Valuation Scrutiny)
                    |
                    v
    [Public BDC Discount to NAV Widens; Semi-Liquid Redemption Pressure Rises]
                    |
                    v
        [Fund Gating Applied] ---> (Investors liquidate liquid public assets first)
                    |
                    v
       [Delayed Loss Recognition & Cross-Market Liquidity Spillover]
```

To counter these valuation and transparency gaps, the SEC has intensified its scrutiny of private credit valuation methodologies, highlighting potential conflicts of interest, overreliance on internal marks, and the failure to adjust valuations in distressed, underperforming, or covenant-breaching scenarios.

### Cash Flow Testing and Forensic Due Diligence Protocols

To evaluate private credit risk independently of reported marks, analysts deploy granular cash flow testing and forensic due diligence protocols. Rather than relying on reported earnings or borrower-provided covenants, these protocols focus directly on cash behavior and structural control:

* **Cash Flow Generation vs. Reported Earnings:** Tracking actual cash generation relative to reported EBITDA is critical, as accounting adjustments and add-backs often inflate paper earnings.
* **Payment Waterfalls and Debt Priority:** Forensic analysis maps the exact priority of cash distributions, ensuring that cash is not leaked to junior equity holders or parent companies before servicing senior debt.
* **Treasury Structures and Account Control:** Verifying that lenders maintain direct legal control over the borrower’s cash collection accounts (via block-box or lockbox arrangements) prevents unauthorized cash diversion.
* **Intercompany Transactions and Cash Leakage:** Analyzing transactions between the borrower and its affiliates ensures that cash is not being transferred out of the lender’s collateral package to unconstrained entities.

By implementing these forensic procedures, institutional investors can identify early stress signals—such as changing payment patterns or reporting delays—well before they are captured by reported valuations or formal defaults.

## 7. Integrated Macro Diagnostics: Labor, Fiscal Stress, and Narrative Liquidity

A dynamic macro-diagnostic framework must connect financial pricing and credit signals to real economy fundamentals: labor market dynamics, fiscal constraints, and the institutional setting. In accordance with the inherited foundations, these elements represent the real and institutional constraints through which monetary ontology and liquidity physics operate.

### Labor Market Diagnostics and Worker Bargaining Power

The labor market is a primary transmission channel of the business cycle, with worker bargaining power acting as a key structural pivot. During periods of economic expansion, low unemployment and tight labor markets strengthen workers' bargaining power, putting upward pressure on real wages. This structural shift can lead to a higher labor share of income and influence the central bank's reaction function, potentially shifting the economy into a higher-inflation regime.

Conversely, during economic downturns, rising unemployment deteriorates worker bargaining power, compressing wage growth. In this regime, the sovereign's fiscal architecture relies heavily on **automatic stabilizers**—such as unemployment benefits and targeted social transfers. These stabilizers adjust automatically without the need for ad hoc legislative intervention, acting as a critical macroeconomic shock absorber:

* **Velocity of Money Floor:** By providing immediate income support to displaced workers (who have a high marginal propensity to consume), automatic stabilizers maintain a floor under the transaction velocity of money and aggregate consumption.
* **Countercyclical Deficits:** As tax revenues decline and social spending automatically rises, the fiscal deficit widens countercyclically. This expansion of public balance sheets counterbalances the contraction of private balance sheets, absorbing systemic credit contraction but increasing the sovereign’s borrowing requirements.

### Fiscal Stress, Debt Sustainability, and Balance of Payments Constraints

Evaluating sovereign risk requires dynamic **Debt Sustainability Analyses (DSAs)**. A sovereign's debt trajectory is determined by the relationship between its real economic growth rate (g), its real borrowing cost (r), and its primary fiscal balance (pb). If the real interest rate exceeds the real growth rate (r > g), the debt-to-GDP ratio will grow exponentially unless the sovereign generates a primary surplus. Furthermore, the composition of sovereign debt—specifically its maturity profile and currency denomination—is a critical determinant of rollover risk, particularly during periods of global dollar scarcity.

Traditional macroeconomic diagnostics often relied on the "crowding out" theory, which posits that government borrowing raises interest rates and reduces private investment, assuming a static pool of loanable funds. However, empirical evidence has largely discredited this static assumption:

* **Multipliers and Secular Decline:** The persistent secular decline in global interest rates alongside massive public debt expansion indicates that savings and credit are elastic.
* **Investment Returns:** When public spending generates high output multipliers or long-term returns on public investment, it expands the economy's productive capacity, crowding *in* private investment and improving long-term debt sustainability.

For emerging market and developing economies (EMDEs), fiscal stress is frequently compounded by **Balance of Payments (BoP) constraints**. If a country runs persistent structural deficits, it relies on foreign capital inflows to balance its accounts. If its currency becomes overpriced—measured by a persistent real effective exchange rate (REER) overvaluation—exports lose competitiveness, trade deficits widen, and foreign currency reserves decline. This REER misalignment increases the risk of a balance of payments crisis, currency overshooting, and capital flight, illustrating how structural real imbalances can trigger sudden, non-linear capital account crises.

### Institutional Behavior and Narrative Liquidity

Finally, macro-financial signals must be interpreted within their institutional and narrative contexts. Market expectations are shaped by the central bank's mandate:

* **Dual Mandate:** Central banks tasked with balancing price stability and full employment (such as the Federal Reserve) exhibit more countercyclical flexibility, often tolerating temporary inflation overshoots to support labor market recovery.
* **Hierarchical Mandate:** Central banks with a strict, hierarchical prioritization of price stability (such as the ECB) exhibit less cyclically sensitive behavior, reacting aggressively to wage growth even during periods of real economic weakness.

This institutional stance dictates the formation of **narrative liquidity**. Market participants coordinate their actions around dominant macroeconomic narratives, which act as liquidity coordinates. If the central bank maintains high credibility, a narrative of "temporary inflation" can anchor inflation expectations and suppress term premia, even during periods of supply disruptions. However, if the institutional reaction function is perceived as slow or politically constrained, narrative liquidity can shift rapidly. This shift can lead to a sudden de-anchoring of expectations, a sharp rise in ACM inflation risk premia, and a sudden capital reallocation away from domestic assets.

## 8. Operating the Diagnostic Matrix: A Synthesis for Portfolio and Policy Management

To convert these diverse price and quantity signals into a cohesive economic intelligence framework, analysts utilize an integrated diagnostic matrix. By tracking these metrics simultaneously, economic intelligence systems can map the progressive transition of the macroeconomy from a stable, unconstrained regime into an unstable, financially constrained state.

| Signal Category | Primary Operational Metric | Theoretical Anchor | Transition Boundary / Alarm Threshold | Systemic Implications & Spillover Channels |
| :---- | :---- | :---- | :---- | :---- |
| **Systemic Regime** | Smoothed State Probability `P(S_t = 1 given X_t)` | Regime-Switching DFM with EM estimation | Probability threshold exceeding `0.5` | Endogenous shift from cyclical expansion to contraction; real output drag |
| **Financial Constraints** | Intermediary Leverage and Asset Valuations | Endogenous Regime-Switching SVAR | Financial leverage exceeding 90th historical percentile | Transition to constrained regime; non-linear amplification of financial shocks |
| **Global Liquidity** | Credit to Non-Bank Borrowers Outside Currency Area | BIS Global Liquidity Indicators (GLIs) | Year-on-year contraction of offshore USD credit | Contractionary global financial conditions; EME balance sheet stress |
| **Funding Friction** | Cross-Currency Basis (`x_t`) | Covered Interest Rate Parity (CIP) Deviation | Basis swap widening past `-50 bps` (EUR) or `-100 bps` (JPY) | Offshore dollar funding squeeze; non-US bank balance sheet contraction |
| **Collateral Flow** | Systemic Asset Encumbrance Ratio | IMF Systemwide Liquidity (SWL) Framework | Sudden spike in encumbered assets relative to liquid buffers | Latent systemic vulnerability to collateral run and inter-institutional stress |
| **Clearing Margin** | Daily/Intraday Margin Requirement | CCP Volatility SPAN/VaR Models | Margin hikes exceeding 50% in a 5-day window | Trapped intraday VM liquidity; bank cash hoarding; fire sales |
| **Credit Impulse** | Change in New Credit as % of GDP | Credit Impulse (`Delta^2 C_t / Y_t`) | Credit Impulse turning negative (`Delta^2 C_t / Y_t < 0`) | Drag on aggregate demand; underperformance of credit-sensitive assets |
| **Credit Supply** | Expected Credit Supply Index (E-CSI) | SLOOS Expectation Filtering | Index contraction exceeding 1.5 standard deviations | Independent credit supply contraction; persistent tightening of bank standards |
| **Term Structure** | Nominal/Real Term Premia (`TP_t^(n)`) | Adrian-Crump-Moench (ACM) Model | Sharp, abrupt compression or spike in term premium | Re-pricing of duration risk, inflation risk, and TIPS liquidity premium |
| **Shadow Banking** | BDC Share Discount and PIK Ratio | Private Credit Mark-to-Model Analysis | BDC share discount to NAV > 15% and PIK ratio > 10% | Implied deterioration of corporate earnings; fund gating; retail run risk |

### Operational Guidance for Policymakers

* **Transition to State-Dependent Policy Rules:** Central banks should embed endogenous regime-switching models into their policy design. Rather than relying on linear Taylor rules, monetary policy should adjust its stance based on whether the financial sector is in an unconstrained or constrained regime, actively deploying countercyclical capital buffers and liquidity swap lines before transition thresholds are crossed.
* **Coordinate Macroprudential and Monetary Tools:** To counter procyclicality, policy must coordinate interest rate tools with macroprudential measures. For example, when global capital flows generate credit volatility, central banks should implement targeted credit caps and foreign exchange stabilization measures to align credit growth with real economic fundamentals.
* **Mitigate Clearinghouse Liquidity Squeezes:** Regulators should reform central clearing operations to prevent margin calls from triggering systemic cash squeezes. This includes enforcing EMIR 3.0-style transparency mandates to enhance margin predictability, restricting the use of asymmetric overnight VM trapping, and establishing standing liquidity facilities for critical clearing members during high-volatility episodes.
* **Implement Sovereign Debt Composition Safeguards:** Emerging market sovereigns must structure their liability portfolios to minimize balance of payments vulnerabilities. This involves reducing reliance on short-term, foreign currency-denominated debt, maintaining adequate foreign exchange reserves to cover short-term external liabilities, and utilizing automatic stabilizers to provide a countercyclical floor during downturns without triggering explosive debt dynamics.

### Operational Guidance for Macro Portfolio Managers

* **Implement a Regime-Aware Asset Allocation Framework:** Portfolio managers should dynamically adjust asset exposure based on the alignment of monetary policy and the credit impulse. By rotating out of cyclical, long-duration equities and into defensive sectors when the credit impulse turns negative, portfolios can mitigate drawdowns during credit contractions.
* **Monitor the Cross-Currency Basis as a Volatility Hedge:** Global asset allocators should treat the USD cross-currency basis as a primary early warning indicator of global funding stress. A widening basis indicates a rising premium for synthetic dollars, signaling a defensive shift toward US dollar cash, short-duration Treasuries, and high-quality liquid assets.
* **Deconstruct Yield Signals to Manage Duration Risk:** Fixed income managers should systematically decompose nominal yields using the ACM model. This decomposition allows managers to distinguish between shifts in policy rate expectations and changes in risk-neutral term premia, optimizing duration positioning around central bank policy cycles and volatility spikes.
* **Conduct Independent Audits of Private Credit Allocations:** Given the opacity of shadow banking and the inherent valuation lag in private credit, institutional allocators should implement rigorous forensic auditing protocols. By analyzing underlying payment waterfalls, EBITDA-to-cash conversions, and the rising share of PIK debt, allocators can identify credit deterioration and cash flow leakage well before they are reflected in official NAV valuations or fund gating announcements.

## Applied Handoff to Report M: Institutional Macro Strategy, Adaptive Positioning, and Strategic Coordination

The ten diagnostic signal families established in this report—spanning RS-DFM turning-point probabilities, RS-SVAR financial-constraint states, BIS global liquidity, CIP cross-currency basis spreads, IMF systemwide encumbrance, CCP margin velocity, credit impulse, SLOOS/E-CSI credit supply, ACM term-structure decompositions, and private-credit PIK/NAV discounts—supply the live trigger architecture for **[Report M](./m-institutional-macro-strategy-adaptive-positioning-and-strategic-coordination.md): Institutional Macro Strategy, Adaptive Positioning, and Strategic Coordination**. [Report M](./m-institutional-macro-strategy-adaptive-positioning-and-strategic-coordination.md) converts these verified early-warning thresholds into pre-authorized treasury buffers, portfolio rotations, supply-chain hedges, and cross-functional governance mandates before adverse regimes eliminate institutional optionality.

## Canon Operational Artifact: Macro Regime-Detection & Signal Diagnostic Packet (`L-DIA`)

| Field | Operational Specification |
| :---- | :---- |
| **Canon Artifact ID** | `L-DIA` |
| **Activation Tier** | Tier 3 (Crisis, Diagnostic & Execution Gate) |
| **Trigger Conditions** | Real-time turning-point detection, distinguishing supply vs. demand credit tightening, interpreting bond yields (rate path vs. term premium), offshore USD swap-basis warning checks, CCP intraday margin stress, private-credit mark-to-model lag diagnostics, or setting quantitative Early Warning Indicator thresholds. |
| **Required Inputs** | RS-DFM smoothed state probability, RS-SVAR leverage/constraint percentile, BIS GLI growth, cross-currency basis (`x_t`), SWL encumbrance, CCP margin velocity, credit impulse (`Delta^2 C_t / Y_t`), SLOOS/E-CSI, ACM term-premium decomposition, and BDC NAV discount / PIK ratio. |
| **Core Diagnostic Procedure** | (1) Anchor raw signals to the active macro regime before assigning directional meaning; (2) verify quantitative identities (CIP `x_t`, credit impulse, ACM decomposition); (3) test which of the 10 Diagnostic Matrix alarm boundaries have tripped or are approaching threshold; (4) route tripped alarms into [Report M](./m-institutional-macro-strategy-adaptive-positioning-and-strategic-coordination.md)'s pre-authorized execution triggers. |
| **Required Output Contract** | Regime-contextualized signal packet across active diagnostic families, tripped alarm boundaries, false-positive/lag warnings (such as private-credit mark lag), and direct execution-trigger handoff to `M-STR`. |

## Primary Anchor Bibliography

- Abrahams, M., Adrian, T., Crump, R. K., Moench, E., & Yu, R. (2016). "Decomposing Real and Nominal Yield Curves." *Journal of Monetary Economics*, 84, 182–200.
- Adrian, T., Crump, R. K., & Moench, E. (2013). "Pricing the Term Structure with Linear Regressions." *Journal of Financial Economics*, 110(1), 110–138.
- Akbal, O. F. (2024). "Regime-Switching Factor Models and Nowcasting with Big Data." *IMF Working Paper*, No. WP/24/190.
- Bank for International Settlements. (2025). *BIS Global Liquidity Indicators*. Bank for International Settlements.
- Baylor, S., Keane, J., Morgan, L., & Zlate, A. (2026). "Measuring Shocks to Banks' Expectations for Lending Standards Using the Senior Loan Officer Opinion Survey." *FEDS Notes*, Board of Governors of the Federal Reserve System, February 23, 2026.
- Biggs, M., Mayer, T., & Pick, A. (2009). "Credit and Economic Recovery." *De Nederlandsche Bank Working Paper*, No. 218.
- Borio, C., McCauley, R. N., & McGuire, P. (2022). "Dollar Debt in FX Swaps and Forwards: Huge, Missing and Growing." *BIS Quarterly Review*, December 2022, 67–73.
- Brunnermeier, M. K., & Sannikov, Y. (2014). "A Macroeconomic Model with a Financial Sector." *American Economic Review*, 104(2), 379–421.
- Ding, X., Laliotis, D., & Toffano, P. (2024). "A Framework for Systemwide Liquidity Analysis." *IMF Working Paper*, No. WP/24/104.
- Du, W., Tepper, A., & Verdelhan, A. (2018). "Deviations from Covered Interest Rate Parity." *Journal of Finance*, 73(3), 915–957.
- Federal Reserve Board. (2026). *Senior Loan Officer Opinion Survey on Bank Lending Practices*. Board of Governors of the Federal Reserve System.
- Hubrich, K., & Waggoner, D. (2022). "The Transmission of Financial Shocks and Leverage of Financial Institutions: An Endogenous Regime Switching Framework." *Finance and Economics Discussion Series*, No. 2022-034, Board of Governors of the Federal Reserve System.
- Kiyotaki, N., & Moore, J. (1997). "Credit Cycles." *Journal of Political Economy*, 105(2), 211–248.

## Welcome to the MATLAB-Challenge-Synergy wiki! 

The aim of this notebook is to provide a holistic picture about the functionalities of the application and our approach used to develop the metrics and
visuals. The goal of the dashboard is to enable the options market making desk to effectively and intuitively visualize performance and risk management metrics, which helps decisionmakers focus on what is important and contributes to quick and precise actions.


### The preview of the application

We created two distinct panels on the main tab of the application, one of them illustrates the performance management indicators and the other one the risk management indicators. The other tabs contain the tables with the input data of the diagrams.

![Risk Dashboard Example](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/synergy.png)

### Performance Management Indicators

* Weekly Profit Volume

Calculated from the percentual gains/losses on the base currency pair and transactional volume. Real-world option profits will be proportional with these values. The goal of the options desk is to hedge against currency risk, while trying to stay profitable.

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/Weekly_Profit.png)

* Ratio of profitable trades

Based on the underlying currency pair’s performance, this metric the percentage of trading days ended with profits. Also an important control key to help keep track of operational strategy. Can be best analysed together with Delta values. 

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/Ratioofprofitabletrades.png)

* Profit margin

Equals (total gross profit volume-opex)/total trading volume for the analysed period. Will generally be a very low value for options trading. It shows how much profit is made relative to the amount used to make make these profits. It is a good indicator for efficiency.

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/Profitmargin.png)

* Return on investment

Equals total net profit/investment for the particular option, then aggregated. Will result in slightly higher values than PM. It is generally accepted to have 2% as an inflection point between destructive and constructive investments. In our case it will usually be destructive from investment perspective.

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/ROI.png)

### Risk Management Indicators

* Value at risk

Value at risk indicates the possible losses the bank might incur at certain confidence levels. If VaR indicates high values than it is a warning sign for investors and leadership as well. No high risk trades should be made.

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/VAR.png)

* CVaR

In addition to presenting the minimum potential losses, like the VaR does, CVaR is a more realistic measure of possible losses by including the average of these values. It is the best metric for realising how high the potential for losses can be. Investors should refrain fom trades showing very significant differences between VaR and CVaR.

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/CVAR.png)

* Daily limit breaches

Shows how many times VaR limits set by the desk were breached in one day. Only under special conditions a limit breach should be allowed. High values are very concerning. These limits are set for a reason and they have to be constantly controlled.

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/Dailylimitbreaches.png)

* Fair value of options

The fair value of an option is the open market price of the option when certain conditions are met. Since this describes best the generally acceptable market value of the options portfolio, it is a great metric for keeping track of the options desk’s performance. Changes can be telling as well.

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/Fairvalue.png)

* Notional principal of options 

Notional principal denotes the amount of the underlying currency pair of an options contract. It is a great metric to see the general size and volume of options trading, day on day changes can show the outlook of the desk, bullish, or bearish.

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/notional.png)

* LVaR 

LVaR is calculated as the sum of VaR and the cost of liquidity. Cost of liquidity is measured using a bid-ask spread. Since liquidity risk has to be controlled, high discrepancies between VaR and LVaR are very concerning. No liquidity should be sacrificed if not necessary. 

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/lvar.png)

* Delta

One of the most important metrics in options trading and hedging practices. Shows the price change of the option relative to the underlying currency pair. It is calculated with the Black-Scholes model. Shows the strategy of the desk overall: Are they buying costlier ITM options or cheaper, riskier OTM ones? At the level of an options portfolio the higher the delta the better (before hedging).

![Synergy](https://github.com/BarabasiTamas/MATLAB-Challange-Synergy/blob/main/Images/Delta.png)











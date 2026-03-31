# BTC_trading_model_1
Using the power of pruned exact linear time (PELT), GARCH and gradient boosting models in BTCUSD to generate alpha

The goal for today, March 31st 2026, is to create a system that perfoms the following:

  - Predicts BTC's daily volatility for n+1 days and places threshold boundaries which we'll work within.
  - If the placed becnhmark boundaries are not violated in that day, we find swing points in the same region, and detect live change of points
  - We then asses if these point were backed by other factors such as volume surge before the change or if the slope of the live order book favours the change of point.
  - We then assess if price is likely to run to the corresponding benchmark zone and then place an according trade.

Of course, to start we'll need to analyze whether the project is even worth considering. Therefore, I will perfom the following tests on our data:

  - First we need to test the prediction capability of our volatility models in order to understand the error we can withstand when making predictions
  - Secondly we need to understand how price plays out within this region. We need to check if a change of point is influencial to to our order side - measuring how many times a change of point is detected and what percentage of this actually ran to our thresholds. Of course, if price is mostly ranging within the boundaries the projects trading approach is invaluable
  - Thirdly we need to understand what factors influence outcomes like accuracy in volatility range detection, movement within the range, accuracy change of point detection and the factors that back a surge to one of the boundaries from the detected point.
  - After all is listed out, we can the go about to optimize the condidions for maximum prediction power and consequently profitability for our gradient boosting model

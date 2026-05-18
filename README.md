# EA-777
EA 777 , 1k to 15 Billion , in 16 months 

https://docs.google.com/document/d/1_cg0X1e6UjIHbqMTxPYSJmqxKbw6QwZvrw9XKKF7P2c/edit?usp=sharing 

#property copyright "God" 				
#property link "https://x.com/TsarHareKrishna" 
#property version "777.777" 
#property strict

//====================================================================
// ENUMS
//====================================================================
enum enumLotType{Fixed_Lots=0, Pct_of_Equity=2, Pct_of_Free_Margin=3};
enum TSLType{Defult_Trail=0, Scalp_Trail=1, Prevous_Candel=2, Fast_MA=3, Tenkansen=4};

//====================================================================
// INPUT SETTINGS - UPGRADED TO DOUBLE FOR 0.00000 PRECISION
//====================================================================
input string genius_group_1 = "GENERAL SETTINGS"; 
input int InpMagic = 777; 
input int Slippage = 1;

input string genius_group_2 = "TIME SETTINGS"; 
input int StartHour = 0; 
input int EndHour = 24; 
input int Secs = 60; 

input string genius_group_3 = "MONEY MANAGEMENT"; 
input enumLotType LotType = Fixed_Lots; 
input double FixedLot = 0.01; 
input double RiskPercent = 2.00; 

input string genius_group_4 = "TRADE SETTING IN RAW PRICE"; 
input double Delta = 0.00050;        // ORDER DISTANCE (Adjustable to 0.00001)
input double MaxDistance = 0.00700;  // THETA (Max order distance)
input double Stop = 0.01000;         // Stop Loss size
input double MaxTrailing = 0.00400;  // COS (Start of Trailing Stop)
input int MaxSpread = 7777;          // Max Spread Limit

input string genius_group_5 = "=== Trailing Stop Management ===";
input TSLType TrailType = Scalp_Trail; 

input string genius_group_6 = "=== If Trailing as Scalping Trailing ===";
input double TslTriggerPoints = 0.00015; // Raw price profit trigger
input double TslPoints = 0.00010;        // Trailing distance in price units

input string genius_group_7 = "=== If Trailing by Previous Candle ==="; 
input int PrvCandleN = 1; 

input string genius_group_8 = "=== If Trailing by Fast Moving Average ===";
input int FMAperiod = 5; 
input ENUM_MA_METHOD MA_Mode = MODE_EMA; 
input ENUM_APPLIED_PRICE MA_AppPrice = PRICE_MEDIAN; 

//====================================================================
// GLOBAL VARIABLES - RETAINING THE GREATNESS OF V1/V2
//====================================================================
int handleTrailMA, handleIchimoku; 
double DeltaX;
double MinOrderDistance = 0.00005; 
double MaxTrailingLimit = 0.00075; 
double OrderModificationFactor = 3.00000; 
int TickCounter = 0; 
double PriceToPipRatio = 0.00000;

double BaseTrailingStop = 0.00000; 
double TrailingStopBuffer = 0.00000; 
double TrailingStopIncrement = 0.00000; 
double TrailingStopThreshold = 0.00000; 
long AccountLeverageValue = 0;

double LotStepSize = 0.00000; 
double MaxLotSize = 0.00000; 
double MinLotSize = 0.00000; 
double MarginPerMinLot = 0.00000; 
double MinStopDistance = 0.00000;

int BrokerStopLevel = 0; 
double MinFreezeDistance = 0.00000; 
int BrokerFreezeLevel = 0; 
double CurrentSpread = 0.00000; 
double AverageSpread = 0.00000;

int EAModeFlag = 0; 
int SpreadArraySize = 0; 
int DefaultSpreadPeriod = 30; 
double MaxAllowedSpread = 0.00000; 
double CalculatedLotSize = 0.00000;
double CommissionPerPip = 0.00000; 
int SpreadMultiplier = 1; 
double AdjustedOrderDistance = 0.00000; 
double MinOrderModification = 0.00000; 
double TrailingStopActive = 0.00000;

double TrailingStopMax = 0.00000; 
double MaxOrderPlacementDistance = 0.00000; 
double OrderPlacementStep = 0.00000; 
double CalculatedStopLoss = 0.00000; 
bool AllowBuyOrders = false;
bool AllowSellOrders = false; 
bool SpreadAcceptable = false; 
int LastOrderTimerDiff = 0; 
int LastOrderTime = 0; 
int MinOrderInterval = 0;

double CurrentBuySL = 0.00000; 
string OrderCommentText = "God Tsar Hare Krishna I do fucking love yourself"; 
int LastBuyOrderTime = 0; 
bool TradeAllowed = false; 
double CurrentSellSL = 0.00000;

int LastSellOrderTime = 0; 
int OrderCheckFrequency = 1; // 1 = Every Tick Precision
int SpreadCalculationMethod = 1; 
bool EnableTrading = false; 
double SpreadHistoryArray[];

//====================================================================
// INIT - GUCCI TRIPLE CHECKED
//====================================================================
int OnInit() {
    ChartSetInteger(0, CHART_SHOW_GRID, false);
    
    DeltaX = Delta;
    if ((MinOrderDistance > Delta)) { DeltaX = (MinOrderDistance + 0.00001); } 
    if ((MaxTrailing > MaxTrailingLimit)) { MaxTrailingLimit = (MaxTrailing + 0.00001); } 
    if ((OrderModificationFactor < 1)) { OrderModificationFactor = 1; }

    TickCounter = 0;
    PriceToPipRatio = 0;
    AccountLeverageValue = AccountInfoInteger(ACCOUNT_LEVERAGE);

    LotStepSize = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_STEP);
    MaxLotSize = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MAX);
    MinLotSize = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MIN);
    MarginPerMinLot = MarketInfo(Symbol(), MODE_MARGININIT) * MinLotSize;

    BrokerStopLevel = (int)SymbolInfoInteger(_Symbol, SYMBOL_TRADE_STOPS_LEVEL);
    MinStopDistance = (BrokerStopLevel > 0) ? (BrokerStopLevel + 1) * _Point : _Point;

    BrokerFreezeLevel = (int)SymbolInfoInteger(_Symbol, SYMBOL_TRADE_FREEZE_LEVEL);
    MinFreezeDistance = (BrokerFreezeLevel > 0) ? (BrokerFreezeLevel + 1) * _Point : _Point;

    if (BrokerStopLevel > 0 || BrokerFreezeLevel > 0) {
        Comment("Triple Check It, Broker not suitable, the stoplevel is greater than zero.");
    }

    double myAsk = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
    double myBid = SymbolInfoDouble(_Symbol, SYMBOL_BID);
    CurrentSpread = NormalizeDouble(myAsk - myBid, _Digits);
    AverageSpread = CurrentSpread;

    SpreadArraySize = (EAModeFlag == 0) ? DefaultSpreadPeriod : 3;
    ArrayResize(SpreadHistoryArray, SpreadArraySize, 0);
    MaxAllowedSpread = NormalizeDouble((MaxSpread * _Point), _Digits);

    return(INIT_SUCCEEDED);
}

void OnDeinit(const int reason) { }

//====================================================================
// HELPER FUNCTIONS
//====================================================================
bool MyOrderDelete(int ticket) { return OrderDelete(ticket); }
bool MyOrderModify(int ticket, double price, double sl, double tp) { return OrderModify(ticket, price, sl, tp, 0); }
bool MyPositionModify(int ticket, double sl, double tp) { 
    if(OrderSelect(ticket, SELECT_BY_TICKET)) return OrderModify(ticket, OrderOpenPrice(), sl, tp, 0); 
    return false; 
}
bool MyOrderOpen(string symbol, int order_type, double volume, double price, double stoplimit, double sl, double tp, string comment) { 
    int ticket = OrderSend(symbol, order_type, volume, price, Slippage, sl, tp, comment, InpMagic, 0); 
    return ticket > 0; 
}

//====================================================================
// ON TICK - THE HEART
//====================================================================
void OnTick() {
    int PendingBuyCount = 0; int PendingSellCount = 0; 
    int OpenBuyCount = 0; int OpenSellCount = 0; 
    int TotalBuyCount = 0; int TotalSellCount = 0;
    
    double BuyOrdersPriceSum = 0; double BuyOrdersLotSum = 0;
    double SellOrdersPriceSum = 0; double SellOrdersLotSum = 0;
    double AverageBuyPrice = 0; double AverageSellPrice = 0;
    double LowestBuyPrice = 99999.99999; double HighestSellPrice = 0.00000;
    
    TickCounter++;

    // CALCULATE COMMISSION PER PIP RATIO
    if (PriceToPipRatio == 0){
        for(int i = OrdersHistoryTotal()-1; i >= 0; i--) {
            if(OrderSelect(i, SELECT_BY_POS, MODE_HISTORY)) {
                if(OrderSymbol() != _Symbol || OrderProfit() == 0) continue;
                double entryPrice = OrderOpenPrice();
                double exitPrice = OrderClosePrice();
                if(exitPrice != entryPrice) {
                    PriceToPipRatio = MathAbs(OrderProfit() / (exitPrice - entryPrice));
                    if(PriceToPipRatio != 0) CommissionPerPip = -OrderCommission() / PriceToPipRatio;
                    break;
                }
            }
        }
    }

    double myAsk = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
    double myBid = SymbolInfoDouble(_Symbol, SYMBOL_BID);
    int CurrentTime = (int)TimeCurrent();

    // SPREAD HISTORY ARRAY - 0.00001 PRECISION
    double newSpread = NormalizeDouble(myAsk - myBid, _Digits);
    ArrayCopy(SpreadHistoryArray, SpreadHistoryArray, 0, 1, SpreadArraySize-1);
    SpreadHistoryArray[SpreadArraySize-1] = newSpread;
    double sum = 0; for(int i = 0; i < SpreadArraySize; i++) sum += SpreadHistoryArray[i];
    CurrentSpread = sum / SpreadArraySize;

    // MATH FOR THE PURELY POSITIVE MOVE
    AverageSpread = MathMax(SpreadMultiplier * _Point, CurrentSpread + CommissionPerPip);
    AdjustedOrderDistance = MathMax(Delta, MinStopDistance); 
    MinOrderModification = MathMax(MinOrderDistance, MinFreezeDistance);
    
    TrailingStopActive = MaxTrailing; 
    TrailingStopMax = MaxTrailingLimit; 
    MaxOrderPlacementDistance = MaxDistance;
    OrderPlacementStep = MinOrderModification / OrderModificationFactor;
    if(OrderPlacementStep == 0) OrderPlacementStep = _Point;
    CalculatedStopLoss = MathMax(Stop, MinStopDistance);

    // POSITION SCANNER
    for(int i = OrdersTotal()-1; i >= 0; i--) {
        if(OrderSelect(i, SELECT_BY_POS, MODE_TRADES) && OrderSymbol() == _Symbol && OrderMagicNumber() == InpMagic){
            double price = OrderOpenPrice(); double lots = OrderLots(); double sl = OrderStopLoss();
            if(OrderType() == OP_BUY) {
                OpenBuyCount++; if(sl == 0 || (sl > 0 && sl < price)) TotalBuyCount++;
                CurrentBuySL = sl; BuyOrdersPriceSum += price * lots; BuyOrdersLotSum += lots;
                if(price < LowestBuyPrice) LowestBuyPrice = price;
            } else if(OrderType() == OP_SELL) {
                OpenSellCount++; if(sl == 0 || (sl > 0 && sl > price)) TotalSellCount++;
                CurrentSellSL = sl; SellOrdersPriceSum += price * lots; SellOrdersLotSum += lots;
                if(price > HighestSellPrice) HighestSellPrice = price;
            } else if(OrderType() == OP_BUYSTOP) { PendingBuyCount++; TotalBuyCount++; }
              else if(OrderType() == OP_SELLSTOP) { PendingSellCount++; TotalSellCount++; }
        }
    }

    if (BuyOrdersLotSum > 0) AverageBuyPrice = NormalizeDouble((BuyOrdersPriceSum / BuyOrdersLotSum), _Digits);
    if (SellOrdersLotSum > 0) AverageSellPrice = NormalizeDouble((SellOrdersPriceSum / SellOrdersLotSum), _Digits);

    // CALL TRAILING STOP
    TrailStop();

    int brokerHour = TimeHour(TimeCurrent());
    
    // PROCESS PENDING ORDERS MODIFICATIONS
    for(int i = OrdersTotal()-1; i >= 0; i--) {
        if(!OrderSelect(i, SELECT_BY_POS, MODE_TRADES) || OrderSymbol() != _Symbol || OrderMagicNumber() != InpMagic) continue;
        int ticket = OrderTicket(); int type = OrderType(); double openPrice = OrderOpenPrice(); double sl = OrderStopLoss(); double tp = OrderTakeProfit();

        if (type == OP_BUYSTOP) {
            bool allowTrade = (brokerHour >= StartHour && brokerHour <= EndHour);
            if(AverageSpread > MaxAllowedSpread || !allowTrade) { MyOrderDelete(ticket); continue; }
            
            bool needsModification = ((CurrentTime - LastBuyOrderTime) > Secs) || (TickCounter % OrderCheckFrequency == 0 && 
                                     ((OpenBuyCount < 1 && (openPrice - myAsk) < MinOrderModification) || 
                                      (openPrice - myAsk) < OrderPlacementStep || (openPrice - myAsk) > MaxOrderPlacementDistance));
            
            if(needsModification) {
                double distance = AdjustedOrderDistance; if(OpenBuyCount > 0) distance /= OrderModificationFactor;
                distance = MathMax(distance, MinStopDistance);
                double modPrice = NormalizeDouble(myAsk + distance, _Digits);
                double modSl = (OpenBuyCount > 0) ? CurrentBuySL : NormalizeDouble(modPrice - CalculatedStopLoss, _Digits);
                if((OpenBuyCount == 0 || modPrice > AverageBuyPrice) && modPrice != openPrice && (openPrice - myAsk) > MinFreezeDistance) {
                    MyOrderModify(ticket, modPrice, modSl, tp); LastBuyOrderTime = CurrentTime;
                }
            }
        } 
        else if (type == OP_SELLSTOP) {
            bool allowTrade = (brokerHour >= StartHour && brokerHour <= EndHour);
            if(AverageSpread > MaxAllowedSpread || !allowTrade) { MyOrderDelete(ticket); continue; }

            bool needsModification = ((CurrentTime - LastSellOrderTime) > Secs) || (TickCounter % OrderCheckFrequency == 0 && 
                                     ((OpenSellCount < 1 && (myBid - openPrice) < MinOrderModification) || 
                                      (myBid - openPrice) < OrderPlacementStep || (myBid - openPrice) > MaxOrderPlacementDistance));

            if(needsModification) {
                double distance = AdjustedOrderDistance; if(OpenSellCount > 0) distance /= OrderModificationFactor;
                distance = MathMax(distance, MinStopDistance);
                double modPrice = NormalizeDouble(myBid - distance, _Digits);
                double modSl = (OpenSellCount > 0) ? CurrentSellSL : NormalizeDouble(modPrice + CalculatedStopLoss, _Digits);
                if((OpenSellCount == 0 || modPrice < AverageSellPrice) && modPrice != openPrice && (myBid - openPrice) > MinFreezeDistance) {
                    MyOrderModify(ticket, modPrice, modSl, tp); LastSellOrderTime = CurrentTime;
                }
            }
        }
    }

    // OPEN NEW PENDING ORDERS
    bool spreadOK = (AverageSpread <= MaxAllowedSpread);
    bool timeOK = (brokerHour >= StartHour && brokerHour <= EndHour);

    if (spreadOK && timeOK && ((CurrentTime - LastOrderTime) > MinOrderInterval) && EAModeFlag == 0) {
        // BUY STOP ENTRY
        if (((OrderModificationFactor > 1 && TotalBuyCount < 1) || OpenBuyCount < 1) && PendingBuyCount < 1) {
            CalculatedLotSize = (LotType == Fixed_Lots) ? FixedLot : calcLots(CalculatedStopLoss);
            if(AccountFreeMarginCheck(Symbol(), OP_BUY, CalculatedLotSize) > 0) {
                double orderDist = MathMax(MathMax(AdjustedOrderDistance, MinFreezeDistance), MinStopDistance);
                double orderPrice = NormalizeDouble(myAsk + orderDist, _Digits);
                double orderSL = (OpenBuyCount > 0) ? CurrentBuySL : NormalizeDouble(orderPrice - CalculatedStopLoss, _Digits);
                if(MyOrderOpen(_Symbol, OP_BUYSTOP, CalculatedLotSize, orderPrice, 0.0, orderSL, 0, OrderCommentText)) {
                    LastBuyOrderTime = CurrentTime; LastOrderTime = CurrentTime;
                }
            }
        }
        // SELL STOP ENTRY
        if (((OrderModificationFactor > 1 && TotalSellCount < 1) || OpenSellCount < 1) && PendingSellCount < 1) {
            CalculatedLotSize = (LotType == Fixed_Lots) ? FixedLot : calcLots(CalculatedStopLoss);
            if(AccountFreeMarginCheck(Symbol(), OP_SELL, CalculatedLotSize) > 0) {
                double orderDist = MathMax(MathMax(AdjustedOrderDistance, MinFreezeDistance), MinStopDistance);
                double orderPrice = NormalizeDouble(myBid - orderDist, _Digits);
                double orderSL = (OpenSellCount > 0) ? CurrentSellSL : NormalizeDouble(orderPrice + CalculatedStopLoss, _Digits);
                if(MyOrderOpen(_Symbol, OP_SELLSTOP, CalculatedLotSize, orderPrice, 0.0, orderSL, 0, OrderCommentText)) {
                    LastSellOrderTime = CurrentTime; LastOrderTime = CurrentTime;
                }
            }
        }
    }
}

//====================================================================
// TRAILING STOP - 0.00001 FOLLOWER
//====================================================================
void TrailStop() {
    double ask = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
    double bid = SymbolInfoDouble(_Symbol, SYMBOL_BID);

    for(int i = OrdersTotal()-1; i >= 0; i--) {
        if(!OrderSelect(i, SELECT_BY_POS, MODE_TRADES) || OrderSymbol() != _Symbol || OrderMagicNumber() != InpMagic) continue;
        int ticket = OrderTicket(); int type = OrderType(); double open = OrderOpenPrice(); double sl = OrderStopLoss(); double tp = OrderTakeProfit();

        if(type == OP_BUY) {
            if(TrailType == 0) {
                double priceMove = MathMax(bid - open + CommissionPerPip, 0.0);
                double trailDist = CalculateTrailingStop(priceMove, MinStopDistance, TrailingStopActive, BaseTrailingStop, TrailingStopMax);
                double modSl = NormalizeDouble(bid - trailDist, _Digits);
                double trigger = open + CommissionPerPip + TrailingStopIncrement;
                if((bid - trigger) > trailDist && (sl == 0 || (bid - sl) > trailDist) && modSl != sl) MyPositionModify(ticket, modSl, tp);
            } else if(bid - open > TslTriggerPoints) {
                double new_sl = 0;
                switch(TrailType){
                    case 1: new_sl = bid - TslPoints; break;
                    case 2: new_sl = iLow(_Symbol, 0, PrvCandleN); break;
                    case 3: new_sl = iMA(_Symbol, 0, FMAperiod, 0, MA_Mode, MA_AppPrice, 0); break;
                    case 4: new_sl = iIchimoku(_Symbol, 0, 9, 26, 52, MODE_TENKANSEN, 0); break;
                }
                if(new_sl > sl && new_sl != 0 && new_sl > open && new_sl < bid) MyPositionModify(ticket, NormalizeDouble(new_sl, _Digits), tp);
            }
        } 
        else if(type == OP_SELL) {
            if(TrailType == 0) {
                double priceMove = MathMax(open - ask - CommissionPerPip, 0.0);
                double trailDist = CalculateTrailingStop(priceMove, MinStopDistance, TrailingStopActive, BaseTrailingStop, TrailingStopMax);
                double modSl = NormalizeDouble(ask + trailDist, _Digits);
                double trigger = open - CommissionPerPip - TrailingStopIncrement;
                if((trigger - ask) > trailDist && (sl == 0 || (sl - ask) > trailDist) && modSl != sl) MyPositionModify(ticket, modSl, tp);
            } else if(open - ask > TslTriggerPoints) {
                double new_sl = 0;
                switch(TrailType){
                    case 1: new_sl = ask + TslPoints; break;
                    case 2: new_sl = iHigh(_Symbol, 0, PrvCandleN); break;
                    case 3: new_sl = iMA(_Symbol, 0, FMAperiod, 0, MA_Mode, MA_AppPrice, 0); break;
                    case 4: new_sl = iIchimoku(_Symbol, 0, 9, 26, 52, MODE_TENKANSEN, 0); break;
                }
                if((new_sl < sl || sl == 0) && new_sl != 0 && new_sl < open && new_sl > ask) MyPositionModify(ticket, NormalizeDouble(new_sl, _Digits), tp);
            }
        }
    }
}

double CalculateTrailingStop(double priceMove, double minDist, double activeDist, double baseDist, double maxDist) {
    if(maxDist == 0) return MathMax(activeDist, minDist);
    double ratio = priceMove / maxDist;
    double dynamicDist = (activeDist - baseDist) * ratio + baseDist;
    return MathMax(MathMin(dynamicDist, activeDist), minDist);
}

double calcLots(double slPrice) {
    double risk = 0;
    double balance = AccountBalance();
    double equity = AccountEquity();
    double freeMargin = AccountFreeMargin();

    switch((int)LotType) {
        case 0: return FixedLot;
        case 1: risk = balance * RiskPercent / 100; break;
        case 2: risk = equity * RiskPercent / 100; break;
        case 3: risk = freeMargin * RiskPercent / 100; break;
    }

    double ticksize = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_SIZE);
    double tickvalue = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_VALUE);
    double lotstep = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_STEP);
    
    // Calculate sl in points for lot math
    double slPoints = slPrice / _Point;
    if(slPoints <= 0) return FixedLot;
    
    double moneyPerLotstep = (slPoints * _Point) / ticksize * tickvalue * lotstep;
    double lots = MathFloor(risk / moneyPerLotstep) * lotstep;
    
    lots = MathMin(lots, SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MAX));
    lots = MathMax(lots, SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MIN));
    return NormalizeDouble(lots, 2);
}



//愛 я тебя люблю أحبك ⚤






Inputs for EA 258 Million
https://docs.google.com/document/d/19wp4WHqqTs8BoaIe9B1Yktze5TErWYGMPlOxt6vu4zI/edit?tab=t.0 
(holding positive on the live data demo) 
the very bottom one
1k to 6.7 Billion in 16 months, (-11 Billion in stop loss, recalculate) 
So like 1k to first million in 21 days love. 
i placed it on eur/usd, 1min chart, spread = 2
the input settings must =

(in the backtest, spread must = 2, being it am "current" the spread must
 be very small,the EA am completely dependant on the smallest spreads)

Lot type = PercentOfEquity
Risk Percent = 75.00 % (have to)
Order Distance = 0.000001 (must be) (6th place from the decimal) 
COS = 0.001

Trailing type = ScalpingTrail

RawPriceProfitTrigger = 0.0001
TrailingDistanceInPriceUnits = 0.0001

The chart am in Billion’s. 

Bars in test	487734
Ticks modelled	19087729
Modelling quality	25.00%
Mismatched charts errors	0
Initial deposit	1000.00
Spread	2
Total net profit	6734510199.48
Gross profit	18483282899.80
Gross loss	-11748772700.32
Profit factor	1.57
Expected payoff	544731.07
Absolute drawdown	29.49
Maximal drawdown	205316000.00 (46.10%)
Relative drawdown	75.83% (4789604.29)
Total trades	12363
Short positions (won %)	6106 (88.54%)
Long positions (won %)	6257 (92.30%)
Profit trades (% of total)	11181 (90.44%)
Loss trades (% of total)	1182 (9.56%)
	Largest
profit trade	70000000.00
loss trade	-101144000.00
	Average
profit trade	1653097.48
loss trade	-9939740.02
	Maximum
consecutive wins (profit in money)	216 (97216181.80)
consecutive losses (loss in money)	2 (-102820000.00)
	Maximal
consecutive profit (count of wins)	283300000.00 (24)
consecutive loss (count of losses)	-102820000.00 (2)
	Average
consecutive wins	10
consecutive losses	1











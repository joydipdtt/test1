# test1
https://github.com/joydipdtt/nifty_option_data.git
name	daily pnl	Strategy Summery humen	strategy path	Strategy Summery AI
Auto strangle 	946	"Enty time: 9:16AM
Position: 
Sell CE and PE with premium 8
CE & PE stoploss & Target & Re-entry:
Stop loss: 0.2% of the nifty 50, 
   Stoploss-Re-entry: otm1 with 0.2% stoploss & re-enty with Stoploss-Re-entry & 0.2% target with re-entry with Target-Re-entry
Target:  : 0.2% of the nifty 50
     Target-Re-entry: AMT with stoploss & re-enty with Stoploss-Re-entry & 0.2% target with re-entry with Target-Re-entry

 It will go in infinity loop.

Overall stop loss: 2000 rupees

End time: 1:40PM

Give average profit of the day in expiry day"	C:\E_L_M\expiry_reentry_backtest\minute_close_daily_pnl_and_trades.xlsx	"Backtest a NIFTY options strategy on expiry days only.

TIMEZONE AND SESSION
- Use IST.
- Open positions at 09:16.
- Stop opening/re-entering positions after the overall stop-loss is hit.
- Close any remaining positions at 13:40. For minute-bar data, use the 13:39 candle close as the exit-price proxy.

INITIAL POSITIONS
- At 09:16, sell one NIFTY call and one NIFTY put.
- For each option type independently, choose the available contract whose 09:16 close is closest to ₹8.
- Only consider contracts with positive volume and strikes within 2,000 points of ATM.
- Calculate ATM by rounding the 09:16 NIFTY spot close to the nearest 50-point strike.
- If no eligible contract exists for either side, skip that expiry day.
- Model each position as 65 units, including for historical dates. Do not apply historical lot-size changes.

PER-LEG STOP-LOSS AND TARGET
- Each position’s trigger levels are based on NIFTY spot, not the option premium.
- Save the NIFTY spot close when that position is opened as its reference spot.
- Trigger distance is 0.2% of that reference spot.
- For a short put:
  - Target when NIFTY closes at or above reference spot × 1.002.
  - Stop-loss when NIFTY closes at or below reference spot × 0.998.
- For a short call:
  - Target when NIFTY closes at or below reference spot × 0.998.
  - Stop-loss when NIFTY closes at or above reference spot × 1.002.
- Use minute CLOSE prices to detect triggers. If both thresholds could be crossed intraminute, ignore the high/low and decide using the close only.

RE-ENTRY RULES — APPLY INDEPENDENTLY TO CALL AND PUT SIDES
- After a stop-loss, sell the OTM1 contract for that option type.
- After a target, sell the ATM contract for that option type.
- OTM1 means one 50-point strike step out of the money from ATM: call = ATM + 50; put = ATM − 50.
- ATM means the nearest 50-point strike to NIFTY spot at the re-entry time.
- Repeat these rules without a maximum re-entry count:
  - OTM1 stop-loss → OTM1
  - OTM1 target → ATM
  - ATM stop-loss → OTM1
  - ATM target → ATM
- After a trigger, close the old position at that minute’s option close and open the replacement at that same minute’s option close.
- Do not evaluate a newly opened position for another trigger until the next one-minute candle.
- If the required option candle is unavailable, do not fabricate a fill; record the missed re-entry.

OVERALL DAILY STOP-LOSS
- Track realized P&L plus mark-to-market P&L on all open positions.
- For short options, mark open positions using the option minute close.
- After processing that minute’s leg triggers and re-entries, if total daily P&L is at or below −₹2,000:
  - Close all open positions at that minute’s option close.
  - Make no further entries that day.
- Continue to report the actual modeled P&L, even if a candle-close fill causes the loss to exceed ₹2,000.

P&L
- For every short-option trade:
  P&L = (entry option price − exit option price) × 65
- Sum all call and put trade P&Ls to get daily P&L.
- Report skipped expiry days and the reason.
- Report daily P&L, every entry/exit, trigger reason, contract strike, entry/exit prices and times, and summary statistics.

DATA AND LIMITATIONS
- Use one-minute NIFTY spot and option OHLCV data for the relevant expiry.
- This is a minute-close simulation: it does not model bid/ask spreads, intraminute execution, slippage, brokerage, taxes, or market impact.
- Use only expiry sessions with required data; disclose all skipped dates."
<img width="1532" height="59" alt="image" src="https://github.com/user-attachments/assets/2aced880-9615-4d2f-9852-216c92cbc81d" />

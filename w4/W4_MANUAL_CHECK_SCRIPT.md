# W4 manual check script (developer laptop, synthetic data only)

For checks **W4-01 .. W4-06** and the **UX-05** workspace check. Run on the code after W4-8 is merged.

**Rules for the check**
- Use only synthetic data. Use the `docs/c4` demo logins:
  - `owner@c4walkthrough.test`
  - `manager@c4walkthrough.test` (demo PIN `1234`)
  - `cashier@c4walkthrough.test`
- **Never type a password on camera.** Take the screenshot after you have logged in.
- Take a screenshot at every **[S]** and name it with the step number, for example `05b.png`.
- Write down every number you see: bill numbers, delivery numbers, amounts.
- If something is wrong, take a screenshot and continue. We fix it afterwards, as in W3.
- Keep the browser at its normal width, except in step 13.

---

## 0. Set up the shops (owner)

Administration → **Shops & Counters**:
1. Legal entity **A** (your existing one) needs shop **S1** (your main shop) with a counter. Use the ones you already have.
2. Add shop **S2 "Synthetic delivery shop"** under **entity A**, with counter **K2**.
3. Add legal entity **"Synthetic B Traders"** with shop **S3** and a counter.

**[S] 00a** the structure.

Administration → **Staff Access**: give `cashier@` **Sell** on **S1** (if not already given) and **Sell** on **S2**. **[S] 00b**

Settings (owner, scope **Shop: S1**): set `payments.upi_payee_vpa` = `syntheticshop@okbank` and `payments.upi_payee_name` = `Synthetic Paints A`. **[S] 00c**

Try `payments.upi_payee_vpa` = `not a upi id`. It must be refused. **[S] 00d**

## 1. Open shifts (W4-05)

- As **cashier**: My Shift → shop **S1**, counter, starting cash **1000** → Open. **[S] 01a**
- As **owner** (another browser, or log out and back in): My Shift → shop **S1**, starting cash **500** → Open. **[S] 01b**

## 2. Mixed payments (W4-03, W4-05), as cashier at S1

1. Bill **A**: 2 units of any item. Payment: Cash for part of it and **UPI** for the rest.
   - When UPI is added, the box **"Pay by UPI to syntheticshop@okbank"** appears, saying it is not a bank check. **[S] 02a**
   - Type a UPI reference, for example `UPI-SYN-01`, then finish the bill. Write down the bill number.
2. Bill **B**: 1 unit, **Card**, reference `CARD-SYN-01`. **[S] 02b**

## 3. Credit above the limit (W4-06), as owner at S1

1. Customers → pick a synthetic customer → set and approve a credit limit of **500** (C4 screen). **[S] 03a**
2. Billing: select that customer, items worth **more than 500**, tick **sell on credit**, no payment → Complete.
   - The box **"Credit above the limit"** opens with the cursor in the email field. **[S] 03b**
3. Type `manager@c4walkthrough.test` and a **wrong** PIN → "Invalid PIN". **[S] 03c**
4. Type the **right** PIN `1234` → the sale finishes. **[S] 03d** Write down the bill number (bill **C**).

## 4. Customer dues (W4-02), as owner

Customers → that customer → **Collect payment**:
- Amount **100**, UPI, reference `UPI-SYN-02`, **Choose dues** → pick bill C. **[S] 04a**
- Try the same reference `UPI-SYN-02` again → refused. **[S] 04b**

## 5. Supplier payments (W4-02, G-19), as owner

Suppliers → the supplier from W3 (it has a posted bill):
1. Record payment: **more than is owed** → refused, with the "DEC-07b" message. **[S] 05a**
2. Pay **100 in cash** (it comes from the owner's open shift) → pays the oldest bill. **[S] 05b**
3. Pay **50 by UPI**, reference `NEFT-SYN-01` → in **Payments**, press **Reverse**, give a reason. **[S] 05c**
4. The cash payment has **no Reverse** button. **[S] 05d**

## 6. Expenses (W4-03), as owner

DayBook → shop **S1**, today:
- Add expense **Tea**, **50**, **Cash (from my open shift)**. **[S] 06a**
- Add expense **Courier**, **80**, **UPI**, reference `UPI-SYN-03`. **[S] 06b**

## 7. Deliver a bill from another shop (W4-01, W4-04)

As **owner**: Deliveries → Bill number = bill **A** → Find bill.
- Only **S2** is offered: S3 belongs to entity B (DEC-01). **[S] 07a**
- Deliver **1** unit from S2, address `Synthetic site 1` → Create delivery. **[S] 07b**

Stock by place: write down the item's count at **S1** and **S2**. **[S] 07c**

As **cashier** (has Sell on S2): Deliveries:
- The delivery shows bill number, shops, items and quantity, with **no prices**. **[S] 07d**
- **Could not deliver** → reason `Site closed` → it stays **Pending**, with 1 failed attempt. **[S] 07e**
- **Mark delivered** → received by `Site supervisor` → **Delivered**. **[S] 07f**

Stock by place again: **S2 is 1 less, S1 is 1 more**, and the company total is the same. **[S] 07g**

## 8. Return of the delivered unit (W4-06), as owner at S1

Returns → Process return → bill **A**:
- The box **"Goods given by a delivery"** appears. Choose the delivery; "Goods go back to" = **The place that gave them**. **[S] 08a**
- Return **1** unit, give a reason → done. **[S] 08b**
- Stock by place: **S2 is 1 more**, S1 is unchanged. **[S] 08c**
- Try to return the same unit again against that delivery → refused. **[S] 08d**

## 9. Close the cashier's shift with a note count (W4-05), as cashier

My Shift → Close shift → tick **Count note by note** → enter notes so the total is **about 10 less** than what you think is in the drawer.
- **[S] 09a** the count table, before closing.
- Close (give the reason `Synthetic shortage` if asked) → the result shows expected, counted, the variance and the notes. **[S] 09b**

As **owner**: close your own shift too (count it normally).

## 10. DayBook and payment checks (W4-03, W4-05), as owner

DayBook → S1, today:
1. Check that **Cash drawer**, **Not in the drawer** and **Credit** are separate, and that the variance shows "short". **[S] 10a**
2. **UPI and card payments**:
   - Bill A's UPI → **Matched**, statement ref `STMT-SYN-01`. **[S] 10b**
   - Bill B's card → **Exception**, `Not on statement`. **[S] 10c**
   - Try `STMT-SYN-01` on another payment → refused (used once). **[S] 10d**
3. **Close day** → "Closed (version 1)". **[S] 10e**
4. Add expense **Courier 2**, **30**, **UPI** → the status is red **"Changed after close"** and the late posting is listed. **[S] 10f**
5. **Close again** without a note → asks for a note. With the note `Courier paid after close` → **version 2**, and version 1 is still listed. **[S] 10g**
6. **Print** → print preview (no menu). **[S] 10h**

## 11. Exception list (W4-06), as owner

Sidebar → **Exceptions**: shows the card **payment exception** and the **customer over credit limit**. **[S] 11a**

Click **Open** on one line → it goes to the right screen. **[S] 11b**

## 12. Lost answer (UX-05), as owner on the DayBook

1. Press **F12** → **Network** tab → change "No throttling" to **Offline**.
2. Add expense **Tea 2**, **20**, **UPI** → the yellow box **"Result not confirmed"** appears, with the operation ID and **Check status**. There is no success message. **[S] 12a**
3. Set Network back to **No throttling**. Press **Add expense** again with the same values → it is saved **once**. **[S] 12b** the expense list.
4. Click **Check status** (or open Operation status and search the ID) → **Posted**. **[S] 12c**

## 13. Narrow screen, no access, keyboard (UX-05)

1. F12 → device toolbar → width **390**. DayBook and Deliveries: the tables scroll sideways and nothing is cut off. **[S] 13a**, **[S] 13b**
2. As **cashier**: type `/daybook` in the address bar → **"No access"** with **Back to the dashboard**. **[S] 13c**
3. As **cashier** on Deliveries: press **Mark delivered** on a pending delivery, type with the keyboard and press **Enter** to save (or **Esc** to go back). Create a new small delivery first if none is pending. **[S] 13d**

---

**After the check:** zip the screenshots and send them to me. I'll write `w4/manual-check-<date>/README.md` with the results and make the evidence PDF, as in W3.

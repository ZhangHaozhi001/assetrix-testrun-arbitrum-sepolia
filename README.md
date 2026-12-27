# Assetrix test run on Arbitrum Sepolia: faucet to split, redeem, and close

Test wallet: `0x333333386231BaD0D5c1819205adEAF3c62Df7Da` · Chain: Arbitrum Sepolia (421614) · Everything below is testnet; nothing here has monetary value.

## What I set out to verify

Three claims from the Assetrix documents, checked against a live run rather than repeated from the docs:

1. Backing per token and the mint price (cost of entry) are two different numbers, with backing below and mint price above — the corridor.
2. A position is not a token: it can be split, redeemed for its collateral, or closed into circulating ASTRX, and those are different exits with different economics.
3. Every step is reproducible from public transaction links.

## Setup

Gas came first: I bridged 0.05 test ETH from Sepolia through the official Arbitrum Inbox `depositEth` route (Sepolia tx `0xf8801ca5ca731463346bcd20972faecc84592133266b2f0ac3d4145622105fbe`) and it arrived on Arbitrum Sepolia. This was the slowest part of the whole run — external faucets have their own gates, and bridging took minutes. Before touching the protocol I read two contract values: `backing()` returned 0.006170642920962061 USD per token and `mintPrice()` returned 0.050399012 USD. The mint price was about 8.2x the backing at that moment. Anyone quoting a single "price of ASTRX" from one of these numbers alone is misreading the design; neither figure is a market price.

## The run, step by step

| Step | Action | Result | Transaction |
|---|---|---|---|
| 1 | Claim test stablecoins | 10,000 tUSDC minted to the test wallet | [claim](https://sepolia.arbiscan.io/tx/0x2459387c0357f1a3eafd368bf1d270e0911ed478314b4b9dd8db10504640b144) |
| 2 | Approve core contract | 1,000 tUSDC allowance | [approve](https://sepolia.arbiscan.io/tx/0xb96d499ce4990301a08b1ea4f2805e689735a12c2ec74a7b7bf1da1c25c10c82) |
| 3 | Open position (deposit 1,000 tUSDC) | Position id 54 | [open](https://sepolia.arbiscan.io/tx/0x16e907a34576cb3bf3e3b2bb6839d504d59232fc4ac41eb36eb0448352c8753b) |
| 4 | Split position 54 in two | Positions 55 and 56 | [split](https://sepolia.arbiscan.io/tx/0xf1305c4aef23d7fe0511acc422e19f8b10f90cde83434d9e47589e17d5fcec01) |
| 5 | Redeem position 55 | 492.6571889372137365 tUSDC returned | [redeem](https://sepolia.arbiscan.io/tx/0xb3b68c96eef917b73428f1106592b36488d5569ac6925fc705ad23fde961c05b) |
| 6 | Close position 56 into tokens | 9,772.875300978714118172 ASTRX received | [close](https://sepolia.arbiscan.io/tx/0x85ab59d60411696ac5d4bd9a86f9e7246ca0ca6e0e3a0debdcb23d0becb32531) |
| 7 | Transfer 1% of the ASTRX | 97.728753009787141181 ASTRX sent to `0x000000000000000000000000000000000000dEaD` | [transfer](https://sepolia.arbiscan.io/tx/0x61927252602b43616dafafb9c198e617b07b0ab1c95449349919463f18fdf882) |

All seven Arbitrum Sepolia transactions succeeded. Final balances: 9,492.6571889372137365 tUSDC, about 0.04997 test ETH left for gas, and about 9,675.147 ASTRX remaining after the 1% transfer.

## Expected vs actual

- **Corridor numbers:** matched. Backing (0.00617 USD) sat far below the mint price (0.050399 USD), exactly the two-boundary structure the wiki describes.
- **Split:** matched. One position became two equal positions, 55 and 56, with no other change.
- **Position redemption:** matched, once the mint-stage arithmetic is read from the events. Half of a 1,000 tUSDC deposit is nominally 500, but redeeming position 55 returned 492.657 tUSDC. The Minted event splits the deposit exactly: position collateral 985.314378 tUSDC, issuance fee 14.000000 tUSDC (the 1.4% feeRate, received by the project as 277.719 ASTRX), and a concentration surcharge of 0.685622 tUSDC (0.06856%, because tUSDC was already the largest reserve currency; it enters the pool without issuing tokens). 985.314378 + 14 + 0.685622 = 1,000, and at the contract's quote of 0.99984485 the three parts sum to the 999.84485 USD the contract valued the deposit at. Redeeming returned exactly half the position's own collateral, with no fee on the redemption itself. One sentence in the FAQ needs reading together with the fee sections: "the deposit comes back in full" means the position's collateral after the mint-stage deductions, not the gross 1,000. Note this is *position* redemption; redeeming circulating ASTRX tokens for a share of the reserve is a different operation and does carry a 0.9% redemption fee.
- **Close into tokens:** matched in kind. Closing position 56 issued 9,772.875 ASTRX to my address and moved its collateral into the shared pool. Dividing the redeemed half's collateral by the tokens received gives 492.65718894 / 9,772.87530098 ≈ 0.05041067 tUSDC per ASTRX — not USD. Converted at the contract's tUSDC quote of 0.99984485 USD (read back on 2026-12-12 when decoding the events; the run itself was 2026-12-11 22:52 UTC), that is ≈ 0.05040285 USD per ASTRX, matching the Minted event's costBasis of 0.050402848496902456. The apparent gap to the 0.050399 mint price read before depositing is therefore mostly the tUSDC/USD conversion, not evidence of a mid-run mint-price step, which I did not re-read to prove.
- **Transfer:** matched. A plain ERC-20-style transfer of 1% succeeded; I sent it to the conventional dead address so the test tokens are visibly out of circulation rather than parked in another wallet of mine.

## What was convenient, what was not

Convenient: every step is a plain, inspectable contract call; position ids make the split/redeem/close sequence easy to audit; and the explorer links above let anyone replay the route. Not convenient: getting the first test ETH (faucet gates, then a bridge wait), and the fact that the economically important numbers — backing, mint price, and the fee-plus-surcharge split that reduced my redeemable collateral below the nominal deposit — require reading the contract events and doing arithmetic; a casual UI-only run would miss all three.

Screenshot of the holder account showing the full test wallet address, Arbitrum Sepolia network, and ASTRX balance:

![Assetrix holder account on Arbitrum Sepolia showing full test wallet address and 9675 ASTRX](holder-screenshot.png)

This is a mechanics test report, not a recommendation. #AssetrixEarlyBirds

---
中文要点：Arbitrum Sepolia 全程实跑，7 笔 tx 全成功并附链接；开仓前 backing 0.00617 与 mintPrice 0.050399 分开记录（约 8.2 倍走廊）；仓位 54 拆 55/56，55 赎回得 492.657 tUSDC（差额已链上拆清：抵押 985.314378 + 发行费 14.000000（1.4%）+ 集中度附加费 0.685622 = 1,000，赎回本身零扣费；FAQ「存款全额返还」指扣费后仓位抵押，须与费率条款合读，不冒充文档矛盾）；56 关闭得 9,772.875 ASTRX（492.65718894÷9,772.87530098≈0.05041067 tUSDC/ASTRX，按 2026-12-12 回读报价 0.99984485 折 ≈0.05040285 USD/ASTRX，与 Minted 事件 costBasis 吻合，差额是币种换算不是 mint 价跳升证据）；1% 转入 dead 地址；仓位赎回与代币赎回（有赎回费）明确区分；截图见上（完整测试钱包地址、Arbitrum Sepolia 网络与 ASTRX 余额同框）。

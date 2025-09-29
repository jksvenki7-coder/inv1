# inv1<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Investments & Business</title>
    <style>
        body {
            background: #f7fafc;
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
        }
        .main-title {
            text-align: center;
            font-size: 1.35em;
            font-weight: 600;
            margin-top: 24px;
            color: #295bb6;
        }
        .display-bar {
            margin: 28px auto 24px auto;
            width: 84%;
            text-align: center;
            border: 2px solid #5ba9d5;
            border-radius: 7px;
            background: #f6fdfe;
            padding: 17px 0;
            color: #284067;
            font-size: 1.13em;
            font-weight: 500;
        }
        .sections-container {
            display: flex;
            justify-content: space-around;
            align-items: flex-start;
            gap: 38px;
            width: 90%;
            margin: 22px auto 0 auto;
            padding-bottom: 30px;
        }
        .section-box {
            background: #fcfdff;
            border: 2px solid #82bfe8;
            border-radius: 10px;
            min-width: 325px;
            max-width: 360px;
            padding: 30px 18px 18px 18px;
            box-shadow: 0 2px 14px #daeefd70;
        }
        .section-title {
            background: #56a6df;
            color: #fff;
            font-size: 1.18em;
            font-weight: 600;
            padding: 9px 0;
            border-radius: 8px;
            text-align: center;
            margin-bottom: 18px;
        }
        .steps-list {
            font-size: 1.05em;
            color: #223559;
            margin-left: 10px;
        }
        .branch-title {
            margin: 17px 0 8px 5px;
            font-weight: 600;
            color: #35619e;
        }
        .buy-sell-row {
            text-align: center;
            margin-top: 20px;
        }
        .buy, .sell {
            display: inline-block;
            margin: 0 22px;
            padding: 11px 34px;
            font-size: 1.04em;
            font-weight: 600;
            background: #285b88;
            color: #fff;
            border-radius: 8px;
            border: none;
            cursor: pointer;
        }
        @media (max-width: 950px) {
            .sections-container {
                flex-direction: column;
                align-items: center;
                gap: 18px;
                width: 97%;
            }
            .section-box { min-width: 95%; max-width: 99%;}
        }
    </style>
</head>
<body>
    <div class="main-title">
        Investments & Business<br>
        &darr;<br>open
    </div>
    <div class="display-bar">
        Add display
    </div>
    <div class="sections-container">
        <!-- Investment Branch -->
        <div class="section-box">
            <div class="section-title">Investment</div>
            <div class="steps-list">
                &darr; open<br>
                <span class="branch-title">- Real Estate<br>
                - Add<br>
                - Events<br>
                - Etc</span>
            </div>
        </div>
        <!-- Business Branch -->
        <div class="section-box">
            <div class="section-title">Business</div>
            <div class="steps-list">
                &darr; open<br>
                <span class="branch-title">- Second Hand Car<br>
                - Second Hand Bike<br>
                - Second Hand Mobile</span>
            </div>
            <div class="buy-sell-row">
                <button class="sell">SELL</button>
                <button class="buy">BUY</button>
            </div>
        </div>
    </div>
</body>
</html>

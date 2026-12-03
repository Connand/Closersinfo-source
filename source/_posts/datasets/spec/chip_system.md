---
title: 晶片系統
date: 2022-01-01 11:25:00
tags: 資料紀錄
category: [遊戲資料,能力提升]
cover: /img/gear/chromite/HQ_1401_CHIP.PNG
description: "晶片系統內容說明"
---

{% inlineImg /img/chip/HQ_5_CHIP.PNG 40px %}
{% inlineImg /img/chip/HQ_15_CHIP.PNG 40px %}
{% inlineImg /img/chip/HQ_25_CHIP.PNG 40px %}
{% inlineImg /img/chip/HQ_35_CHIP.PNG 40px %}
{% inlineImg /img/chip/HQ_45_CHIP.PNG 40px %}
{% inlineImg /img/chip/HQ_55_CHIP.PNG 40px %}
{% inlineImg /img/chip/HQ_605_NEW_CHIP.PNG 40px %}
{% inlineImg /img/chip/HQ_1001_CHIP.PNG 40px %}
{% inlineImg /img/chip/HQ_1002_CHIP.PNG 40px %}
{% inlineImg /img/chip/HQ_3009_CHIP.PNG 40px %}

> # 晶片操作

**<font color=#F00 size=4>按下快捷鍵 "；" 開啟晶片介面</font>**

{% tabs 晶片操作, -1 %}
<!-- tab 變更欄位 (開啟晶片格)-->
1. 將 83等以上裝備 右鍵至晶片介面中
{%inlineImg /img/new_ret_tip/chip1.png 300px%}

2. 按下 "欄位顏色" 開啟晶片格
{%inlineImg /img/new_ret_tip/chip2.png 300px%}

3. 當顏色不對時，可以使用 {% inlineImg /img/material/chip_slot_change.png 40px %}強化槽類型變更工具 改變格子顏色
搭配{% inlineImg /img/material/platinum_driver.png 40px %}驅動器 或 {% inlineImg /img/material/real_platinum_driver.png 40px %}真實驅動器，分別有 {% inlineImg /img/material/platinum_driver.png 40px %}提高該顏色機率 或 {% inlineImg /img/material/real_platinum_driver.png 40px %}必定獲得該顏色 的效果
{%inlineImg /img/new_ret_tip/chip3.png 350px%}
<!-- endtab -->

<!-- tab 製作-->
湊到相應數量的材料後，在右側點想做晶片，再按 "製作" 即可製作晶片

{%inlineImg /img/new_ret_tip/chip4.png 500px%}
<!-- endtab -->

<!-- tab 適配器-->
用於在裝備上面 安裝或解除晶片 的功能
點已開啟的格子，在右方選擇晶片即可安裝

{%inlineImg /img/new_ret_tip/chip5.png 500px%}
<!-- endtab -->

<!-- tab 超頻-->
將晶片能力進一步強化
點已安裝的晶片，在右方選擇晶片即可超頻
**<font color=#F00 size=4>若選擇相同顏色的材料晶片，則提供的經驗值為 2 倍</font>**

{%inlineImg /img/new_ret_tip/chip6.png 500px%}
<!-- endtab -->

<!-- tab 繼承-->
將晶片Tier數提升並保留超頻總經驗值
點已安裝的晶片，在右方選擇晶片即可繼承
**<font color=#F00 size=4>繼承會保留先前晶片超頻的總經驗值，沒有繼承懲罰</font>**

{%inlineImg /img/new_ret_tip/chip7.png 500px%}
<!-- endtab -->

<!-- tab 轉移-->
將晶片從舊裝備轉移到新裝備上並保留超頻總經驗值
點已安裝的晶片，在右方選擇晶片即可繼承
轉移需要一定數量的 {%inlineImg /img/chip/HQ_503009_CASH_ITEM.PNG 40px%}晶片保護裝置 (可於榮譽每周購買一個)
**<font color=#F00 size=4>舊裝備先轉移強化時，舊裝備上的晶片超頻等級仍會保留</font>**
所以在換裝備的時候，步驟如下：
1. 先轉移強化
2. 再轉移晶片

{%inlineImg /img/new_ret_tip/chip8.png 500px%}
<!-- endtab -->
{% endtabs %}

{% hideToggle 晶片轉移所需晶片保護裝置數量 %}
| 晶片 | 所需晶片保護裝置數量 |
|---|---|
| T2顏色 | 2 |
| T3顏色 | 3 |
| T4顏色 | 5 |
| <font class="rainbow-text">T1鉑金</font> | 6 |
| <font class="rainbow-text">T2鉑金</font> | 9 |
| <font class="rainbow-text">T3鉑金</font> | 12 |
| <font class="rainbow-text">T4鉑金</font> | 15 |
| 提亞瑪特 | 9 |
{% endhideToggle %}

---

> # 超頻經驗表

- **<font color=#F00 size=4>超頻等級N：指 N-1 到 N 等經驗，例如N = 13就是 12 到 13 等的超頻經驗值 </font>**
- **<font color=#F00 size=3>雖然強化上限為+30，但是目前晶片超頻上限仍為+25 </font>**
- **也可透過 [線上Excel](https://docs.google.com/spreadsheets/d/1PIdKR6nbR1jiYNP3cAQ-JpwQqg5806wX/edit?usp=sharing&ouid=101199564713446996442&rtpof=true&sd=true) 或 [離線檔案](/data/晶片超頻.xlsx) 查看更詳細的內容，裡面包含超頻總經驗值的數據。**

## 單色與軍團長

{% hideToggle 單色與軍團長 %}
<div class="chipOC_exp">

|超頻等級|T1單色|T2單色|T3單色|T4單色| 軍團長|
|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 1 | 2 | 3 | 4 | 1 |
| 2 | 1 | 4 | 6 | 8 | 2 |
| 3 | 2 | 6 | 9 | 12 | 3 |
| 4 | 2 | 8 | 12 | 16 | 4 |
| 5 | 3 |10 | 15 | 20 | 5 |
| 6 | 3 |12 | 18 | 30 | 6 |
| 7 | 4 | 14 | 25 | 50 | 9 |
| 8 | 4 |16 | 35 | 75 | 12 |
| 9 | 5 |18 | 45 | 100 | 15 |
|10 | 7 |20 | 60 | 150 | 20 |
|11 |10 |40 | 90 | 200 | 25 |
|12 |15 |60 | 120 | 250 | 30 |
|13 |20 |90 | 180 | 300 | 45 |
|14 |25 |120 | 240 | 350 | 60 |
|15 |30 |150 | 300 | 400 | 90 |
|16及以上 | 30 | 150 | 300 | 400 | 90 |

</div>
{% endhideToggle %}

## <font class="rainbow-text">鉑金晶片</font>

{% hideToggle 鉑金晶片 %}
<div class="chipOC_exp">

- **<font color="red">後續未標示數值則表示經驗相同</font>**
- **<font class="rainbow-text">特殊顏色晶片</font><font color="red">包含太初的提亞馬特/黑吉娜/火女/機械系列/樂園/巴力晶片</font><br>詳細至下方的 [其他晶片](https://closersinfo.xyz/datasets/spec/chip_system/#%E6%99%B6%E7%89%87%E8%A3%BD%E4%BD%9C%E8%88%87%E7%8D%B2%E5%8F%96%E7%AE%A1%E9%81%93)   欄位參考**

|超頻等級|T1鉑金|T2鉑金|T3鉑金|T4鉑金|<font class="rainbow-text">特殊顏色晶片</font>
|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 10 | 20 | 25 | 45 |20
| 2 | 14 | 40 | 50 | 90 |40
| 3 | 18 | 60 | 75 | 150 |60
| 4 | 22 | 80 | 100 | 200 |80
| 5 | 26 |100 | 150 | 300 |100
| 6 | 30 |120 | 200 | 450 |120
| 7 | 35 |140 | 300 | 600 |140
| 8 | 40 |160 | 400 | 750 |160
| 9 | 45 |180 | 500 | 1000 |180
|10 | 50 |200 | 600 | 1250 |200
|11 | 100 |400 | 750 | 1500 |400
|12 | 250 |600 | 900 | 1750 |600
|13 | 400 |900 | 1200 | 2000 |900
|14 | 550 |1400 | 1500 | 2250 |1400
|15 | 700 |2000 | 1800 | 2500 |2000
|16 | 900 | - | 2100 | 2750 |-
|17 | - | - | - | 3000 |-
|18 | - | - | - | 3250 |-
|19 | - | - | - | 3500 |-
|20 | - | - | - | 3750 |-
|21 | - | - | - | 4000 |-
|22 | - | - | - | - |-
|23 | - | - | - | - |-
|24 | - | - | - | - |-
|25 | - | - | - | - |-
</div>
{% endhideToggle %}

## 超頻倍率參考值

根據超頻等級，攻擊力/爆擊傷害會依照 "0等數值 X 對應倍率" 來成長
僅供參考，可能滿多不正確數值
{% hideToggle 超頻倍率 %}
<div class="chipOC_exp">

|超頻等級|攻擊力|爆擊傷害|T3鉑金<br>攻擊力(武器)|T3鉑金<br>爆擊傷害(武器 %)|
|:-:|:-:|:-:|:-:|:-:|
| 1 | 1.02 | 1.04 | 439 | 22.88 |
| 2 | 1.04 | 1.08 | 447 | 23.76 |
| 3 | 1.06 | 1.12 | 456 | 24.64 |
| 4 | 1.08 | 1.16 | 464 | 25.52 |
| 5 | 1.10 | 1.20 | 473 | 26.40 |
| 6 | 1.12 | 1.245 | 482 | 27.39 |
| 7 | 1.14 | 1.290 | 490 | 28.38 |
| 8 | 1.16 | 1.335 | 499 | 29.37 |
| 9 | 1.18 | 1.380 | 507 | 30.36 |
|10 | 1.20 | 1.425 | 516 | 31.35 |
|11 | 1.23 | 1.470 | 529 | 32.34 |
|12 | 1.26 | 1.525 | 542 | 33.55 |
|13 | 1.29 | 1.560 | 555 | 34.32 |
|14 | 1.32 | 1.605 | 568 | 35.31 |
|15 | 1.35 | 1.650 | 581 | 36.30 |
|16 | 1.38 | 1.695 | 593 | 37.29 |
|17 | 1.45 | 1.740 | 624 | 38.28 |
|18 | - | - | - | - | - |
|19 | - | - | - | - | - |
|20 | - | - | - | - | - |
|21 | - | - | - | - | - |
</div>
{% endhideToggle %}

---

# 超頻經驗與成本

- **注意** ：自[韓版2024/05/16更新](https://closers.nexon.com/News/GMNote/View?n4ArticleSN=593)後，超頻就不再需要消耗遊戲幣

| 晶片 | {% inlineImg https://i.imgur.com/bRFx7v6.png 32px %}製作費 | 經驗值 | 每經驗成本 | <font color=red>備註</font> |
|---|---|---|---|---|
| T1顏色 | 0 | 2 | 0  | 相同顏色 |
| T2顏色 | 15萬 | 8 | 18,750  | 使用刑場珠子、並且使用相同顏色 |
| T3顏色 | 1000萬 | 30 | 333,333  | 相同顏色 |
| <font class="rainbow-text">T1鉑金</font> | 0 | 60 | 0  | 對鉑金使用 |
| <font class="rainbow-text">T2鉑金</font> | 250萬 | 130 | 19,230  | 使用刑場手銬、並且對鉑金使用 |
| <font class="rainbow-text">T2鉑金</font> | 2000萬 | 130 | 153,846  | 對鉑金使用 |
| 早期鉑金 | 0 | 30 | 0  | 對鉑金使用 |
| 超頻 | 200萬 | 100 | 20,000  |  |
| 提亞瑪特系列 / 攻速 | 2000萬 | 200 | 100,000  | 相同顏色 |

---

# 建議晶片配置

- > **<font color=#F00 size=4>混合角色以提升條件爆傷為主，可最大限度同時提升物理與魔法的傷害<br><font color=black>黑色(空中)</font>可替換<font color=#888>白色(浮空)</font>，<font color=purple>紫色(背擊)</font>可依照角色主要判定做更換</font>**
- 武器： **<font color=#C00>最優先</font>** ，盡量用最高T值(T3 T4)
- 模組：次優先
- 護盾：顏色晶片可使用**其他晶片**，目前固定配置為1個鉑金+1個固有晶片，**槽位需要 <font color=red>1紅</font>+<font color=black>1黑</font>+<font color=green>1綠</font>+<font color=#aa0>3黃</font>**
- 接收器：除非要上 **<font class="rainbow-text">T4鉑金</font>** 不然建議使用 **提亞瑪特(女王)系列**
- **額外參考：[傷害公式與暴抗表](/datasets/damage_calculation/#%E5%9F%BA%E5%82%B7-vs-%E6%9A%B4%E5%82%B7)。主要探討武器的 <font color=red>紅色</font> 與 <font color=blue>藍色</font> 位置的選擇(可使用 <font color=black>黑色</font> 或 <font color=#888>白色</font> 或 <font color=purple>紫色</font> )**

|裝備|物理|魔法|混合
|:-:|:-:|:-:|:-:
|武器|{% inlineImg /img/chip/HQ_25_CHIP.PNG 35px %}<font color=#aa0>黃色</font> 或 {% inlineImg /img/chip/HQ_5_CHIP.PNG 35px %}<font color=red>紅色</font><br>{% inlineImg /img/chip/HQ_55_CHIP.PNG 35px %}<font color=black>黑色</font><br>{% inlineImg /img/chip/HQ_1001_CHIP.PNG 35px %}<font class="rainbow-text">鉑金</font>|{% inlineImg /img/chip/HQ_35_CHIP.PNG 35px %}<font color=green>綠色</font> 或 {% inlineImg /img/chip/HQ_15_CHIP.PNG 35px %}<font color=blue>藍色</font><br>{% inlineImg /img/chip/HQ_55_CHIP.PNG 35px %}<font color=black>黑色</font><br>{% inlineImg /img/chip/HQ_1002_CHIP.PNG 35px %}<font class="rainbow-text">鉑金</font>|{% inlineImg /img/chip/HQ_55_CHIP.PNG 35px %}<font color=black>黑色</font><br>{% inlineImg /img/chip/HQ_45_CHIP.PNG 35px %}<font color=purple>紫色</font><br>{% inlineImg /img/chip/HQ_3009_CHIP.PNG 35px %}<font class="rainbow-text">鉑金</font>
|模組|{% inlineImg /img/chip/HQ_25_CHIP.PNG 35px %}<font color=#aa0>黃色</font><br>{% inlineImg /img/chip/HQ_1001_CHIP.PNG 35px %}<font class="rainbow-text">鉑金</font>|{% inlineImg /img/chip/HQ_35_CHIP.PNG 35px %}<font color=green>綠色</font><br>{% inlineImg /img/chip/HQ_1002_CHIP.PNG 35px %}<font class="rainbow-text">鉑金</font>|{% inlineImg /img/chip/HQ_55_CHIP.PNG 35px %}<font color=black>黑色</font><br>{% inlineImg /img/chip/HQ_3009_CHIP.PNG 35px %}<font class="rainbow-text">鉑金</font>
|護盾|{% inlineImg /img/chip/HQ_25_CHIP.PNG 35px %}<font color=#aa0>黃色</font><br>{% inlineImg /img/chip/HQ_1001_CHIP.PNG 35px %}<font class="rainbow-text">鉑金</font>|{% inlineImg /img/chip/HQ_35_CHIP.PNG 35px %}<font color=green>綠色</font><br>{% inlineImg /img/chip/HQ_1002_CHIP.PNG 35px %}<font class="rainbow-text">鉑金</font>|{% inlineImg /img/chip/HQ_55_CHIP.PNG 35px %}<font color=black>黑色</font><br>{% inlineImg /img/chip/HQ_3009_CHIP.PNG 35px %}<font class="rainbow-text">鉑金</font>
|接收器<br><font color=red>也可使用<br>{% inlineImg /img/chip/chip_spd.png 35px %}攻速晶片x3</font>|{% inlineImg /img/chip/HQ_25_CHIP.PNG 35px %}<font color=#aa0>黃色</font><br>{% inlineImg /img/chip/HQ_55_CHIP.PNG 35px %}<font color=black>黑色</font><br>{% inlineImg /img/chip/HQ_45_CHIP.PNG 35px %}<font color=purple>紫色</font>|{% inlineImg /img/chip/HQ_35_CHIP.PNG 35px %}<font color=green>綠色</font><br>{% inlineImg /img/chip/HQ_55_CHIP.PNG 35px %}<font color=black>黑色</font><br>{% inlineImg /img/chip/HQ_45_CHIP.PNG 35px %}<font color=purple>紫色</font>|{% inlineImg /img/chip/HQ_55_CHIP.PNG 35px %}<font color=black>黑色</font><br>{% inlineImg /img/chip/HQ_45_CHIP.PNG 35px %}<font color=purple>紫色</font><br>{% inlineImg /img/chip/HQ_605_NEW_CHIP.PNG 35px %}<font color=#888>白色</font>
|磁片|{% inlineImg https://i.imgur.com/DV3SFn3.png 35px %}<font color=red>**完美**</font>{% inlineImg https://i.imgur.com/DV3SFn3.png 35px %}<br><font color=red>下位替代</font><br>{% inlineImg https://i.imgur.com/kd7G7RI.png 35px %}{% inlineImg https://i.imgur.com/wzV1V0h.png 35px %}<br>或<br>{% inlineImg https://i.imgur.com/Y9em2ZF.png 35px %}{% inlineImg https://i.imgur.com/rPtjoaF.png 35px %}|{% inlineImg https://i.imgur.com/DV3SFn3.png 35px %}<font color=red>**完美**</font>{% inlineImg https://i.imgur.com/DV3SFn3.png 35px %}<br><font color=red>下位替代</font><br>{% inlineImg https://i.imgur.com/kd7G7RI.png 35px %}{% inlineImg https://i.imgur.com/wzV1V0h.png 35px %}<br>或<br>{% inlineImg https://i.imgur.com/Y9em2ZF.png 35px %}{% inlineImg https://i.imgur.com/rPtjoaF.png 35px %}|{% inlineImg https://i.imgur.com/DV3SFn3.png 35px %}<font color=red>**完美**</font>{% inlineImg https://i.imgur.com/DV3SFn3.png 35px %}<br><font color=red>下位替代</font><br>{% inlineImg https://i.imgur.com/kd7G7RI.png 35px %}{% inlineImg https://i.imgur.com/wzV1V0h.png 35px %}<br>或<br>{% inlineImg https://i.imgur.com/Y9em2ZF.png 35px %}{% inlineImg https://i.imgur.com/rPtjoaF.png 35px %}


---

# 晶片製作與獲取管道

- **注意** ：古龍相關素材皆已移除獲取地點



|來源與數量|可獲得道具
|:-:|:-:
| 每周任務|{% inlineImg /img/chip/chip_origin.png 40px %}x1原始晶片| 
| 分解三星時裝|{% inlineImg /img/chip/chip_origin.png 40px %}x2原始晶片|
| Counter Wave<br>{% inlineImg /img/gear/chromite/L1.png 40px%}|{% inlineImg /img/chip/chip_origin.png 40px %}x10原始晶片| 
| 榮譽商店<br>消耗{% inlineImg /img/material/HQ_ICON_ORDER_POINT.PNG 40px%}X1,000<br><font color=red>每周重製</font>|{% inlineImg /img/chip/chip_origin.png 40px %}x20原始晶片<font color=red>(可兌換兩次)</font>| 
| 社團室>社團副本>第六階段|{% inlineImg /img/chip/chip_overclock.png 40px %}x3超頻晶片| 
| 榮譽商店<br>消耗{% inlineImg /img/material/HQ_ICON_ORDER_POINT.PNG 40px%}X1,000<br><font color=red>每周重製</font>|{% inlineImg /img/chip/chip_overclock.png 40px %}x5超頻晶片<font color=red>(可兌換兩次)</font>|
| Counter Wave<br>{% inlineImg /img/gear/chromite/L4.png 40px%}|{% inlineImg /img/chip/chip_overclock.png 40px %}x10超頻晶片|
| 製作機>無限衝突>消耗品<br>消耗{% inlineImg /img/material/mock_coin.png 40px%}X10+{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}X100,000<br><font color=red>每月重製</font>|{% inlineImg /img/chip/T2_color.png 40px %}x1顏色晶片自選箱| 




{% tabs 可製作晶片, -1 %}
<!-- tab 材料晶片-->

|{% inlineImg /img/chip/chip_origin.png 48px %}原始晶片|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}
|:-:|:-:|:-:
|方法1：|{% inlineImg https://i.imgur.com/3o5shKv.png 40px %}x13|100,000
|方法2：|{% inlineImg https://i.imgur.com/DVB4PAE.png 40px %}x5|0
|方法3：|{% inlineImg https://i.imgur.com/UUm30FC.png 40px %}x4|0
|方法4：|{% inlineImg https://i.imgur.com/XSUcWuc.png 48px %}x10+{% inlineImg https://i.imgur.com/J48zfOa.png 48px %}x10|0
|方法5：|{% inlineImg https://i.imgur.com/XSUcWuc.png 48px %}x20+{% inlineImg https://i.imgur.com/MHAPTFi.png 48px %}x20|0
|方法6：|{% inlineImg https://i.imgur.com/gEJsTjf.png 48px %}x48|300,000
|方法7：|{% inlineImg https://i.imgur.com/SrNU7Pb.png 48px %}x1|1,000,000
|方法8：|{% inlineImg /img/gear/chromite/HQ_201520_QUEST.PNG 40px %}X1+{% inlineImg /img/gear/chromite/HQ_201521_QUEST.PNG 40px %}x1|250,000
|方法9：|{% inlineImg https://i.imgur.com/W6oH39M.png 48px %}x1|250,000
|方法10：|{% inlineImg https://i.imgur.com/FSSeJgA.png 48px %}x1|250,000
|方法11：| {% inlineImg https://i.imgur.com/ZOZBQtd.png 48px %}x1|250,000

|{% inlineImg /img/chip/chip_overclock.png 48px %}超頻晶片|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}
|:-:|:-:|:-:
|方法1：|{% inlineImg https://i.imgur.com/WVZkgZT.png 40px %}x48|1,000,000
|方法2：|{% inlineImg https://i.imgur.com/SrNU7Pb.png 48px %}x1|2,000,000
|方法3：|{% inlineImg https://i.imgur.com/MHAPTFi.png 48px %}x50|1,500,000
|方法4：|{% inlineImg /img/chip/chip_origin.png 48px %}x4|1,000,000
|方法5：|{% inlineImg /img/gear/chromite/HQ_201523_RESOURCE.PNG 40px %}x1|2,000,000
|方法6：| {% inlineImg /img/belphegor3/HQ_201531_QUEST.PNG 48px %} x1|2,000,000
|方法7：|{% inlineImg https://i.imgur.com/W6oH39M.png 48px %}x1|2,000,000
|方法8：|{% inlineImg /img/gear/paradise2/HQ_201542_RESOURCE.PNG 48px %}x1|2,000,000
|方法9：|{% inlineImg https://i.imgur.com/Kg50QrG.png 48px %}x1|2,000,000
|方法9：|{% inlineImg https://i.imgur.com/406ratA.png 48px %}x1|2,000,000

<!-- endtab -->

<!-- tab 單色晶片-->

- **<font size=5>{% inlineImg /img/chip/T1_color.png 50px %} T1顏色晶片</font>**
|製作方法|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}|
|:-:|:-:|:-:
|方法1<br>單次製作數量為10片|{% inlineImg /img/chip/chip_origin.png 48px %}x1 |0

- **<font size=5>{% inlineImg /img/chip/T2_color.png 50px %} T2顏色晶片</font>**
|製作方法|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}
|:-:|:-:|:-:
|方法1|{% inlineImg /img/chip/T1_color.png 40px %}x5 |0
|方法2|原始晶片{% inlineImg /img/chip/chip_origin.png 40px %}x1|0

- **<font size=5>{% inlineImg /img/chip/T3_color.png 50px %} T3顏色晶片</font>**
|製作方法|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}
|:-:|:-:|:-:
|方法1|{% inlineImg /img/chip/T2_color.png 40px %} x10 +{% inlineImg https://i.imgur.com/XSUcWuc.png 40px %}x50 |1,500,000
|方法2|{% inlineImg /img/chip/chip_origin.png 40px %} x5 +{% inlineImg https://i.imgur.com/XSUcWuc.png 40px %}x50 |1,500,000

- **<font size=5>{% inlineImg /img/chip/T4_color.png 50px %} T4顏色晶片</font>**
|製作方法|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}
|:-:|:-:|:-:
|方法1|{% inlineImg /img/chip/T3_color.png 40px %}x15 + {% inlineImg https://i.imgur.com/XSUcWuc.png 40px %}x100 |15,000,000
|方法2|{% inlineImg /img/chip/chip_origin.png 40px %} x75 +{% inlineImg https://i.imgur.com/XSUcWuc.png 40px %}x850 |37,500,000



<!-- endtab -->

<!-- tab <b><font class="rainbow-text">鉑金晶片</font></b>-->

- **<font size=5>{% inlineImg /img/chip/T1_platinum.png 50px %} T1鉑金</font>**
|製作方法|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}
|:-:|:-:|:-:
|方法1|{% inlineImg /img/chip/chip_origin.png 40px %}x6 |0

- **<font size=5>{% inlineImg /img/chip/T2_platinum.png 50px %} T2鉑金</font>**
|製作方法|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}
|:-:|:-:|:-:
|方法1|T1鉑金{% inlineImg /img/chip/T1_platinum.png 40px %}x5|10,000,000|
|方法2|{% inlineImg https://i.imgur.com/vksLaau.png 40px %}x24|2,500,000|
|方法3|{% inlineImg /img/chip/chip_origin.png 48px %}x30 |10,000,000

- **<font size=5>{% inlineImg /img/chip/T3_platinum.png 50px %} T3鉑金</font>**
|製作方法|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}
|:-:|:-:|:-:
|方法1|T2鉑金{% inlineImg /img/chip/T2_platinum.png 40px %}x5|30,000,000|
|方法2|{% inlineImg /img/chip/chip_origin.png 40px %}x150 |80,000,000

- **<font size=5>{% inlineImg /img/chip/T4_platinum.png 50px %} T4鉑金</font>**
|製作方法|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 44px %}
|:-:|:-:|:-:
|方法1|T3鉑金{% inlineImg /img/chip/T3_platinum.png 40px %}x5|40,000,000
|方法2|{% inlineImg /img/chip/chip_origin.png 40px %}x750 |440,000,000



<!-- endtab -->

<!-- tab 其他晶片-->

|晶片|材料|{% inlineImg https://i.imgur.com/bRFx7v6.png 32px %}
|:-:|:-:|:-:
|提亞瑪特顏色晶片<br>{% inlineImg /img/chip/chip_tiamat.png 48px %}|{% inlineImg /img/chip/chip_origin.png 40px %}x5 + {% inlineImg https://i.imgur.com/XSUcWuc.png 40px %}x300 |20,000,000
|提亞瑪特攻擊速度晶片<br>{% inlineImg /img/chip/chip_spd.png 48px %}|{% inlineImg /img/chip/chip_origin.png 40px %}x5 + {% inlineImg https://i.imgur.com/XSUcWuc.png 40px %}x300 |20,000,000

- 備註：請參考 [19 村(鉻鐵號)](/datasets/IncheonPort_Chromite/#%E6%96%B0%E5%A2%9E%E8%A3%9D%E5%82%99%E8%88%87%E7%8D%B2%E5%BE%97%E6%96%B9%E5%BC%8F)

|晶片| {% inlineImg https://i.imgur.com/bRFx7v6.png 48px %} | {% inlineImg https://i.imgur.com/XSUcWuc.png 48px %} | {% inlineImg https://i.imgur.com/uUaELFR.png 48px %} | {% inlineImg /img/gear/chromite/HQ_201523_RESOURCE.PNG 48px %} |
|:-:|:-:|:-:|:-:|:-:|
|{% inlineImg /img/gear/chromite/HQ_41_NEW_CHIP.PNG 48px %}{% inlineImg /img/gear/chromite/HQ_541_NEW_CHIP.PNG 48px %}|100,000,000|4000 個|4000 個|50 個|
|{% inlineImg /img/gear/chromite/HQ_1401_CHIP.PNG 48px %}|200,000,000|8000 個|8000 個|100 個|

|晶片| {% inlineImg https://i.imgur.com/bRFx7v6.png 48px %} | {% inlineImg https://i.imgur.com/XSUcWuc.png 48px %} | {% inlineImg https://i.imgur.com/uUaELFR.png 48px %} | {% inlineImg /img/belphegor3/HQ_201531_QUEST.PNG 48px %} |
|:-:|:-:|:-:|:-:|:-:|
|{% inlineImg https://i.imgur.com/xVyl2BF.png 48px %}{% inlineImg https://i.imgur.com/Q5Dvv6h.png 48px %}{% inlineImg https://i.imgur.com/WbQHjY3.png 48px %}|100,000,000|4000 個|4000 個|50 個|

|晶片| {% inlineImg https://i.imgur.com/bRFx7v6.png 48px %} | {% inlineImg https://i.imgur.com/XSUcWuc.png 48px %} | {% inlineImg https://i.imgur.com/uUaELFR.png 48px %} | {% inlineImg /img/gear/paradise2/HQ_201542_RESOURCE.PNG 48px %} |
|:-:|:-:|:-:|:-:|:-:|
|{% inlineImg https://i.imgur.com/hpy8ddI.png 48px %}|100,000,000|4000 個|4000 個|100 個|

|晶片| {% inlineImg https://i.imgur.com/bRFx7v6.png 48px %} | {% inlineImg https://i.imgur.com/XSUcWuc.png 48px %} |  {% inlineImg https://i.imgur.com/uUaELFR.png 48px %} |{% inlineImg https://i.imgur.com/Kg50QrG.png 48px %}|
|:-:|:-:|:-:|:-:|:-:|
|<font color=purple>紫色</font><br>{% inlineImg https://i.imgur.com/MmZ5aXH.png 48px %}|100,000,000|4000|4000|50
|<font color=red>完美</font><font color=purple>紫色</font><br>{% inlineImg https://i.imgur.com/MmZ5aXH.png 48px %}|700,000,000|-|-|350
|<font color=green>綠色</font><br>{% inlineImg https://i.imgur.com/gb7JoZa.png 48px %}|200,000,000|8000|8000|100
|<font color=red>完美</font><font color=green>綠色</font><br>{% inlineImg https://i.imgur.com/gb7JoZa.png 48px %}|1,400,000,000|-|-|700

|晶片| {% inlineImg https://i.imgur.com/bRFx7v6.png 48px %} | {% inlineImg https://i.imgur.com/XSUcWuc.png 48px %} | {% inlineImg https://i.imgur.com/uUaELFR.png 48px %} | {% inlineImg https://i.imgur.com/406ratA.png 40px %} |
|:-:|:-:|:-:|:-:|:-:|
|{% inlineImg https://i.imgur.com/L7klz9j.png 48px %}{% inlineImg https://i.imgur.com/PpdjHSO.png 48px %}|100,000,000|4000 個|4000 個|50 個|
|**<font color=red>完美</font>**{% inlineImg https://i.imgur.com/L7klz9j.png 48px %}{% inlineImg https://i.imgur.com/PpdjHSO.png 48px %}|700,000,000|-|-|350 個|


<!-- endtab -->
{% endtabs %}

---

# 晶片基礎能力

{% tabs 晶片基礎能力 %}
<!-- tab 武器-->

> {% inlineImg /img/chip/HQ_5_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_15_CHIP.PNG 50px %} **<font color=red>紅色</font><font color=blue>藍色</font>**- **固定能力：**
暴擊率 20%
防禦穿透率 20%

|-|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:
|攻擊力|250|280|320|370
<p>　</p>

> {% inlineImg /img/chip/HQ_25_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_35_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_45_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_55_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_605_NEW_CHIP.PNG 50px %} **<font color=#aa0>黃色</font><font color=green>綠色</font><font color=purple>紫色</font><font color=black>黑色</font><font color=#888>白色</font>** 
- **固定能力：**
暴擊率 20%
防禦穿透率 20%

|-|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:
|暴擊傷害|12%|17%|23%|30%
<p>　</p>

> {% inlineImg /img/chip/HQ_1001_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_1002_CHIP.PNG 50px %}**<font class="rainbow-text">鉑金晶片</font> (物理魔法)**

|-|早期|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:|:-:
|(條件)暴擊傷害|12%|15%|18%|22%|27%
|(條件)防禦穿透|12%|15%|18%|22%|27%
|攻擊力|200|300|360|430|510
|追加獲得道具|-|5%|6%|7%|8%
<p>　</p>

> {% inlineImg /img/chip/HQ_3009_CHIP.PNG 50px %}**<font class="rainbow-text">鉑金晶片</font> (混合)**

|-|早期|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:|:-:
|(條件)暴擊傷害|10%|15%|18%|22%|27%
|(條件)防禦穿透|10%|15%|18%|22%|27%
|攻擊力|170|255|306|366|434
|追加獲得道具|-|5%|6%|7%|8%
<!-- endtab -->

<!-- tab 模組-->

> {% inlineImg /img/chip/HQ_5_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_15_CHIP.PNG 50px %} **<font color=red>紅色</font><font color=blue>藍色</font>** 
- **固定能力：**
攻擊速度 3%

|-|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:
|攻擊力|10|20|30|40
<p>　</p>

> {% inlineImg /img/chip/HQ_25_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_35_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_45_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_55_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_605_NEW_CHIP.PNG 50px %} **<font color=#aa0>黃色</font><font color=green>綠色</font><font color=purple>紫色</font><font color=black>黑色</font><font color=#888>白色</font>** 
- **固定能力：**
攻擊速度 3%

|-|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:
|暴擊傷害|2%|3.5%|5%|6.5%
<p>　</p>

> {% inlineImg /img/chip/HQ_1001_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_1002_CHIP.PNG 50px %}**<font class="rainbow-text">鉑金晶片</font> (物理魔法)**

|-|早期|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:|:-:
|(條件)暴擊傷害|9%|12%|14%|17%|20%
|(條件)防禦穿透|9%|12%|14%|17%|20%
|攻擊力|20|30|50|90|150
|追加獲得道具|-|4%|5%|6%|7%
<p>　</p>

> {% inlineImg /img/chip/HQ_3009_CHIP.PNG 50px %}**<font class="rainbow-text">鉑金晶片</font> (混合)**

|-|早期|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:|:-:
|(條件)暴擊傷害|8%|12%|14%|17%|20%
|(條件)防禦穿透|8%|12%|14%|17%|20%
|攻擊力|18|26|43|77|128
|追加獲得道具|-|4%|5%|6%|7%
<!-- endtab -->

<!-- tab 護盾-->

> {% inlineImg /img/chip/HQ_5_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_15_CHIP.PNG 50px %} **<font color=red>紅色</font><font color=blue>藍色</font>** {% inlineImg /img/chip/HQ_6_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_16_CHIP.PNG 50px %}

|-|T1|T2|T3|T4|太初的提亞瑪特{% inlineImg /img/chip/HQ_21_NEW_CHIP.PNG 50px %}
|:-:|:-:|:-:|:-:|:-:|:-:
|攻擊力|2|4|6|8|<font color=red>100</font><br>魔龍增傷 3%
<p>　</p>

> {% inlineImg /img/chip/HQ_25_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_35_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_45_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_55_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_605_NEW_CHIP.PNG 50px %} **<font color=#aa0>黃色</font><font color=green>綠色</font><font color=purple>紫色</font><font color=black>黑色</font><font color=#888>白色</font>** {% inlineImg /img/chip/HQ_26_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_36_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_46_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_56_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_611_NEW_CHIP.PNG 50px %}

|-|T1|T2|T3|T4|太初的提亞瑪特{% inlineImg /img/chip/HQ_321_NEW_CHIP.PNG 50px %}
|:-:|:-:|:-:|:-:|:-:|:-:
|暴擊傷害|1%|2%|2.5%|3%|4%|<font color=red>10%</font><br>魔龍增傷 3%
<p>　</p>

> {% inlineImg /img/chip/HQ_1001_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_1002_CHIP.PNG 50px %}**<font class="rainbow-text">鉑金晶片</font> (物理魔法)**

|-|早期|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:|:-:
|(條件)暴擊傷害|6%|7%|7.5%|9.5%|12%
|(條件)防禦穿透|6%|7%|7.5%|9.5%|12%
|攻擊力|7|10|20|40|70
|追加獲得道具|-|3%|4%|5%|6%
<p>　</p>

> {% inlineImg /img/chip/HQ_3009_CHIP.PNG 50px %}**<font class="rainbow-text">鉑金晶片</font> (混合)**

|-|早期|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:|:-:
|(條件)暴擊傷害|5%|7%|7.5%|9.5%|12%
|(條件)防禦穿透|5%|7%|7.5%|9.5%|12%
|攻擊力|6|9|14|34|60
|追加獲得道具|-|3%|4%|5%|6%
<!-- endtab -->

<!-- tab 接收器-->

> {% inlineImg /img/chip/HQ_2005_CHIP.PNG 50px %}攻速晶片： **<font color=red>攻擊速度 10%。無法超頻</font>。可安裝在任何顏色晶片格上**

> {% inlineImg /img/chip/HQ_5_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_15_CHIP.PNG 50px %} **<font color=red>紅色</font><font color=blue>藍色</font>** {% inlineImg /img/chip/HQ_6_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_16_CHIP.PNG 50px %}

|-|T1|T2|T3|T4|提亞瑪特{% inlineImg /img/chip/HQ_21_NEW_CHIP.PNG 50px %}
|:-:|:-:|:-:|:-:|:-:|:-:
|攻擊力|5|10|15|20|<font color=red>100</font><br>魔龍增傷 3%
<p>　</p>

> {% inlineImg /img/chip/HQ_25_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_35_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_45_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_55_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_605_NEW_CHIP.PNG 50px %} **<font color=#aa0>黃色</font><font color=green>綠色</font><font color=purple>紫色</font><font color=black>黑色</font><font color=#888>白色</font>** {% inlineImg /img/chip/HQ_26_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_36_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_46_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_56_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_611_NEW_CHIP.PNG 50px %}

|-|T1|T2|T3|T4|提亞瑪特{% inlineImg /img/chip/HQ_321_NEW_CHIP.PNG 50px %}
|:-:|:-:|:-:|:-:|:-:|:-:
|暴擊傷害|1%|2%|3%|4%|<font color=red>10%</font><br>魔龍增傷 3%
<p>　</p>

> {% inlineImg /img/chip/HQ_1001_CHIP.PNG 50px %}{% inlineImg /img/chip/HQ_1002_CHIP.PNG 50px %}**<font class="rainbow-text">鉑金晶片</font> (物理魔法)**

|-|早期|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:|:-:
|(條件)暴擊傷害|2%|2%|4%|7%|11%
|(條件)防禦穿透|2%|2%|4%|7%|11%
|攻擊力|7|10|20|40|70
|追加獲得道具|-|5%|6%|7%|8%
<p>　</p>

> {% inlineImg /img/chip/HQ_3009_CHIP.PNG 50px %}**<font class="rainbow-text">鉑金晶片</font> (混合)**

|-|早期|T1|T2|T3|T4
|:-:|:-:|:-:|:-:|:-:|:-:
|(條件)暴擊傷害|1.7%|2%|4%|7%|11%
|(條件)防禦穿透|1.7%|2%|4%|7%|11%
|攻擊力|6|9|17|34|60
|追加獲得道具|-|5%|6%|7%|8%
<!-- endtab -->

<!-- tab 魔龍圓盤-->

- **說明**：僅能透過掉落獲得，只能裝備於魔龍圓盤上 (僅能裝備 1 格)
- 並且同樣晶片只能裝備 1 個，無法超頻

|能力|{% inlineImg https://i.imgur.com/d4aDPVF.png 48px %}<br><font color=red>紫光先鋒晶片</font>|{% inlineImg https://i.imgur.com/fHBCO1V.png 48px %}<br><font color=blue>不屈門將晶片</font>|{% inlineImg https://i.imgur.com/4VRvdnt.png 48px %}<br><font color=red>龍妃阿師塔蒂晶片</font>|{% inlineImg https://i.imgur.com/PUsArLc.png 48px %}<br><font color=blue>龍王赫克頓蓋爾晶片</font>
|:-|:-:|:-:|:-:|:-:|
|物理/魔法暴擊傷害|55%|-|80%|-|
|空中/背擊/浮空暴擊傷害|-|20%|-|30%|
<!-- endtab -->

<!-- tab 鉻鐵號-->

基礎能力

|晶片|可裝備部位|效果|
|:-:|:-:|:-:|
|<font color=red>紅色</font><br>{% inlineImg /img/gear/chromite/HQ_41_NEW_CHIP.PNG 48px %}|護盾、接收器、模組|物理/魔法暴擊傷害 +10%
|黑色<br>{% inlineImg /img/gear/chromite/HQ_541_NEW_CHIP.PNG 48px %}|護盾、接收器、模組|物理/魔法暴擊傷害 +10%
|<font class="rainbow-text">鉑金</font><br>{% inlineImg /img/gear/chromite/HQ_1401_CHIP.PNG 48px %}|模組|物理/魔法攻擊力 +150<br>空中/背擊/浮空暴擊傷害 +35%

超頻額外能力

|晶片|額外能力所需超頻等級|效果|
|:-:|:-:|:-|
|<font color=red>紅色</font><br>{% inlineImg /img/gear/chromite/HQ_41_NEW_CHIP.PNG 48px %}|15| **[唯一]** 在 **[燃燒]** 狀態下，物理/魔法攻擊力 +500。
|黑色<br>{% inlineImg /img/gear/chromite/HQ_541_NEW_CHIP.PNG 48px %}|15| **[唯一]** 終極技能結束後，20 秒內物理/魔法攻擊力 +500、移動速度 +20%。
|<font class="rainbow-text">鉑金</font><br>{% inlineImg /img/gear/chromite/HQ_1401_CHIP.PNG 48px %}|20| **[唯一]** 進入副本時，總物理/魔法攻擊力 +5%。
<!-- endtab -->

<!-- tab 突破挑戰(機械王)-->

基礎能力

|晶片|可裝備部位|效果|
|:-:|:-:|:-:|
|<font color=#aa0>黃色</font><br>{% inlineImg /img/belphegor3/HQ_241_NEW_CHIP.PNG 48px %}{% inlineImg /img/belphegor3/HQ_242_NEW_CHIP.PNG 48px %}{% inlineImg /img/belphegor3/HQ_243_NEW_CHIP.PNG 48px %}|護盾、接收器、模組|物理/魔法暴擊傷害 +10%

超頻額外能力
- 備註：請參考 [覺醒PNA](/datasets/spec/awakenPNA/#%E5%85%85%E8%83%BD)關於[充電]、[過充]相關說明

|晶片|額外能力所需超頻等級|效果|
|:-:|:-:|:-|
|<font color=#aa0>黃色</font><br>{% inlineImg /img/belphegor3/HQ_241_NEW_CHIP.PNG 48px %}|15|[固有] 使用終極技能後，獲得 [過充]
|<font color=#aa0>黃色</font><br>{% inlineImg /img/belphegor3/HQ_242_NEW_CHIP.PNG 48px %}|15|	[固有] [及時迴避] 成功時，獲得 [充電] 30堆疊
|<font color=#aa0>黃色</font><br>{% inlineImg /img/belphegor3/HQ_243_NEW_CHIP.PNG 48px %}|15|[固有] 消滅敵人後，獲得 [充電] 3堆疊，進入副本後獲得 [過充]

<!-- endtab -->

<!-- tab 無知樂園-->

基礎能力

|晶片|可裝備部位|效果|
|:-:|:-:|:-:|
|<font color=green>綠色</font><br>{% inlineImg https://i.imgur.com/hpy8ddI.png 48px %}|護盾、接收器、模組|物理/魔法暴擊傷害 +10%

超頻額外能力

|晶片|額外能力所需超頻等級|效果|
|:-:|:-:|:-|
|<font color=green>綠色</font><br>{% inlineImg https://i.imgur.com/hpy8ddI.png 48px %}|15|[固有] [及時閃避] 成功時，7秒後有30%機率再次發動 [及時閃避] 成功時效果

<!-- endtab -->

<!-- tab 巴力團隊副本-->

基礎能力

|晶片|可裝備部位|效果|
|:-:|:-:|:-:|
|<font color=purple>紫色</font><br>{% inlineImg https://i.imgur.com/MmZ5aXH.png 48px %}|護盾、接收器、模組|物理/魔法爆擊傷害10%
|<font color=red>完美</font><font color=purple>紫色</font><br>{% inlineImg https://i.imgur.com/MmZ5aXH.png 48px %}|護盾、接收器、模組|物理/魔法爆擊傷害21%
|<font color=green>綠色</font><br>{% inlineImg https://i.imgur.com/gb7JoZa.png 48px %}|圓盤|物理/魔法爆擊傷害100%
|<font color=red>完美</font><font color=green>綠色</font><br>{% inlineImg https://i.imgur.com/gb7JoZa.png 48px %}|圓盤|物理/魔法爆擊傷害120%

超頻額外能力

|晶片|額外能力所需超頻等級|效果|
|:-:|:-:|:-|
|<font color=purple>紫色</font><br>{% inlineImg https://i.imgur.com/MmZ5aXH.png 48px %}|15|<font color=red>[唯一]</font>處於負面效果[黑暗]時物理/魔法攻擊+500
|<font color=red>完美</font><font color=purple>紫色</font><br>{% inlineImg https://i.imgur.com/MmZ5aXH.png 48px %}|0|<font color=red>[唯一]</font>處於負面效果[黑暗]時物理/魔法攻擊+500
|<font color=green>綠色</font><br>{% inlineImg https://i.imgur.com/gb7JoZa.png 48px %}|0|-
|<font color=red>完美</font><font color=green>綠色</font><br>{% inlineImg https://i.imgur.com/gb7JoZa.png 48px %}|0|-

<!-- endtab -->

<!-- tab 白牙號車站-->

基礎能力

|晶片|可裝備部位|效果|
|:-:|:-:|:-:|
|<font color=#888>白色</font>{% inlineImg https://i.imgur.com/L7klz9j.png 48px %}|護盾、接收器、模組|物理/魔法暴擊傷害 +10%|
|<font color=red>紅色</font>{% inlineImg https://i.imgur.com/PpdjHSO.png 48px %}|護盾、接收器、模組|物理/魔法暴擊傷害 +10%|
|<font color=red>完美</font><font color=#888>白色</font>{% inlineImg https://i.imgur.com/L7klz9j.png 48px %}|護盾、接收器、模組|物理/魔法暴擊傷害 +21%|
|<font color=red>完美</font><font color=red>紅色</font>{% inlineImg https://i.imgur.com/PpdjHSO.png 48px %}|護盾、接收器、模組|物理/魔法暴擊傷害 +21%|

超頻額外能力

|晶片|額外能力所需超頻等級|效果|
|:-:|:-:|:-|
|白色<br>{% inlineImg https://i.imgur.com/L7klz9j.png 48px %}|15| **[唯一]處於[光輝]狀態時，造成傷害增加15%** 
|紅色<br>{% inlineImg https://i.imgur.com/PpdjHSO.png 48px %}|15| **[唯一]處於[燒傷]狀態時，造成傷害增加15%** 
|**<font color=red>完美</font>白色**<br>{% inlineImg https://i.imgur.com/L7klz9j.png 48px %}|-| **[唯一]處於[光輝]狀態時，造成傷害增加15%** 
|**<font color=red>完美</font>紅色**<br>{% inlineImg https://i.imgur.com/PpdjHSO.png 48px %}|-| **[唯一]處於[燒傷]狀態時，造成傷害增加15%** 

- **<font color=red>[光輝]</font>受到傷害減少 30%**
- **<font color=red>[燒傷]</font>每秒 HP 減少 2%（不疊加）**

<!-- endtab -->

{% endtabs %}




<style>

  table {
    text-align: center;
    font-weight: bold;
	width: 80%;
  }
  .chipOC_exp table th,
  .chipOC_exp table td {
    height: 30px; /*统一每一行的默认高度*/
    border: 1px solid #dedede; /*内部边框样式*/
    padding: 0 10px; /*内边距*/
  }
  .chipOC_exp table th {
    font-weight: bold; /*加粗*/
    text-align: center !important; /*内容居中，加上 !important 避免被 Markdown 样式覆盖*/
    background: rgba(158,188,226,0.2); /*背景色*/
  }

  .chipOC_exp table tbody tr:nth-child(2n) {
    background: rgba(158,188,226,0.12);
  }

  .chipOC_exp table th {
    white-space: nowrap; /*表头内容强制在一行显示*/
  }

  .chipOC_exp table th:nth-of-type(1){
    width: 10%;
  }
  .chipOC_exp table th:nth-of-type(2){
    width: 10%;
  }

  .rainbow-text {
    background: linear-gradient(to left, violet, indigo, blue, green, #aa0, orange, red);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

</style>
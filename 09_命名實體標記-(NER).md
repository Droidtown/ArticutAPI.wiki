命名實體標記 (Named Entity Recognition, NER) 是許多 NLP 高階應用中會使用到的標記。Articut 原生支援數十種命名實體的辨識。為了方便理解與利用，以下列出其標記以及說明。

微軟亞洲研究院 (Microsoft Research Lab Asia, MSRA) 提出有 26 種命名實體標記 (Named Entity Recognition, NER) 和 Articut 的對比如下：

說明      |MSRA NER       | Articut NER                                                       | 說明
:---------|:--------------|:------------------------------------------------------------------|:----------
年紀      | AGE           | <ENTITY_num>六</ENTITY_num><ENTITY_noun>歲</ENTITY_noun>          |一個 num 再加一個 ENTITY 歲
量測值    | MEASURE       | <ENTITY_measurement>300坪</ENTITY_measurement>                    |在 measurement 裡的都是測量值
角度      | ANGLE         | <ENTITY_measurement>60度</ENTITY_measurement>                     |在 measurement 裡有「度」
容量      | CAPACTITY     | <ENTITY_measurement>20公升</ENTITY_measurement>                   |在 measurement 裡有「公升」或其它容量單位
分數      | FRACTION      | <ENTITY_measurement>九又三分之二</ENTITY_measurement>             |在 measurement 裡有「分之」
頻率      | FREQUENCY     | <ENTITY_measurement>8赫茲</ENTITY_measurement>                    |在 measurement 裡有「赫茲」這類頻率單位
長度      | LENGTH        | <ENTITY_measurement>30公分</ENTITY_measurement>                   |在 measurement 裡有「公分」這類長度單位
百分比    | PERCENT       | <ENTITY_measurement>百分之二</ENTITY_measurement>                 |在 measurement 中有「百分之」
比例      | RATE          | <ENTITY_measurement>5倍</ENTITY_measurement>                      |在 measurement 中有「倍」
速度      | SPEED         | <ENTITY_measurement>3馬赫</ENTITY_measurement>                    |在 measurement 中有速度單位，或是 measurement 後跟著時間
溫度      | TEMPERATURE   | <ENTITY_measurement>85℃</ENTITY_measurement>                     |在 measurement 中有溫度單位
重量      | WEIGHT        | <ENTITY_measurement>140KG</ENTITY_measurement>                    |在 measurement 中有重量單位
地點      | LOCATION      | \<LOCATION>臺灣<\/LOCATION>                                       |在 LOCATION 裡的即為地點
地區      | AREA          | <ENTITY_noun>馬路</ENTITY_noun><RANGE_locality>旁</RANGE_locality>|一個 ENTITY 後有 RANGE_locality 表示前面的 ENTITY 空間的上下左右內外附近
日期      | DATE          | <TIME_month>四月</TIME_month><TIME_day>七日</TIME_day>            |一個 month 再加一個 day
時間      | TIME          | <TIME_decade/year/season/month/week/day/justTime/holiday>         |在 TIME_ 的分類下有超過年的時間/年/季/月/週/日/短於一日的時間/假日。
時長      | DURATION      | <TIME_justtime>20分鐘</TIME_justtime>                             |可能為 justtime/day/week/month/season/year/decade，視時間長度而定
整數      | INTEGER       | <ENTITY_num>9'487 萬</ENTITY_num>                                 |在 num 裡，可兼容小數點、計位點和中文/阿拉伯數字夾雜及空格
小數      | DECIMAL       | <ENTITY_num>3.14</ENTITY_num>                                     |內含小數點的 num
序數      | ORDINAL       | <ENTITY_DetPhrase>第四百名</ENTITY_DetPhrase>                     |在 DetPhrase 中有「第」
金額      | MONEY         | <KNOWLEDGE_currency>2千元</KNOWLEDGE_currency>                    |在 currency 裡的都是金額
人        | PERSON        | <ENTITY_person>吳啟剛</ENTITY_person>                             |在 person 裡的即為人名
組織      | ORGANIZATION  | <UserDefined>美國在台協會</UserDefined>                           |透過外部字典處理
電話      | PHONE         | <無>                                                              |各地區格式不同，建議利用 regex 處理
郵遞區號  | POSTALCODE    | <無>                                                              |各地區格式不同，建議字典處理
網址      | WWW           | <KNOWLEDGE_url>https://github.com/Droidtown</KNOWLEDGE_url>       |在 KNOWLEDGE_url 中的即為網址

除了上述的 26 種外，Articut 另外還有幾種是 MSRA 沒有的：

說明      | Articut NER                                               | 說明
:---------|:----------------------------------------------------------|:----------
化學      | <KNOWLEDGE_chemical>氯化鉀</KNOWLEDGE_chemical>           |在 KNOWLEDGE_chemical 裡的即為化學物質
景點      | <KNOWLEDGE_place>原野牧場</KNOWLEDGE_place>               |在 KNOWLEDGE_place 裡的即為政府開放資料中的景點
WikiData  | <KNOWLEDGE_wikiData>條紋小頭擬步行蟲</KNOWLEDGE_wikiData> |在 KNOWLEDGE_wikiData 裡的即為收錄於 WikiData 中的條目。特別適用於文本中有許多昆蟲生物名稱時使用。
代名詞    | <ENTITY_pronoun>他</ENTITY_pronoun>                       |在 pronoun 中的即為代名詞
顏色      | <MODIFIER_color>紫紅色</MODIFIER_color>                   |在 color 中的即為顏色 
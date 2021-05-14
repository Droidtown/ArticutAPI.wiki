名詞 (Noun/Entity) 是指語言中描述物品的詞彙。在絕大多數的 NLP 任務中，動詞和名詞兩者就可扮演相當有效的文本特徵詞。

### 輸入要分析的句子字串 "你計劃過地球人類補完計劃"

```python
from ArticutAPI import Articut
from pprint import pprint
username = "" #這裡填入您在 https://api.droidtown.co 使用的帳號 email。若使用空字串，則預設使用每小時 2000 字的公用額度。
apikey   = "" #這裡填入您在 https://api.droidtown.co 登入後取得的 api Key。若使用空字串，則預設使用每小時 2000 字的公用額度。
articut = Articut(username, apikey)

inputSTR = "你計劃過地球人類補完計劃"
resultDICT = articut.parse(inputSTR)
pprint(resultDICT["result_pos"])
```
### 列出所有的 noun word

```python
nounStemLIST = articut.getNounStemLIST(resultDICT)
pprint(nounStemLIST)
```

### 輸出結果如下
```python
[[(88, 90, '人類'), (138, 140, '計劃')]]
```
注意！原輸入的句子裡有兩個「計劃」，第一個出現的是**動詞**的計劃，第二個出現的是**名詞**的計劃。而 Articut 是可以正確地抓出，只有位在字串位置索引第 138~1440 的這個「計劃」(即第二個「計劃」)才是名詞。因此 **.getNounStemLIST()** 才會把名詞抓出來。

另一個範例[04_列出所有的動詞 (Verb)](https://github.com/Droidtown/ArticutAPI/wiki/04_%E5%88%97%E5%87%BA%E6%89%80%E6%9C%89%E7%9A%84%E5%8B%95%E8%A9%9E-(Verb))中的結果互相比較，即可發現 Articut 對詞性變化 (又稱為「轉品」) 的計算表現非常優秀。

輸出結果的結構，對應輸入的每一個句子的結構。  
```
[ ##### 最外層的 list 對應「輸入」  
    [ ##### 第二層的 list 對應「第幾句」。例如第一個 list 表示是輸入的「第一句」    
        (88, 90, '人類'), ##### 第三層的 tuple 其結構為 (詞彙開始索引, 詞彙結束索引, 詞彙)   
        (138, 140, '計劃')  
    ]  
]
```
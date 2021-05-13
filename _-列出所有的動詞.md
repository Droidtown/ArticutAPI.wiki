#列出所有的 verb word. (動詞)


動詞 (Verb) 是指語言中描述動作的詞彙。在絕大多數的 NLP 任務中，動詞和名詞兩者就可扮演相當有效的文本特徵詞。

### 輸入要分析的句子字串「你計劃過地球人類補完計劃"

```python
from ArticutAPI import Articut
from pprint import pprint
username = "" #這裡填入您在 https://api.droidtown.co 使用的帳號 email。若使用空字串，則預設使用每小時 2000 字的公用額度。
apikey   = "" #這裡填入您在 https://api.droidtown.co 登入後取得的 api Key。若使用空字串，則預設使用每小時 2000 字的公用額度。
articut = Articut(username, apikey)

inputSTR = "你計劃過地球人類補完計劃"
resultDICT = articut.parse(inputSTR)
pprint(result["result_pos"])
```
### 列出所有的 content word

```python
verbStemLIST = articut.getVerbStemLIST(resultDICT)
pprint(verbStemLIST)
```

### 輸出結果如下
```python
[[(177, 179, "計劃"), (144, 145, "補"), (116, 118, "人類"), (47, 49, "計劃")]]
```

輸出結果的結構，對應輸入的每一個句子的結構。  
```
[ ##### 最外層的 list 對應「輸入」  
    [ ##### 第二層的 list 對應「第幾句」。例如第一個 list 表示是輸入的「第一句」    
        (177, 179, "計劃"), ##### 第三層的 tuple 其結構為 (詞彙開始索引, 詞彙結束索引, 詞彙)   
        (144, 145, "補"),  
        (116, 118, "人類"),  
        (47, 49, "計劃")  
    ]  
]
```
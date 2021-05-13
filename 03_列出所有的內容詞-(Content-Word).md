內容詞 (Content Word) 是指語言中「動詞」、「名詞」、「形容詞」與「副詞」這類語意資訊含量較高的詞彙。一般可以把「取得內容詞」的步驟，視為執行中文 NLP 任務時，類似處理西方語系文字裡的「去除停用詞 (Stop Words Removal)」的過程。

### 輸入要分析的句子字串「你計劃過地球人類補完計劃"

```python
inputSTR = "你計劃過地球人類補完計劃"
result = articut.parse(inputSTR, level="lv1")
pprint(result["result_pos"])
```
### 列出所有的 content word.

```python
contentWordLIST = articut.getContentWordLIST(result)
pprint(contentWordLIST)
```


## 掠漏

### 詔安腔訓練了好幾次，合成的聲音好像都不太好

1. 先檢查第1步、第2步音檔，看音質hó-bái（好壞）。若> > 有問題，去教育部申請新音檔。
1. 檢查成果kah第2步音檔，看音質有sîng（像）--bô。若有問題，檢查第3步程式`dataset.pkl`。
    * `dataset.pkl`tī [tshamsoo/preprocess-tacotron.py](https://github.com/i3thuan5/SuiSiann-HunLian/blob/master/fatchord-WaveRNN/tshamsoo/preprocess-tacotron.py#L124)匯出，匯出前`print()`出--來。
1. 若是文字輸入kah唸--ê bô-kâng（不一樣），檢查第3步程式`text_dict.pkl`，確定辭典正確。
    * `text_dict.pkl`tī [tshamsoo/preprocess-tacotron.py](https://github.com/i3thuan5/SuiSiann-HunLian/blob/103937ba78f9b38eb67a1a35f1111ac6f06a659f/fatchord-WaveRNN/tshamsoo/preprocess-tacotron.py#L146)匯出，匯出前`print()`出--來。


### 語音合成的句子太長，後面的聲音就怪怪的，請問要怎麼解決？

因為Tacotron技術限制，長句合成會有問題，所以先用標點符號切開，合成後才接做伙就好
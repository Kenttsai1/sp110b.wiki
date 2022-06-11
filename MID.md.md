## 說明
```
並非原創，報告內容皆參考網路，下面有來源
```

# 程式碼
```
#抓取你想要爬蟲的網頁的原始碼
import urllib.request as req
print("請輸入想知道的賽季積分分布(6~8)",end=":")
seasons=str(input())
url="https://www.ea.com/zh-tw/games/apex-legends/news/season-"+seasons+"-ranked"
#建立一個request物件,附加Request Headers的資訊(為了模擬使用者進入網站)
request=req.Request(url, headers={
    "User-Agent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/86.0.4240.111 Safari/537.36"
})#(User-Agent取得步驟:用chorm開啟網站->點開右上角的三個點點->更多工具->開發人員工具->選擇network->讓網頁重重新整理->選擇最上面的檔案點進去->
#滑到下面找到User-Agent)

with req.urlopen(request) as response:#利用request物件開啟網站
    data=response.read().decode("utf-8")

import bs4#載入beautifulsoup4

#解析原始碼並擷取每篇文章標題
root=bs4.BeautifulSoup(data,"html.parser")#使用beautifulsoup解析HTML格式

datas=root.find_all("b")#搜尋全部含有b標籤的地方
lists=[]
for title in datas:
    if title.string.find('%')!=-1: #將title內含有"%"的字串提出
        lists.append(title.string[0:title.string.find('%')])
        print(title.string)
lists=list(map(float,lists))


#第一步: 建立資料
age = 'Bronze', 'Silver', 'Gold', 'Platinum', 'Diamond', 'Master&Predator'
counts = lists
colors = ['tan', 'Silver', 'Gold', 'turquoise', 'aqua', 'crimson']
# matplotlib套件顏色列表
# https://matplotlib.org/tutorials/colors/colors.html

#第二步: 載入matplotlib繪圖程式套件:
import matplotlib.pyplot as plt

#第三步: 繪圖
patches, texts = plt.pie(counts, colors = colors, shadow = True, startangle = 90)
plt.legend(patches, age, loc = "best")
plt.axis('equal')
plt.tight_layout()
plt.show()
```



# 簡介
```
用戶端(Client)程式：凡是向伺服端程式提出要求者，都算是用戶端程式。

伺服器(Server)程式：凡是回應用戶端程式的要求，或是說對用戶端程式"提供服務"的程式，都稱為伺服器程式。

Client / Server 網路

Client/Server 網路有一些電腦專門是用來管理個網路和處理 client 的請求﹐我們稱之為 "伺服器" (Server)﹔相對而言，client 電腦都有能力處理自己的電腦運算﹐但卻往往是提出服務請求的機器。

一般在比較大型的辦公室裡面﹐使用的都是 Client/Server 網路架構。

相 對於 Peer/Peer 網路﹐Client/Server 網路可以提供更好的集中管理和控制﹐同時在擴展能力上也比較強﹐(雖然 P/P 網路也容易擴展﹐但如果超過 50 台電腦就不那麼好玩了)。或許 C/S 網路最討好的地方是能夠提供嚴謹和更充份的網路安全服務﹐而避免了沒有經過批准的連線。

大多數 C/S 網路使用者必須先輸入使用者名稱(ID)和密碼(password)才能連接網路﹐ID 和 password 永遠是一對的。當使用者繼續嘗試使用到網路服務(如檔案﹐程式)的時候﹐不同的 ID 所擁有的權限是不同的﹐比如﹕有些只能讀取﹐有些則可以修改﹐有些甚至可以刪除和建立。

```

### 資料來源
```
https://sls.weco.net/blog/r9858788/05-jan-2007/364
```
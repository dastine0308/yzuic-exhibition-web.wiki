### 用 SSH 金鑰下載 Repository 
##### 一般只有第一次會使 clone 載下整個 Repository, 後來一般都使用 pull 較節約效能
```
$ git clone <SSH 網址>
```

### 建立branch
```
$ git branch <branch名字>
```

### 切換 branch
```
$ git checkout <branch名字>
```
## 

## 更新遠端的內容
### 將最新的更改內容下載至本機端(自己的電腦) 
```
$ git pull
```
or
```
$ git pull origin <branch名稱>
```

### 在本機端(自己的電腦)把修改的檔案 加入版本控制
```
$ git add <檔案名稱>

只加入一個檔案
```
or
```
$ git add .

加入所有檔案
```

### 在本機端(自己的電腦) commit
##### 一定要先 git add 之後才可以打 git commit 指令
```
$ git commit "<要備註的訊息>"
```

### 上傳至遠端 (Github)
```
$ git push
```
or
```
$ git push origin <branch名稱>

上傳 branch
```

## 合併分支
### 切換 branch
```
$ git checkout <合併目的地的分支>
```

### 執行 git merge
```
$ git merge <要合併的 branch 名稱>
```



### 參考資料
[ 新手專用的git常用指令](https://ithelp.ithome.com.tw/articles/10156301)

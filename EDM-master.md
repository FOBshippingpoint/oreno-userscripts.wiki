# EDM master

## 安裝

首先裝腳本管理器至瀏覽器。

- Chrome: https://chrome.google.com/webstore/detail/violentmonkey/jinjaccalgkegednnccohejagnlnfdag
- Safari (沒試過): https://apps.apple.com/us/app/userscripts/id1463298887

再來前往[連結](https://github.com/FOBshippingpoint/oreno-userscripts/raw/main/EDM-master/EDM_master.user.js)安裝腳本，畫面長這樣：

![圖片](https://user-images.githubusercontent.com/60565355/226582205-88e28999-0c3d-4908-bf54-a4d22937e1a6.png)

## 使用

開啟一個系所網頁，會看到小幫手指出師資的頁面連結。

![圖片](https://user-images.githubusercontent.com/60565355/226582934-c2fca6a6-bec0-47b5-bb8c-9c69af2300af.png)

回到 Excel 複製要搜尋的教授

![圖片](https://user-images.githubusercontent.com/60565355/226583762-c6916447-9fa0-42f9-9f78-9b7fd68d8fc2.png)

直接貼上到搜尋欄

![圖片](https://user-images.githubusercontent.com/60565355/226584089-90d74283-10bf-4838-8913-39e18d8ca543.png)

可以確認搜尋結果，分成上表你搜尋的教授；下表新進教授。職等和信箱是以姓名為基準計算最接近的值（DOM），所以有時候會配對錯誤，記得點擊搜尋結果的姓名移到該教授處檢查。

![圖片](https://user-images.githubusercontent.com/60565355/226584923-d5cce33c-4b63-4a61-9bd0-7b4085458d24.png)

![圖片](https://user-images.githubusercontent.com/60565355/226585930-33138795-fcb3-4166-b624-3a84fa5022f1.png)

表格內的輸入框可以修改值，修正完成後可以按下複製已有教師/複製新進教師，直接貼上 Excel 即可。

![圖片](https://user-images.githubusercontent.com/60565355/226586516-6631c54c-6ac8-45e8-b7e8-f23529eba209.png)

### 微調

有一些網頁會延遲載入教授清單，這時候可以開啟設定，調整延遲時間。

![圖片](https://user-images.githubusercontent.com/60565355/226587225-40be3160-6b33-4025-a85d-4e476136fb80.png)

職等有時候會抓錯位置，可以調整職等起始位置

![圖片](https://user-images.githubusercontent.com/60565355/226595880-f6023a1d-6158-4f0d-aa5c-533ad85cd7cf.png)

![圖片](https://user-images.githubusercontent.com/60565355/226593062-96caeee9-42a9-4868-95b3-c445a28835f8.png)

標記名字的方式是靠「姓氏」，所以如果教授沒標註出來，很可能是因為該姓氏沒有在列表內，可在設定的姓氏列表補上。

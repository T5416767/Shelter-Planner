# Shelter-Planner
「防災新識界」
(原名：防災識安所：避難所規劃)

An interactive digital project that digitizes the disaster shelter planning course for Disaster Prevention Specialists, designed to serve as supplementary digital learning material for their training courses.

防災士避難所規劃課程數位化的互動作品，目標成為防災士培訓課程中輔助上課的數位教材。

## 製作團隊
大同大學第16屆第11組專題
- 組員：陳彥廷、蔣誠以、蔣誠可、李哲安
- 指導老師：(待填)
- Notion網頁：(待填或暫不公開)

## 技術
- Unity 6（6000.4.10f1）・WebGL ・ Blender/Three.js（場景模型建模）
- Claude程式編寫協助

## 素材與授權
- 人物模型：[Low Poly People](https://assetstore.unity.com/packages/slug/274814) by David Jalbert（Unity Asset Store，Standard Unity Asset Store EULA）
- 字型：[jf open 粉圓](https://github.com/justfont/open-huninn-font)、[注音粉圓（bpmfvs）](https://github.com/ButTaiwan/bpmfvs)，SIL Open Font License 1.1
- 背景音樂：原創生成音樂
- 開場介紹與防災小知識：照片候選清單（下載原圖、確認授權用）
大槌町空拍：https://commons.wikimedia.org/wiki/File:US_Navy_110315-N-5503T-307_An_aerial_view_of_damage_to_Otsuchi,_Japan,_after_a_9.0_magnitude_earthquake_and_subsequent_tsunami_devastated_the_area_in_northern_Japan.jpg
氣仙沼空拍：https://commons.wikimedia.org/wiki/File:An_aerial_view_of_tsunami_damage_in_an_area_north_of_Sendai,_Japan,_taken_from_a_U.S._Navy_helicopter.jpg
鎌倉津波避難標示：https://commons.wikimedia.org/wiki/File:Tsunami_evacuation_route_sign_on_the_road,_Kamakura,_2016.jpg
橫須賀避難路牌：https://commons.wikimedia.org/wiki/File:CFAY_Tsunami_Evacuation_Signs_(9787594).jpg
人龍傳遞物資：https://commons.wikimedia.org/wiki/File:US_Navy_110320-N-OB360-148_Marines_and_Japanese_citizens_form_a_chain_near_an_evacuation_center_in_Northern_Japan_to_move_relief_supplies_from_a_CH.jpg
直升機運送物資：https://commons.wikimedia.org/wiki/File:Helicopter_provides_supplies_for_the_USS_Blue_Ridge%27s_support_of_relief_efforts_in_Japan_following_earthquake.jpg
神戶倒塌建築（1995）：https://commons.wikimedia.org/wiki/File:Hanshin-Awaji_earthquake_1995_336.jpg
倒塌的高速公路（內閣府）：https://commons.wikimedia.org/wiki/File:阪神大震災で倒壊した高速道路.jpg
八島中學體育館：https://commons.wikimedia.org/wiki/File:Yashima_Junior_High_School_small_gym.jpg
車城國小避難處所標示：https://commons.wikimedia.org/wiki/File:Checheng_Taiwan_Checheng-Elementary-School-03.jpg
花蓮中華國小帳篷：https://commons.wikimedia.org/wiki/File:2024年4月4日行政院長陳建仁關心中華國小民眾收容安置情形_4.jpg
印旛明誠高中體育館：https://commons.wikimedia.org/wiki/File:Gymnasium_of_Inba_Meisei_High_School.jpg
平溪市民活動中心標示：https://commons.wikimedia.org/wiki/File:Evacuation_Shelter_sign_on_Pingxi_Civic_Center_20190908.jpg
授權條款連結
CC BY 3.0：https://creativecommons.org/licenses/by/3.0/deed.zh-hant
CC BY-SA 3.0：https://creativecommons.org/licenses/by-sa/3.0/deed.zh-hant
CC BY-SA 4.0：https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hant
台灣政府資料開放授權條款第 1 版：https://data.gov.tw/license
日本政府標準利用規約 2.0（內閣府）：https://www.cao.go.jp/notice/rule.html

## 從1.1.0到2.0的更新與修正項目
- 新手教學變成初次不可跳過
- 修正新手教學裡的帳篷提示問題
- 調整新手教學文字量
- 調整行為機制介面與文字量
- 補上開場介紹與防災小知識圖片

## 從2.0到2.1的更新與修正項目
- 開場介紹前新增使用者身分詢問：國小學童（可開注音）、國中高中大學生、中老年人（可放大字體）、防災士（上課用可跳過並關閉新手教學）
- 選擇場景在完成第一輪體驗前鎖定；重設進度與成就時會一併重設身分詢問
- 進入場景統一為北方朝上的視角，新增指南針與地面東南西北標示
- 新增居民入口標示（位置固定、不可調整），並在新手教學中說明
- 規劃內容改為三頁：時間軸、收容對象（男性與女性單身者圖文說明）、居民特質大圖
- 每位居民的特質數量改為 0～2 個
- 女性居民加上長髮與裙子；介面改用廁所男女符號區分，不再用藍粉顏色
- 字體與介面放大（提示訊息、物件詳細資訊、入住名單等）
- 新手教學：開始擺放物件時對話框會淡出，擺好或完成該步驟後重新出現；新增「點選報到桌」與「查看入住名單」引導；刪除居民特質說明
- 報到桌被擋住時，居民會在避難所外遊蕩，不再站著乾等

- ## 2.1 後續更新
- 新增前置教學路線圖（第 1 章）：1-1 基本操作、1-2 報到桌、1-3 安排工作人員、1-4 帳篷與屏風、1-5 物資箱與垃圾桶、1-6 劃區，最後到 1-7 禮堂
- 路線圖改名「選擇章節」，字體放大、更換關卡圖示，詳細資訊改為該關一開始的預覽畫面（不提示解法）
- 場景改為 40×20 公尺的學校禮堂（講台、男女廁所＋淋浴、親子無障礙廁所），新增小倉庫練習場景、屋頂與室內燈
- 新增劃區：單身男區、單身女區、溫馨關懷區、物資區、報到區、多功能區、工作人員休息＆會議室；居民先走到自己的分區再找帳篷
- 帳篷不再分男女：放在單身男區就給男性住、單身女區就給女性住
- 屏風改為擋住男女帳篷之間的視線（不再以距離判斷）
- 新增工作人員（禮堂 4 人分早晚班）：報到桌要有工作人員顧著才能報到；按住場上的工作人員拖到報到桌安排崗位；其他人待命補位、帶迷路的居民；供餐時協助發放物資；會輪流吃飯、休息並開交接會議
- 避難所管理面板新增【入住名單】【工作人員】按鈕
- 新手教學：對話框不擋介面、可在【畫面設定】隱藏；禮堂改為「操作總複習」，前置教學全部完成後可跳過；前置教學未完成時進禮堂會先詢問，教學不可跳過（防災士上課模式除外）
- 行為紀錄：物件附近擠成一團時，會記錄「某物件在某區造成阻塞」
- 過關畫面改為操作截圖＋簡短說明；規劃內容新增工作人員頁，學童模式文字更簡單、開注音時不超出框
- 新增「行動不便」居民（使用無障礙廁所）、行為紀錄重播
- 物件預設朝向居民入口；畫面設定可隱藏介面與各種場地標示
- 修正：音效音量不再影響背景音樂

- ## 從2.1到2.2的更新與修正項目

- 帳篷加上門與行軍床：居民進帳篷會關門、躺床睡覺，起床再開門；鏡頭拉近時帳篷外殼半透明。
- 介面樣式 A/B/C（含新圖示與樣式預覽）；非預設樣式改用灰色攝影棚背景；設定新增介面配色（測試中，三組配色＋預覽，不儲存）。
- 分區名稱改畫在地板上，跟屋頂一樣，鏡頭拉近時逐漸消失；樣式 A/B 的分區標註放在避難所外，以引線連回分區。
- 劃區判定改為碰到就算，可同時屬於多區；畫筆預設 2x2（可切換 1x1、3x3）；新增劃區管理（依分區、依物件）。
- 工作人員帶迷路居民時走在前面，遇到窄走道讓居民自己走進去；在報到桌崗位上會坐在椅子上。
- 女性裙子貼合腰部；男女帳篷圖示重畫，女性圖示的裙子加大。
- 新手教學改為吉祥物＋對話泡泡＋跳動箭頭，文字縮短。
- 匿名遊玩紀錄上傳（Supabase）：每關結束記一筆，包含身分、關卡、是否過關、遊玩秒數、滿意度、評等、問題數、裝置、過關後重玩次數、匿名裝置代號。
- 重設成就與進度時，字體大小與注音也一併恢復預設，設定頁立即更新。
- 修正：最後檢討按【行為紀錄】後無法進入防災小知識。
- 耐久測試：網頁版連續 10 位玩家不重新整理（約 25 分鐘），記憶體穩定、無錯誤。
- 說明、設定與網頁載入畫面中的「手機」字樣改為「平板」。
- 縮短網頁載入時間：圖片、字型與程式檔瘦身（下載量約減少一半）。
- 結算改用避難所 SOP 評分：總分 = 平均滿意度 60% ＋ SOP 項目得分率 40%（睡眠空間、寢區分配、隱私隔間、安靜、通道寬度、垃圾處理、報到位置、物資發放、工作人員、動線等），結果畫面新增【SOP 評分明細】。
- 標題畫面新增【自由規劃模式】：可自訂地圖（學校禮堂／小倉庫）、各物件上限、居民與工作人員人數、模擬天數（1～3 天）、每階段時數（2～12 小時），以及是否開啟居民特質與突發事件；設定會保存。
- 新增突發事件（只在自由規劃模式出現，可勾選、可調頻率）：餘震疏散、停電、腸胃炎群聚、居民走失、臨時增加避難者、物資延遲、寒流；發生時跳出通知，並寫進行為紀錄。
- 第 1 章（1-1～1-7）隱藏居民特質：規劃內容與新手教學不再出現特質說明；1-4 目標改為全員入住且帳篷都有屏風隔開。
- 暫停選單新增【教學指南】：依分類（基本操作、物件、分區、居民、工作人員、場地設施、結算評分等）以圖文百科方式說明所有元素。
- 自由規劃選擇沒有工作人員時，報到桌改為自助報到；多天模擬時晚上 22:00 直接跳到隔天 10:00。
  
## 2.2 後續更新
- 開始畫面新增【製作名單】按鈕
- 修正：新增自由規劃模式後，開始畫面第 4 個按鈕被【設定】蓋住

## 從2.2到3.0的更新與修正項目
- 作品更名為「防災新識界」（防災士避難所規劃教學模擬），新 LOGO；開始畫面改為白邊貼紙風格的大按鈕
- 新增第 2 章教學單元（小倉庫）：2-1 佈告欄與迷路居民、2-2 熱心度與互助、2-3 老人族群、2-4 家庭族群、2-5 突發事件，最後到 2-6 活動中心
- 第 2 章在完成第 1 章【1-7 禮堂】後才會解鎖（選擇「防災士」身分時全部開放）；禮堂、活動中心過關後在路線圖上顯示「已完成」
- 新場景「活動中心」：兩層樓建築，可切換 1F／2F／整棟外觀（也可用 PageUp／PageDown），拉近時牆壁變透明；一、二樓都有天花板室內燈
- 迷路機制：剛報到的居民可能找不到分區，會去看佈告欄、找工作人員或在附近遊蕩；頭上會出現擔心或想到了的圖示
- 居民熱心度與互助
- 家庭與長者：家庭 2～4 人一起抵達、報到、行動，住家庭區的家庭帳篷；長者白髮、有的走得慢或容易迷路；小孩較矮、愛到處跑；大人陪小孩、長者上廁所，性別不同時由同性別工作人員陪同
- 劃區新增【家庭區】；單身長者優先住溫馨關懷區
- 新增睡袋、佈告欄
- 自由規劃模式：新增活動中心地圖、「家庭與長者」開關；設定畫面重新排版
- 吉祥物：13 種表情，教學每一步都配上表情；開始畫面的吉祥物可以互動（滑鼠移上去換表情、點一下說「你知道嗎？」、「體驗提示」或「設定提示」、拖曳會搖晃、搖太久會頭暈）
- 新手教學：吉祥物和對話框會自動避開要操作的地方、箭頭和按鈕；注音模式自動換行，不會只剩一兩個字掉到下一行
- 1-4 過關畫面新增防災小知識：避難所的帳篷為什麼有上限
- 垃圾桶改為不會滿
- 修正：工作人員帶路時互相等待、物資箱前人潮推擠，造成居民卡在原地
- 修正：工作人員不再出現在帳篷裡面
- 修正：路線圖連線不再中途斷掉

版本 3.0（期末-功能凍結中） / 更新日期：2026/12/21

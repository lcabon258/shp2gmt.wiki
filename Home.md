# shp2gmt：讀取 ESRI shape檔並轉換為 gmt (psxy) 格式。
## 目的：將 shapefile 中的形狀提取並轉換為 gmt psxy 支援格式之文件。

## 需求：
* Python 2.7 或 3.X，目前以Python 3.5 測試以及開發。
* pyshp ([官方 github](https://github.com/GeospatialPython/pyshp)) 1.2.11

## 使用方式：
1. 開啟 cmd.exe（命令提示字元）/Terminal.app（終端機.app）
2. 鍵入以下指令：`python shp2gmt.py ./Input.shp`
    * 在 Mac 或 Linux 下，可能需要使用 python3 指令。
    * ./Input.shp 代換為欲讀取 shapefile 完整路徑。
3. 執行中需要使用者選擇 Field 領域與 Field Content，如下所示：  

_The given shapefile contains the following fields:    
[1] AREA  
[2] PERIMETER  
[3] C69A1PL  
[4] C69A1PL_ID  
[5] DATA_ID  
[6] CODE  
[7] AGE_CODE  
[8] AGE_C  
[9] AGE_E  
[10] ST_C  
[11] ST_E  
[12] ABBREV  
[13] CHAR_C  
[14] CHAR_E  
[15] MAP_ID  
[16] LAYER_ID  
Please select one field from above.  
Input "id" instead of the name of the field.  
Your selection >>>_
  
此時若想選擇「AGE_E」領域，請鍵入「`9`」
接著會請使用者選擇 Field Content ：  
  
_Your selection >>>9  
Selected field: AGE_E  
The specified field '['AGE_E', 'C', 50, 0]' has the following field  
[0] Holocene  
[1] Latest Middle - Late Miocene  
[2] Middle Miocene  
[3] Late Miocene - Pleistocene  
[4] Pleistocene  
[5] Early Pliocene - Early Pleistocene  
Please use the 'ID' to select your interested content of field or type 'all' to output all the data from shapefile.  
Your selection >>>_    
  
如果想只輸出 「Late Miocene - Pleistocene」資料，請鍵入「`3`」  
  
_Your selection >>>3  
Selected field content:Late Miocene - Pleistocene  
GMT file saved to:  
./Input.shp.gmt_    
  
4. 請至 shapefile 旁找到「.gmt」檔案即是輸出的檔案。  
  
## 作者
Sun ChengWei 2017 @ National Taiwan University  
Contact : r05224123\<at\>ntu.edu.tw  

## 附錄
* GMT psxy 文件格式:
    * 每欄為一點，以空白分隔的 X 與 Y 座標。
    * 線的分隔：使用大括號「>」，後方可以是註解或是 gmt 的格式設定參數，如：`-W1p,black,solid`  

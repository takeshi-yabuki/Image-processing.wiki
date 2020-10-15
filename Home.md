## ヒストグラム

* 量子化の階調毎に、画像の輝度値、カラー値がどれくらいあるか  
* 16 x 16 = 256 (0-255) モノクロ　RGBなど
* カラーからグレースケールに変換する場合、一番影響があるのはG（緑）の値

````python
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('home.jpg')
color = ('b','g','r')
for i,col in enumerate(color):
    histr = cv2.calcHist([img],[i],None,[256],[0,256])
    plt.plot(histr,color = col)
    plt.xlim([0,256])
plt.show()
````

## ヒストグラムと統計量
* 人、風景、文字などは、それぞれヒストグラムが異なる
* 同じ対象の場合は、色相や画像の輝度の値の分布である程度画像が、推測できる
* 画像の解像度を変更しても、特徴量は同じ傾向にあり、回転、移動を加えても同じ値である
* 人間の目は、G（緑）の波長領域が、良く見える

## モーションブラー
* シャッタースピードに依存

Vertical
Horizontal
````python
import cv2 
import numpy as np 
  
img = cv2.imread('car.jpg') 
  
# Specify the kernel size. 
# The greater the size, the more the motion. 
kernel_size = 30
  
# Create the vertical kernel. 
kernel_v = np.zeros((kernel_size, kernel_size)) 
  
# Create a copy of the same for creating the horizontal kernel. 
kernel_h = np.copy(kernel_v) 
  
# Fill the middle row with ones. 
kernel_v[:, int((kernel_size - 1)/2)] = np.ones(kernel_size) 
kernel_h[int((kernel_size - 1)/2), :] = np.ones(kernel_size) 
  
# Normalize. 
kernel_v /= kernel_size 
kernel_h /= kernel_size 
  
# Apply the vertical kernel. 
vertical_mb = cv2.filter2D(img, -1, kernel_v) 
  
# Apply the horizontal kernel. 
horizonal_mb = cv2.filter2D(img, -1, kernel_h) 
  
# Save the outputs. 
cv2.imwrite('car_vertical.jpg', vertical_mb) 
cv2.imwrite('car_horizontal.jpg', horizonal_mb) 
````

## ゲイン
* 信号の増幅
ISO800

## ホワイトバランス
## 色温度

## ステレオビジョン

## 色相（Hue）
![hsv](https://user-images.githubusercontent.com/18392598/96094377-43685c80-0f08-11eb-91fb-17db4b72ee56.png)

````python
# coding:utf-8
import sys
import cv2
import numpy as np
from skimage import data
from skimage import io as skio
from matplotlib import pyplot as plt

if __name__ == '__main__':

    #img = data.astronaut()
    #h,w,c = img.shape
    #img = img[:,:h]
    #img = cv2.resize(img, (256, 256))
    #h,w,c = img.shape


    img_path = sys.argv[1]
    img = cv2.imread(img_path)
    img = cv2.resize(img, (256, 400))
    h,w,c = img.shape

    m = 4
    mm = 4**2

    imgs = []
    for i in range(mm):
        ang = int(i*(180//mm))
        print ang
        hsv = cv2.cvtColor(img, cv2.COLOR_RGB2HSV)
        hsv = hsv.astype(np.uint16) # uint8だと255以上で不定になるので型を変更
        hsv[:,:,0] = (hsv[:,:,0]+ang)%180
        hsv = hsv.astype(np.uint8) # 型を戻す
        dst = cv2.cvtColor(hsv, cv2.COLOR_HSV2RGB)
        imgs.append(dst)

    imgs = np.array(imgs)
    imgs = imgs.reshape(m,m,h,w,c)
    imgs = imgs.transpose(0,2,1,3,4)
    imgs = imgs.reshape(m*h,m*w,c)

    skio.imsave('hsv.png', imgs)
````

## 彩度(Saturation/Chroma)
![hsv](https://user-images.githubusercontent.com/18392598/96105977-9d235380-0f15-11eb-9469-91f8f7e54fc4.png)
## 明度(brightness/value/intensity)

## 明度と彩度の分類（トーン）
![knowledge_img_pccs08](https://user-images.githubusercontent.com/18392598/95575773-4677ce80-0a6a-11eb-823f-585424e083b8.jpg)

## 色相環

## 補色
![c1813ab8c63ec3e45d1576567faaf273-864x576](https://user-images.githubusercontent.com/18392598/95576031-b71eeb00-0a6a-11eb-905d-a34042966e63.jpg)

## コントラスト
* 画素値の幅

## トーンカーブ

## 明度調整

## ヒストグラムの平坦化

## ポスタリゼーション
画素値、閾値

## ソラリゼーション
露光

## 疑似カラー

## トーンマッピング

##インデックスカラー

* 1ビットカラー（2の1乗=2色） - モノクローム。通常、白と黒。初代Macintosh、Atari STなど
* 2ビットカラー（2の2乗=4色） - CGA（320×200ピクセル）。グレイスケールでは初期のNeXTstation、カラーでは初期のMacintosh、Atari STなど2ビット（4色）
* 3ビットカラー（2の3乗=8色） - ZX Spectrum、BBC Microなど、テレビ受像機を表示に使用する初期のホビーパソコン
* 4ビットカラー（2の4乗=16色） - EGA（640×350ピクセル）および VGA（640×480ピクセルモード）、Macintosh、Atari ST、コモドール64、Amstrad CPC
* 5ビットカラー（2の5乗=32色） - 初期の Amiga
* 6ビットカラー（2の6乗=64色）- Amigaの独自チップセットなど
* 8ビットカラー（2の8乗=256色）- 初期のUNIXワークステーション、VGAの低解像度モード、SVGA、Macintoshなど
* 12ビットカラー（2の12乗=4096色）- シリコングラフィックス社の一部システム、ネオジオ、NeXTstation、AmigaのHAMモード
* １６ビットカラー（65,536）High Color
* ２４ビットカラー（16,777,216）True Color 
* ３２ビットカラー（16,777,216）Full Color　２４ビットカラー ＋　8bit(透過)

# 限定色表示
- 均等量子化法.
- 頻度法.
- ハーフトーニング・ディザ法

# ディザ処理
- 誤差拡散法(Error Diffusion)
- 濃度パターン法
- Bayer型ディザ法

# ネガポジ反転

# アフィン変換
- 拡大 縮小 平行移動　回転
- 順変換と逆変換
- 補間

# 二値化
- 大津の二値化
- 多値化と二値化
- ラべリング

# 領域抽出法
- エッジ抽出
- コーナー検出
- テンプレートマッチング
- 線・円・形状抽出

# Mean Shift法
# Graph Cuts法
# Region Growing法

# ボロノイ図
# モーフィング
- クロスディゾルブ

# アフィン変換
# スプライン補間
# RBF (Radial Basis Function)

# マスク

# Image Analogy

# Blending

# Poisson Matting２

# Image Harmonization

# PIE

# 画像フォーマット
- 圧縮
- 可逆符号化
- 連長圧縮
- ハフマン符号化

# NPR(Non-Photorealistic Rendering)

# エッジ

# Bilateral

# 形態作用素
- Erosion(収縮):
- Dilation(膨張):
- Opening(穴あけ):
- Closing(穴埋め):
- Top Hat:
- Bottom Hat:

# HDRI

# SIFT & HOG

# k-means











 
 


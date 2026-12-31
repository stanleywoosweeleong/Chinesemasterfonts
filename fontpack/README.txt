SIX MASTERS BIBLE FONTS, version 2.1

desktop-ttf   install these on Windows or Mac (TTF)
web-woff2     smaller files for web apps (WOFF2)

FONT NAMES (as shown in font menus)
  YanZhenqing Bible   顏真卿聖經體   863 own characters, plus 232 by He Shaoji
  OuyangXun Bible     歐陽詢聖經體   527 own characters
  LiuGongquan Bible   柳公權聖經體   531 own characters
  ZhaoMengfu Bible    趙孟頫聖經體   695 own characters
  WangXizhi Bible     王羲之聖經體   547 own characters
  SuShi Bible         蘇軾聖經體   153 own characters

INSTALL
  Windows: select the six TTF files, right-click, Install. Restart Word.
  Mac: double-click each TTF file, Install.

WEB APP
  @font-face{font-family:"YanZhenqing Bible";src:url("YanZhenqing-Bible.woff2") format("woff2");font-display:swap}
  .verse{font-family:"YanZhenqing Bible","PingFang TC","Microsoft JhengHei",serif}
  Top to bottom: .verse{writing-mode:vertical-rl}

WHAT THE FONTS CONTAIN
  About 5,400 traditional characters: every character in the Chinese Union
  Version and everyday modern Chinese. Also Chinese punctuation, forms for
  vertical text, numbers 0-9, English letters and common signs.
  The numbers and letters are drawn to match; the masters never wrote them.
  NOT included: simplified characters and rare characters. A program shows
  those in another font. Change simplified text to traditional first.

WHERE THE CHARACTERS COME FROM
  own-characters.txt lists the characters taken from each master's own work.
  All others were assembled for this project from strokes and parts of the
  same sources, so they are not the master's own writing.

  Yan Zhenqing: Duobao Pagoda Stele, rubbing, Palace Museum, via Wikimedia Commons;
    Magu Shan Xiantan Ji, TB-1372. He Shaoji: album in Yan's style, TB-1328.
  Ouyang Xun: Jiucheng Palace inscription, TB-75; Huangfu Dan Stele, TB-1367.
  Liu Gongquan: Shence Army Stele and Xuanmi Pagoda Stele, rubbings.
  Zhao Mengfu: Epitaph of Zhang, handscroll, Palace Museum; Luoshen Fu, handscroll.
  Wang Xizhi: Preface to the Sacred Teaching, assembled from his writing in 672, TB-1364.
  Su Shi: Hanshi Tie; Biaozhong Temple Stele, TB-687.
  TB numbers: Tokyo National Museum, via ColBase (https://colbase.nich.go.jp/), modified.

  Letter and number shapes start from the Hershey fonts.
  Stroke positions were guided by Make Me a Hanzi (Arphic Public License) and
  CJKVI-IDS. Keep this file with the fonts when you share them.

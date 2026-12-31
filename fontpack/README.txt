SIX MASTER FONTS, version 2.9

desktop-ttf   install these on Windows or Mac (TTF)
web-woff2     smaller files for web apps (WOFF2)

FONT NAMES (as shown in font menus)
  YanZhenqing Master  顏真卿書體   839 own characters, plus 232 by He Shaoji
  OuyangXun Master    歐陽詢書體   498 own characters
  LiuGongquan Master  柳公權書體   500 own characters
  ZhaoMengfu Master   趙孟頫書體   692 own characters
  WangXizhi Master    王羲之書體   621 own characters
  SuShi Master        蘇軾書體   307 own characters, plus 9 by Wen Zhengming

INSTALL
  Windows: select the six TTF files, right-click, Install. Restart Word.
  Mac: double-click each TTF file, Install.

WEB APP
  @font-face{font-family:"YanZhenqing Master";src:url("YanZhenqing-Master.woff2") format("woff2");font-display:swap}
  .text{font-family:"YanZhenqing Master","PingFang TC","Microsoft JhengHei",serif}
  Top to bottom: .text{writing-mode:vertical-rl}

WHAT THE FONTS CONTAIN
  About 5,400 traditional characters: everyday modern Chinese and many
  characters from older books. Also Chinese punctuation, forms for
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
  Zhao Mengfu: colophon to Kuaixue Shiqing Tie, National Palace Museum, Taipei, open data, modified;
    Epitaph of Zhang, handscroll, Palace Museum; Luoshen Fu, handscroll.
  Wang Xizhi: Orchid Pavilion Preface (Lanting Xu), Tang tracing copy, Palace Museum; Timely Clearing
    After Snowfall (Kuaixue Shiqing Tie), Tang copy, National Palace Museum, Taipei, open data, modified;
    Preface to the Sacred Teaching, assembled from his writing in 672, TB-1364.
  Su Shi: Red Cliff Rhapsody (Chibi Fu), handscroll, National Palace Museum, Taipei, open data,
    modified; its first 36 characters were added by Wen Zhengming. Hanshi Tie; Biaozhong Temple Stele, TB-687.
  TB numbers: Tokyo National Museum, via ColBase (https://colbase.nich.go.jp/), modified.

  Letter and number shapes start from the Hershey fonts.
  Stroke positions were guided by Make Me a Hanzi (Arphic Public License) and
  CJKVI-IDS. Keep this file with the fonts when you share them.

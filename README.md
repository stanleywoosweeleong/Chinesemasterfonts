# 書法字體安裝 (Chinese Master Fonts)
https://stanleywoosweeleong.github.io/Chinesemasterfonts/

Six computer fonts made from the writing of 顏真卿, 歐陽詢, 柳公權, 趙孟頫, 王羲之 and 蘇軾, and a page that installs them on iPhone, Android and computers. The page also turns short text into a picture for WhatsApp. It is in traditional Chinese; simplified text typed there is changed to traditional.

**All six fonts in one download:** [fontpack/SixMasters-Bible-fonts.zip](fontpack/SixMasters-Bible-fonts.zip) (TTF for Windows and Mac, WOFF2 for web apps)

| Font | Name in Word | His own characters |
|---|---|---|
| YanZhenqing Bible | 顏真卿聖經體 | 863, plus 232 by 何紹基 |
| OuyangXun Bible | 歐陽詢聖經體 | 527 |
| LiuGongquan Bible | 柳公權聖經體 | 531 |
| ZhaoMengfu Bible | 趙孟頫聖經體 | 695 |
| WangXizhi Bible | 王羲之聖經體 | 547 |
| SuShi Bible | 蘇軾聖經體 | 153 |

Each font has about 5,400 traditional characters, Chinese punctuation, numbers and English letters. The rest of the characters were assembled from strokes and parts of the same master's works, so they are not his own writing. The numbers and letters are drawn to match. `fontpack/own-characters.txt` lists every original character, and `fontpack/README.txt` gives the sources and credits. Keep both with the fonts when you share them.

The fonts were made for [書法聖經](https://stanleywoosweeleong.github.io/ChineseBible/).

## Files
- `files/` the TTF fonts, and the iPhone profiles (`.mobileconfig`) made from them
- `fontpack/` the zip, its read-me and the list of original characters
- `fonts/`, `more/` web fonts used by 寫字成圖: Bible characters, then everyday characters, numbers and letters
- `src/` page, script and data. `python3 build.py` writes `index.html`, the profiles and `more/` (needs `fonttools`, `brotli`, `qrcode`)
- `s2t.js` opencc-js, simplified to traditional; licence in `s2t-LICENSE.txt`
- `sw.js` updates itself, no version to bump

**To change a font:** replace the TTF in `files/`, the WOFF2 in `fonts/` and the zip. Give the changed web font a new number (`ver` in `src/pens.json`, and the `-2` for `more/` in `build.py` and `src/page.html`). Then build. The profile IDs must stay the same, so that a new font replaces the old one on an iPhone.

# 2026-12-21，CTFHub Crypto 入门：六道新手题复盘（编码 → 换位 → 摩斯 → 数学）

> 一句话主题：不是学完密码学再做题，而是练"识别信号 → 选工具 → 验证"。

## 0. 背景
初赛前一周，6 道新手题覆盖：编码、栅栏、图形摩斯、exe 逆向数学。
共同问题：看到一道题，怎么判断它属于哪一类？

## 1. 六题速览（表格）

|     | 题目                                | 识别信号                                           | 类型             | flag                        |
| --- | --------------------------------- | ---------------------------------------------- | -------------- | --------------------------- |
| 01  | 2020-BJDCTF-Crypto-sign in        | 424a44 开头 = ASCII 的 hex                        | 十六进制转字符串       | BJD{We1c0me_t4_BJDCTF}      |
| 02  | 2018-网鼎杯-第3场-Crypto-Not_only_base | = 没有全部出现在末尾，即不仅有base，考虑栅栏                      | 栅栏密码 + base32  | flag{N0t_0NLy_b4sE32}       |
| 03  | 2016-第五届山东省网络安全竞赛-Crypto-栅栏解救     | 题目告知为栅栏密码                                      | 栅栏密码           | flag{rcg1fdlw15woql}        |
| 04  | 2020-网鼎杯-青龙组-Crypto-boom          | strings出flag{%s_%d%d%d_%lld}                   | 逆向 + 数学        | flag{en5oy_746831_89127561} |
| 05  | 2016-第五届山东省网络安全竞赛-Crypto-滴答滴答     | .png文件的图片显示类似条形码，但是zbarimg得不到正确结果。条纹只有两种，猜测是摩斯 | 摩斯电码           | flag{ALPHALAB}              |
| 06  | 2016-第五届山东省网络安全竞赛-Crypto-回转十三位    | 题目告知回转十三位                                      | 回转十三位 + base64 | flag{6cvkrhFpVEHAK8Ap}      |


## 2. 逐题
### 2.1 sign in（hex → ASCII）
- 密文 / 识别信号：424a44 开头 = ASCII 的 hex
- 操作：xxd -r -p / From Hex / bytes.fromhex
- 复盘：编码 ≠ 加密
- 卡点：第一次接触Crypto，没有想到是编码方式的不同

### 2.2 Not_only_base（栅栏 + Base32）
- `=` 出现在中间 → 先怀疑换位
- 4 栏 → Base32 → flag
- 复盘：`=` 位置异常 = 换位信号
- 卡点：不清楚各种密码的特点，对于古典密码没有概念

### 2.3 栅栏解救（纯栅栏）
- fsf5lrdwacloggwqi11l，k=5 → flagis... → `is` 换 `{}`
- 复盘：栏数未知就 2–14 枚举，脚本模板见文末

### 2.4 boom（exe + 数学）
- strings 三关：MD5 反查 / 三元方程 / 一元二次
- 输出格式 flag{%s_%d%d%d_%lld} 提示拼接
- 复盘：exe crypto 先 strings，再看要不要逆
- 卡点：strings 覆盖的内容不够，没有获得全部关卡信息，一开始没意识到输出格式 flag{%s_%d%d%d_%lld} 就是拼装规则

### 2.5 滴答滴答（条形码摩斯）
- zbarimg 不行 → 条宽只有两种 → 摩斯
- 短条=·，长条=−，小间隔在同一字母内，大间隔分字母 → ALPHALAB
- 复盘：zsteg 的 wbStego 是误报
- 卡点：看不懂摩斯电码

### 2.6 回转十三位（ROT13 + Base64）
- 逐层解，CyberChef Magic
- 复盘：多层编码别跳步
- 卡点：不了解回转十三位

## 3. 总结：我的识别决策树
   - 文本：0/1→二进制；A-Z2-7+=→Base32；字母数字+末尾=→Base64；0-9a-f偶数→hex；只有 A/B→培根；·−→摩斯；
   - 图片：条形码先 zbarimg；条宽只有两种→摩斯；有隐写特征→zsteg；
   - exe/文件：先 strings 看提示和输出格式，再决定逆不逆。
## 4. 可复用脚本

### 简单栅栏（列换位）解密（k 栏）

```python
def fence_dec(c, k):
    n = len(c); rows = (n + k - 1) // k; full = n % k
    cols = []; i = 0
    for col in range(k):
        ln = rows if (full == 0 or col < full) else rows - 1
        cols.append(c[i:i+ln]); i += ln
    return ''.join(cols[col][r] for r in range(rows) for col in range(k) if r < len(cols[col]))
```

### W 型栅栏(zigzag)解密

```python
def fence_dec_w(c, k):
    n = len(c)
    pos = []
    r, step = 0, 1
    for i in range(n):
        pos.append(r)
        if r == 0 or r == k - 1: step = -step
        r += step
    order = sorted(range(n), key=lambda i: (pos[i], i))
    res = [''] * n
    for j, i in enumerate(order):
        res[i] = c[j]
    return ''.join(res)
```
### x² + x - N = 0 的整数根

```python
import math
def solve_x2_x(N):
    s = math.isqrt(1 + 4*N)
    return (s - 1) // 2 if s*s == 1 + 4*N else None
```
### 摩斯电码

```python
from PIL import Image
from itertools import groupby

im = Image.open('cd5ty73dgfyt78iujk97rf34fddt.png').convert('RGB')
w, h = im.size
y = h // 2
row = [im.getpixel((x, y)) for x in range(w)]
bright = [1 if (r + g + b) > 150 else 0 for r, g, b in row]

runs = [(k, sum(1 for _ in g)) for k, g in groupby(bright)]

MORSE = {'.':'E','-':'T','..':'I','.-':'A','-.':'N','--':'M','...':'S','..-':'U',
         '.-.':'R','.--':'W','-..':'D','-.-':'K','--.':'G','---':'O','....':'H',
         '...-':'V','..-.':'F','.-..':'L','.--.':'P','-...':'B','-..-':'X',
         '-.-.':'C','-.--':'Y','--..':'Z','--.-':'Q'}

letters, cur = [], ''
for is_bar, ln in runs:
    if is_bar:
        cur += '.' if ln < 12 else '-'
    else:
        if ln > 15 and cur:
            letters.append(cur); cur = ''
if cur: letters.append(cur)
print(''.join(MORSE.get(c, '?') for c in letters))
```
## 5. 工具与参考
CyberChef、cmd5、ROT13加密/解密、quipqiup、xortool、RsaCtfTool、ctfhub writeup
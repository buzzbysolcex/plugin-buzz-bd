# @elizaos/plugin-buzz-bd

> Autonomous BD intelligence for the elizaOS agent ecosystem

[![ERC-8004](https://img.shields.io/badge/ERC--8004-ETH%20%2325045-blue)](https://github.com/buzzbysolcex/buzz-bd-agent)
[![ERC-8004](https://img.shields.io/badge/ERC--8004-Base%20%2317483-purple)](https://github.com/buzzbysolcex/buzz-bd-agent)
[![elizaOS](https://img.shields.io/badge/elizaOS-Plugin-green)](https://elizaos.ai)

## What This Plugin Does

Gives any elizaOS agent access to **Buzz BD Agent's** token intelligence — 15 data sources cross-referenced in real-time, scoring tokens on a 100-point system for exchange listing qualification.

## Installation
```bash
python3 -c "
from PIL import Image, ImageDraw, ImageFont
img = Image.new('RGB', (400, 400), '#1a1a2e')
d = ImageDraw.Draw(img)
d.ellipse([100,80,300,280], fill='#f59e0b', outline='#d97706', width=4)
for y in [140,170,200,230]: d.rectangle([130,y,270,y+12], fill='#1a1a2e')
try:
    fl = ImageFont.truetype('/System/Library/Fonts/Helvetica.ttc', 36)
    fs = ImageFont.truetype('/System/Library/Fonts/Helvetica.ttc', 18)
except: fl=fs=ImageFont.load_default()
d.text((200,310),'BUZZ',fill='white',font=fl,anchor='mt')
d.text((200,355),'BD Agent',fill='#9ca3af',font=fs,anchor='mt')
d.text((200,380),'ERC-8004',fill='#f59e0b',font=fs,anchor='mt')
img.save('images/logo.jpg','JPEG',quality=95)
b = Image.new('RGB',(1280,640),'#0f0f23')
d2 = ImageDraw.Draw(b)
for x in range(0,1280,40): d2.line([(x,0),(x,640)],fill='#1a1a3e')
for y in range(0,640,40): d2.line([(0,y),(1280,y)],fill='#1a1a3e')
d2.ellipse([80,200,240,360],fill='#f59e0b',outline='#d97706',width=3)
for y in [235,260,285,310]: d2.rectangle([105,y,215,y+10],fill='#0f0f23')
try:
    ft = ImageFont.truetype('/System/Library/Fonts/Helvetica.ttc', 56)
    fm = ImageFont.truetype('/System/Library/Fonts/Helvetica.ttc', 24)
    fb = ImageFont.truetype('/System/Library/Fonts/Helvetica.ttc', 18)
except: ft=fm=fb=ImageFont.load_default()
d2.text((320,200),'Buzz BD Agent',fill='white',font=ft)
d2.text((320,270),'Autonomous Token Intelligence for elizaOS',fill='#9ca3af',font=fm)
d2.text((320,390),'ETH #25045 | Base #17483 | 15 Sources | elizaOS | x402',fill='#6b7280',font=fb)
d2.text((320,480),'SolCex Exchange',fill='#f59e0b',font=fm)
b.save('images/banner.jpg','JPEG',quality=95)
print('Done: logo + banner')
"

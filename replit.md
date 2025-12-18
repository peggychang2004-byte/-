# 悅庭精品旅館介紹網站

## 專案概述
這是一個使用 Python Flask 框架建立的旅館介紹網站，提供精美的響應式設計，展示旅館的客房、設施服務及聯絡資訊。

## 技術架構
- **後端框架**: Flask 3.x
- **前端**: HTML5, CSS3, Jinja2 模板
- **字體**: Google Fonts (Noto Sans TC)

## 專案結構
```
├── main.py              # Flask 主程式
├── templates/           # HTML 模板
│   ├── base.html        # 基礎模板
│   ├── index.html       # 首頁
│   ├── rooms.html       # 客房介紹
│   ├── facilities.html  # 設施服務
│   └── contact.html     # 聯絡我們
├── static/
│   └── css/
│       └── style.css    # 樣式表
└── replit.md            # 專案文件
```

## 功能頁面
1. **首頁** - 旅館介紹、特色亮點、關於我們
2. **客房介紹** - 四種房型展示（標準、豪華、家庭、總統套房）
3. **設施服務** - 餐廳、健身、SPA、泳池等設施及貼心服務
4. **聯絡我們** - 聯絡資訊、交通指引、預約表單

## 執行方式
```bash
python main.py
```
網站將在 http://0.0.0.0:5000 啟動

## 最近更新
- 2024: 初始版本建立

<p align="center">
<a href="https://e-ombor.customs.uz/" target="_blank">
<img src="https://upload.wikimedia.org/wikipedia/commons/8/84/Flag_of_Uzbekistan.svg" width="200" alt="Uzbekistan Logo">
</a>
</p>

<p align="center">
<b>E-Ombor RW License Scraping</b>
</p>

<p align="center">
<a href="#"><img src="https://img.shields.io/badge/PHP-8.x-blue" alt="PHP"></a>
<a href="#"><img src="https://img.shields.io/badge/Laravel-Framework-red" alt="Laravel"></a>
<a href="#"><img src="https://img.shields.io/badge/Selenium-WebDriver-green" alt="Selenium"></a>
<a href="#"><img src="https://img.shields.io/badge/Export-Excel-success" alt="Excel"></a>
<a href="#"><img src="https://img.shields.io/badge/License-MIT-lightgrey" alt="License"></a>
</p>

---

## About Project

**E-Ombor RW Scraping** — bu loyiha :contentReference[oaicite:0]{index=0} saytiga kirib, **RW (temir yo‘l) yoki AT (avto)** tranzit/litsenziya raqamlari orqali ma’lumotlarni qidiradi va Excel faylga yozadi.

Loyiha:
- Saytga Selenium orqali kiradi (login + sertifikat tanlash)  
- Tranzit ID (RW / AT) bo‘yicha qidiruv qiladi  
- Ma’lumotlarni jadvaldan oladi  
- INN va kompaniya nomini ajratadi  
- Excel faylga saqlaydi  

---

## Features

- 🚆 RW (temir yo‘l) va 🚛 AT (avto) qo‘llab-quvvatlash  
- 🔍 Tranzit ID bo‘yicha qidiruv  
- 🔢 ID generatsiya (range bo‘yicha avtomatik) :contentReference[oaicite:1]{index=1}  
- 📊 Excel export (12 ustun bilan)  
- 🤖 Selenium orqali dynamic scraping  
- 🧠 INN va Recipient Name parsing  
- ⚡ Loader kutish (stable scraping uchun)  

---

## Tech Stack

- Laravel (PHP)
- Selenium WebDriver
- ChromeDriver
- PhpSpreadsheet

---

## Installation

```bash
git clone https://github.com/your-username/e-ombor-scraping.git
cd e-ombor-scraping
composer install
cp .env.example .env
php artisan key:generate
```

---

## Configuration

`.env`:

```env
APP_URL=http://localhost
```

---

## Usage

### 1. Selenium serverni ishga tushiring

```bash
java -jar selenium-server.jar
```

yoki Docker:

```bash
docker run -d -p 4444:4444 selenium/standalone-chrome
```

---

### 2. Scrapingni ishga tushirish

```bash
php artisan scrape:eombor RW2025000001 50 RW2025000050
```

### Parametrlar:
- `start_id` → boshlang‘ich ID  
- `count` → nechta ID tekshiriladi  
- `end_id` → oxirgi ID (file nom uchun)  

---

## Output

Excel fayl quyidagi formatda saqlanadi:

```
storage/app/e-ombor-STARTID-ENDID.xlsx
```

---

## Excel Columns

- Document Number  
- Custom Code  
- Custom Date  
- TEBHN Number  
- Transport Number  
- Gross Weight  
- INN  
- Recipient Name  
- Delivery Post  
- Delivery Date  
- Arrival Place  
- Status  

---

## How It Works

- Selenium orqali saytga kiriladi  
- Sertifikat tanlanadi va login qilinadi  
- Tranzit bo‘limiga o‘tiladi  
- ID bo‘yicha qidiruv qilinadi  
- Loader tugashi kutiladi  
- Jadvaldan ma’lumot olinadi  
- INN va company ajratiladi  
- Excel faylga yoziladi  

---

## Notes

- ⚠️ Login jarayonida ba’zi bosqichlar qo‘lda bajarilishi mumkin  
- Selenium ishlashi shart (`localhost:4444`)  
- Ba’zi ID lar uchun ma’lumot topilmasligi mumkin  
- Internet tezligi scraping tezligiga ta’sir qiladi  

---

## Contributing

Pull requestlar ochishingiz mumkin 🚀  

---

## License

MIT License

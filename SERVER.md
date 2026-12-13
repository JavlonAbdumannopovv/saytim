# Server pasporti

Oxirgi yangilanish: 2026-12-13. Bu faylda sirlar va server IP manzili yo'q.

## Server
- Provayder: Hetzner Cloud, CAX11 (ARM64), 2 vCPU, 4 GB xotira, 40 GB disk
- OS: Ubuntu 26.04.1 LTS, yadro 7.0.0-48

## Dasturlar
| Dastur | Versiya | Vazifasi |
|---|---|---|
| Caddy | 2.11.9 | veb-server |
| Node.js | 26.15.0 (LTS) | keyingi darslar uchun, hozir ishlatilmaydi |
| Docker | 29.10.2 (Compose 5.8.1) | keyingi darslar uchun, hozir ishlatilmaydi |

## Domen va DNS
- Domen: `digitaluz.uz`, registrator: sayt.uz, DNS: Cloudflare
- Reja: A yozuvi `@` -> server IP, proxy yoqilgan, SSL/TLS rejimi "Full"
- **Holat: domen hali ishlamayapti** (DNS'da topilmaydi). HTTPS yoqilmagan, sayt vaqtincha IP orqali HTTP'da ochiladi.

## Xizmatlar va portlar
| Port | Xizmat | Tashqaridan |
|---|---|---|
| 22 | SSH | ochiq |
| 80 | Caddy (HTTP) | ochiq |
| 443 | HTTPS uchun | firewall'da ruxsat bor, Caddy hali tinglamayapti |
| 2019 | Caddy boshqaruvi | yopiq (faqat server ichida) |

Firewall: `ufw`, kiruvchi ulanishlar standart holda taqiqlangan.

## Kirish
- `devops`: asosiy foydalanuvchi, SSH kalit bilan, parolsiz `sudo`
- `root`: faqat SSH kalit bilan
- `deploy`: faqat avtodeploy uchun, `sudo` yo'q, bitta buyruqqa cheklangan
- Parol bilan kirish va X11Forwarding o'chirilgan

## Sayt va avtodeploy
- Fayllar: `/var/www/saytim`
- Caddy sozlamasi: `/etc/caddy/Caddyfile` (asl nusxasi: `Caddyfile.orig`)
- `main` branch'ga push -> GitHub Actions (`.github/workflows/deploy.yml`) -> server `/usr/local/bin/deploy-saytim` ni ishga tushiradi
- Sinovda push'dan jonli saytgacha 10 soniya ketdi
- GitHub sirlari: `DEPLOY_KEY`, `KNOWN_HOSTS` (qiymatlari faqat GitHub'da)
- Serverdagi sayt fayllarini qo'lda o'zgartirmang: keyingi deploy ularni bekor qiladi

## Loglar
```bash
sudo journalctl -u caddy -n 50          # veb-server
sudo journalctl -u ssh -n 50            # SSH kirishlari
sudo journalctl -u docker -n 50         # Docker
sudo grep deploy /var/log/auth.log      # deploy ulanishlari
```
Deploy natijasi: GitHub repo -> Actions bo'limi.

## Oylik parvarish
```bash
sudo apt update && sudo apt upgrade --with-new-pkgs
ls /var/run/reboot-required             # fayl bo'lsa: sudo reboot
sudo ufw status
```
Ubuntu xavfsizlik yangilanishlari avtomatik. **Caddy, Node va Docker avtomatik yangilanmaydi.**

## Ma'lum kamchiliklar
- `cloud-init` xizmatlari xato holatida: `enp1s0` tarmoq kartasini topa olmayapti (hozir karta `eth0`). Tarmoq va sayt ishlayapti.
- 80-port Cloudflare'ni chetlab, IP orqali ham ochiq (himoya keyingi darslarda).

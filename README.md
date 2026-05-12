# Barrier Docker — KVM (klaviatura/sichqoncha) ulashish

Ikkita PC orasida bitta klaviatura va sichqonchani ishlatish uchun Docker setup.

## Topologiya

```
[Ikkinchi PC: abs-MS-7E02]  ◀─────  [BU PC: absvision-MS-7D96]
   IP: 192.168.0.169                    IP: 192.168.0.91
   (chap monitor)                       (o'ng monitor, SERVER)
```

## Talablar

- Ikkala PC'da Docker va Docker Compose
- Ikkala PC bir xil LAN tarmoqda
- X11 ishga tushgan bo'lishi (Xorg yoki XWayland)

## SERVER (192.168.0.91 — absvision-MS-7D96)

```bash
cd server
xhost +local:
docker compose up -d --build
```

Loglarni ko'rish:
```bash
docker compose logs -f
```

## CLIENT (192.168.0.169 — abs-MS-7E02)

```bash
cd client
xhost +local:
docker compose up -d --build
```

Loglarni ko'rish:
```bash
docker compose logs -f
```

## Boot'da avtomatik X11 ruxsat (har ikkala PC'da):

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/xhost-local.desktop << 'EOF'
[Desktop Entry]
Type=Application
Name=Allow Local X11
Exec=xhost +local:
Terminal=false
Hidden=false
X-GNOME-Autostart-enabled=true
EOF
```

## Sozlash o'zgartirish

- **Ekran joylashuvi** — `server/server.conf` faylida o'zgartiring (links section)
- **Hostname'lar** — `server/Dockerfile` va `client/Dockerfile` da `--name` flaglari
- **Server IP** — `client/Dockerfile` da oxirgi argument

O'zgartirgandan keyin:
```bash
docker compose up -d --build
```

## Foydali buyruqlar

```bash
docker compose ps           # holat
docker compose logs -f      # real-time log
docker compose restart      # qayta ishga tushirish
docker compose down         # to'xtatish
docker compose up -d        # ishga tushirish
```

## Muammolarni tuzatish

**"cannot open display"** — X11 ruxsat yo'q:
```bash
xhost +local:
```

**Client ulanmayapti** — server IP/portni tekshiring:
```bash
nc -zv 192.168.0.91 24800
```

**Sichqoncha o'tmayapti** — server.conf'da links to'g'rimi tekshiring.

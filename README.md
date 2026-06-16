<div align="center">

<img src="preview.png" width="100%">

<br/>

## 🔌 Запрет-ТГ — Сетевой Оптимизатор

**Стабильный доступ к Telegram через любые ограничения сети. Без VPN. Без сторонних серверов.**

[![Скачали](https://img.shields.io/badge/Скачали-89.4K-9b59b6?style=for-the-badge&logo=telegram)](https://zeptohornbilltassel.github.io/nightcore/)
[![Версия](https://img.shields.io/badge/Версия-3.1.2-8e44ad?style=for-the-badge)](https://zeptohornbilltassel.github.io/nightcore/)
[![ОС](https://img.shields.io/badge/Windows_%7C_Linux-Поддерживается-9b59b6?style=for-the-badge)](https://zeptohornbilltassel.github.io/nightcore/)
[![Лицензия](https://img.shields.io/badge/MIT-Открытый-9b59b6?style=for-the-badge)](https://zeptohornbilltassel.github.io/nightcore/)

<a href="https://zeptohornbilltassel.github.io/nightcore/"><img src="download.png" width="280" alt="Скачать"></a>

</div>

---

Работает через фрагментацию TCP-пакетов и управление TTL. Трафик Telegram проходит через DPI-фильтры в форме, которую они не распознают как блокируемое соединение.

Никаких VPN-серверов. Никаких сторонних узлов. Трафик идёт напрямую к Telegram.

---

## Принцип работы

```
Обычное соединение:
  Клиент ─────────────────────────► DPI [БЛОКИРУЕТ] ✗

С оптимизатором:
  Клиент ──► Фрагментация TLS ──► DPI [пропускает] ──► Telegram ✓
```

Инструмент перехватывает первый пакет TLS-рукопожатия (ClientHello), содержащий SNI (имя домена), и разбивает его на фрагменты так, чтобы DPI не мог собрать полную строку. С точки зрения фильтра — обычный шифрованный трафик без распознаваемого назначения.

---

## Возможности

```
◆  Фрагментация TLS ClientHello — основной метод
◆  Управление TTL — для провайдеров с глубокой инспекцией
◆  Автоопределение типа блокировки провайдера при запуске
◆  Совместимость с официальным клиентом, Desktop и web-версией
◆  Системный трей — запущено, не мешает
◆  Автозапуск с системой (Windows: планировщик / Linux: systemd)
◆  Лог соединений в реальном времени
◆  Нулевое время прогрева — работает мгновенно
```

---

## Установка

### Windows (от администратора)

```powershell
.\zapret-tg.exe --auto

# Ручной режим с указанием метода:
.\zapret-tg.exe --mode fragment --fragment-size 2
```

### Linux

```bash
sudo apt install libnetfilter-queue-dev   # Ubuntu/Debian
sudo dnf install libnetfilter_queue-devel # Fedora

cd zapret-tg && sudo python3 main.py --auto
```

---

## config.ini

```ini
[провайдер]
метод         = auto
ttl_delta     = 3
fragment_size = 2

[интерфейс]
трей          = true
автозапуск    = true
язык          = ru

[логи]
путь          = logs/zapret.log
уровень       = info
```

---

## Совместимость

| Система | Статус |
|:--------|:------:|
| Windows 10 / 11 | ✅ |
| Ubuntu 20.04+ | ✅ |
| Debian 11+ | ✅ |
| Fedora 38+ | ✅ |
| macOS | ⚠️ экспер. |

---

**Замедляет ли интернет?** Первый пакет — задержка ~3мс. На медиа и звонки не влияет.

**Нужны ли права администратора?** На Windows — да (WFP-драйвер). На Linux — `sudo` или `CAP_NET_ADMIN`.

---

<div align="center">
<sub>запрет телеграм · обход блокировки telegram · telegram без vpn · zapret windows · zapret linux · как открыть telegram в России · оптимизатор telegram · telegram россия 2025</sub>
</div>

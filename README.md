# 🛡️ Red Team Toolkit

> Checklist + Scripts para pentesting | Por [@3diklab](https://tiktok.com/@3diklab)

---

## 📦 Contenido

- **`CHECKLIST_RED_TEAM_RECON.md`** - Checklist completa de reconocimiento (del video 200 subs)
- **`masscan_to_nmap.sh`** - Script que combina Masscan (rápido) + Nmap (preciso)
- **`VULNERABILITY_ASSESSMENT.md`** - Comandos para assessment de vulnerabilidades

---

## 🚀 Uso Rápido

### Script Masscan → Nmap

```bash
# Dar permisos
chmod +x masscan_to_nmap.sh

# Ejecutar
sudo ./masscan_to_nmap.sh 10.10.10.8
```

**Lo que hace:**
1. Masscan: Escanea TODOS los puertos en 6-10 segundos
2. Parsea los puertos abiertos
3. Nmap: Escaneo detallado SOLO en esos puertos (versiones + scripts)

### Checklist

Abre `CHECKLIST_RED_TEAM_RECON.md` y sigue las 5 fases:
1. Passive Recon (OSINT, DNS)
2. Active Recon (port scanning)
3. Service Enumeration (web, SMB, FTP...)
4. Vulnerability Assessment
5. Documentation

---

## 📋 Requisitos

```bash
sudo apt install masscan nmap
```

Opcional:
```bash
sudo apt install gobuster ffuf enum4linux
```

---

## ⚠️ Disclaimer

Solo para:
- ✅ Máquinas propias
- ✅ Labs (HTB, THM)
- ✅ Pentesting autorizado

**Uso no autorizado = ILEGAL**

---

## 📱 Sígueme

- 🎥 TikTok: [@3diklab](https://tiktok.com/@3diklab)
- 🐦 X: [@3diklab](https://x.com/@3diklab)

**¿Sugerencias?** Comenta en TikTok 👇

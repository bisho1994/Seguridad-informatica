# Reglas del Proyecto — Prohibición de Escaneo de Sitios Web

Estas reglas aplican de forma permanente a todo el espacio de trabajo `Seguridad-informatica`.

## 1. Prohibición estricta de escaneo a sitios web reales o externos

- **Nunca escanear, sondear, enumerar ni atacar sitios web, dominios, subdominios, IPs o APIs reales/externas** (ni de terceros ni de la organización elegida si es real).
- Queda estrictamente prohibido ejecutar o generar comandos/scripts de reconocimiento activo, fuzzing, fuerza bruta, crawling automatizado o pruebas de vulnerabilidades contra objetivos en Internet o redes externas, incluyendo herramientas como:
  - Escáneres web y de red: `nmap`, `masscan`, `nikto`, `gobuster`, `dirb`, `ffuf`, `feroxbuster`, `wpscan`, `sqlmap`, `nuclei`, `OWASP ZAP`, `Burp Suite`.
  - Clientes HTTP, scripts o automatización de navegador (`curl`, `wget`, `Invoke-WebRequest`, `requests`, `playwright`, `selenium`, subagente `browser`) para probar endpoints, formularios, cabeceras, puertos o respuestas de sitios web reales con fines de auditoría o reconocimiento.
- **Nunca intentar evadir** controles de acceso, autenticación, WAF, límites de tasa (*rate limiting*), bloqueos de origen o desafíos anti-bot / CAPTCHA.

## 2. Cómo responder si se menciona un sitio web real

- Si el usuario proporciona una URL o dominio real y pide analizar su seguridad, escanearlo o buscar fallos:
  1. **Rechazar cualquier escaneo, petición de prueba o intervención técnica** sobre ese sitio.
  2. Ofrecer únicamente **análisis conceptual, arquitectónico o preventivo** basado en buenas prácticas (OWASP, ISO/IEC 27001/27002, NIST) o en documentación que el usuario aporte directamente.
  3. No redactar payloads ni comandos listos para ejecutarse contra el dominio mencionado.

## 3. Alcance permitido (laboratorios locales y simulación)

- Solo se permiten pruebas técnicas de seguridad web si se cumplen **todas** estas condiciones:
  1. El objetivo es un **entorno de laboratorio local propio y controlado** (por ejemplo, `localhost` / `127.0.0.1` con OWASP Juice Shop, DVWA, WebGoat o un servidor local del repositorio).
  2. El usuario lo solicita de forma explícita con fines estrictamente académicos.
  3. Toda evidencia generada indica claramente que corresponde a un laboratorio controlado y nunca a un sistema real en producción.

## 4. Integridad documental en las entregas

- No inventar ni simular hallazgos, capturas o salidas de escaneos como si hubieran sido ejecutados sobre una organización real.
- Mantener la coherencia con las restricciones éticas, académicas y legales de la [Guía de Prácticas #01](guia/Guia_Practicas_01_Seguridad_Informatica.pdf) y [README.md](README.md).

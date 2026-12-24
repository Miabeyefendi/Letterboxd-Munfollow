<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/logo-dark.svg">
  <img src="../../assets/logo.svg" width="120" alt="Letterboxd-Munfollow">
</picture>

# Letterboxd-Munfollow

**Descubre quién no te sigue de vuelta en Letterboxd y deja de seguir, bloquea o desbloquea en masa. Funciona en la consola del navegador, sin instalación y sin contraseña.**

[![Licencia: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-A78BFA?style=for-the-badge&logo=gnu&logoColor=white)](../../LICENSE)
[![Versión](https://img.shields.io/github/v/release/Miabeyefendi/Letterboxd-Munfollow?style=for-the-badge&color=F59E0B&label=version)](https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases/latest)
[![Plataforma](https://img.shields.io/badge/Browser_Console-1E293B?style=for-the-badge&logo=googlechrome&logoColor=white)](#-instalación)
[![Estado](https://img.shields.io/badge/status-active-22C55E?style=for-the-badge)](#)
[![Autor](https://img.shields.io/badge/by-Miabeyefendi-0EA5E9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Miabeyefendi)

[English](../../README.md) · [Türkçe](./README_TR.md) · **Español** · [简体中文](./README_ZH.md) · [Русский](./README_RU.md)

[Instalación](#-instalación) · [Funciones](#-lo-destacado) · [Uso](#-inicio-rápido) · [Ajustes](#️-configuración) · [Cambios](../../CHANGELOG.md)

<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases/latest">
  <img src="../../assets/btn-download.svg" height="52" alt="Descargar la última versión">
</a>
<a href="../../CHANGELOG.md">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/btn-changelog-dark.svg">
    <img src="../../assets/btn-changelog.svg" height="52" alt="Cambios">
  </picture>
</a>

</div>

---

## ✨ Lo destacado

- **No se instala nada y no se comparte nada** - un solo script, pegado en tu propia consola, en una página donde ya has iniciado sesión. Sin extensión, sin ejecutable, sin entregar la contraseña a nadie.
- **Cinco formas de dividir tu lista de seguidos** - todos, los que no te siguen de vuelta, los mutuos, los fans que te siguen sin que tú los sigas, y los usuarios que has bloqueado.
- **Dejar de seguir, bloquear, desbloquear y seguir en masa** - marca las filas que quieras y ejecuta la acción una vez.
- **Ritmo antibloqueo** - espera aleatoria entre acciones con mínimo y máximo configurables, más una pausa automática cada N acciones durante el tiempo que indiques.
- **Estadísticas en vivo** - seguidos, seguidores, los que no te siguen de vuelta, mutuos, fans, bloqueados, seleccionados y un contador de acciones completadas.
- **Exportar a TXT** - guarda la lista filtrada antes de actuar sobre ella.
- **Interfaz en tres idiomas** - inglés, turco y español, se cambia dentro del panel.
- **Nombre de usuario detectado solo** - si ya estás en una página de perfil, el script rellena el campo por ti.

---

## 📦 Instalación

### Requisitos

| | |
|---|---|
| Navegador | Chrome, Edge o Firefox en escritorio |
| Cuenta | Una cuenta de Letterboxd con la sesión iniciada |
| Instalación | Ninguna. Es un único script de consola. |

![JavaScript](https://img.shields.io/badge/JavaScript-1E293B?style=for-the-badge&logo=javascript&logoColor=A78BFA)
![Letterboxd](https://img.shields.io/badge/Letterboxd-1E293B?style=for-the-badge&logo=letterboxd&logoColor=A78BFA)

### Conseguir el script

Abre [`letterboxd-unfollow-check.js`](../../src/core/letterboxd-unfollow-check.js) y copia el archivo entero. Ese es todo el programa.

<details>
<summary><b>¿Prefieres clonarlo?</b></summary>

```bash
git clone https://github.com/Miabeyefendi/Letterboxd-Munfollow.git
```

El script no tiene compilación ni dependencias. Abre el archivo `.js` y copia su contenido.

</details>

---

## 🚀 Inicio rápido

1. Entra en [letterboxd.com](https://letterboxd.com/) e inicia sesión.
2. Abre la consola. `F12` o `Ctrl + Shift + J` en Chrome y Edge, `Ctrl + Shift + K` en Firefox. En Mac, `Cmd + Option + J`.
3. Pega el script completo y pulsa Enter.
4. El panel de control aparece en la página. Pulsa **Start Scan**.

El script se niega a ejecutarse fuera de `letterboxd.com`, así que pegarlo en otra página no hace nada.

Tras el escaneo verás los recuentos y la lista de usuarios. Elige un filtro, marca las filas que quieras y ejecuta una acción. No pasa nada hasta que confirmes.

> **Lee los ajustes de ritmo antes de tu primera tanda.** Los valores por defecto son lentos a propósito. Lo que marca una cuenta no es la herramienta, sino hacer cientos de peticiones en poco tiempo.

---

## ⚙️ Configuración

Todo se ajusta en el panel, no se edita nada en el archivo.

| Grupo | Ajuste | Qué hace |
|---|---|---|
| Settings | Username | De quién se escanea la lista de seguidos. Se rellena desde la URL cuando es posible. |
| Filters | Filter type | Todos, no te siguen de vuelta, mutuos, fans, bloqueados |
| Filters | Sort direction | De la A a la Z, o de la Z a la A |
| Anti-Ban | Min delay | Límite inferior de la espera aleatoria entre acciones, en segundos |
| Anti-Ban | Max delay | Límite superior de esa espera |
| Anti-Ban | Auto pause | Hacer una pausa tras este número de acciones |
| Anti-Ban | Pause duration | Cuánto dura esa pausa, en segundos |

**El ritmo, en términos claros.** El script espera un número aleatorio de segundos entre `min delay` y `max delay` antes de cada acción, y se detiene por completo durante `pause duration` cuando ha completado `auto pause` acciones. Bajar las esperas no mejora la herramienta, solo hace que parezca menos una persona.

---

## 📖 Documentación

- [**Cambios**](../../CHANGELOG.md) - qué cambió en cada versión
- [**Contribuir**](../../CONTRIBUTING.md) - cómo enviar un cambio
- [**Seguridad**](../../SECURITY.md) - cómo informar de una vulnerabilidad en privado

---

## ❓ Preguntas frecuentes

<details>
<summary><b>¿Pueden bloquearme la cuenta por esto?</b></summary>

Cualquier herramienta que actúe más rápido que una persona puede llamar la atención. Esta se autorregula con esperas aleatorias y pausas programadas para mantenerse en un rango humano, pero ningún ritmo es una garantía. Deja esperas generosas, trabaja en tandas pequeñas y no la ejecutes repetidamente en poco tiempo. Asumes el riesgo, consulta el Descargo de responsabilidad.

</details>

<details>
<summary><b>¿Tengo que darle mi contraseña?</b></summary>

No, y no podría usarla. El script se ejecuta dentro de una página donde ya has iniciado sesión y usa esa sesión, igual que si pulsaras los botones tú. Nunca ve tus credenciales y nunca envía nada a terceros.

</details>

<details>
<summary><b>¿Cuál es la diferencia entre un mutuo y un fan?</b></summary>

Un mutuo te sigue y tú lo sigues. Un fan te sigue pero tú no lo sigues de vuelta. "No te sigue de vuelta" es lo contrario: tú lo sigues, él no te sigue a ti.

</details>

<details>
<summary><b>El panel no apareció.</b></summary>

Comprueba que estás en `letterboxd.com` y que la consola no ha dado un error. Algunos navegadores exigen escribir `allow pasting` una vez en la consola antes de aceptar código pegado.

</details>

<details>
<summary><b>¿Puedo deshacer un bloqueo masivo?</b></summary>

Sí, selecciona los usuarios bloqueados y usa **Unblock Selected**. Bloquear sigue siendo la acción más dura de aquí, por eso el script pide una confirmación aparte antes de ejecutarla.

</details>

<details>
<summary><b>Se paró a mitad.</b></summary>

Cerrar o recargar la pestaña termina la ejecución. Las acciones ya completadas siguen completadas. Vuelve a escanear y la lista reflejará el estado nuevo.

</details>

---

## 🤝 Contribuir

Las contribuciones son bienvenidas. Lee primero [CONTRIBUTING.md](../../CONTRIBUTING.md) y [CODE_OF_CONDUCT.md](../../CODE_OF_CONDUCT.md). Al contribuir aceptas licenciar tu trabajo bajo la AGPL-3.0.

<div align="center">
<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/issues/new?template=bug_report.yml">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/btn-report-bug-dark.svg">
    <img src="../../assets/btn-report-bug.svg" height="52" alt="Informar de un fallo">
  </picture>
</a>
<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/stargazers">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/btn-star-dark.svg">
    <img src="../../assets/btn-star.svg" height="52" alt="Dar una estrella a este repositorio">
  </picture>
</a>
</div>

---

## 🛡️ Seguridad

¿Has encontrado una vulnerabilidad? No abras una incidencia pública. Sigue el proceso privado descrito en [SECURITY.md](../../SECURITY.md).

---

## 📜 Licencia

Letterboxd-Munfollow está licenciado bajo la **GNU Affero General Public License v3.0 (AGPL-3.0)**, junto con los términos suplementarios del archivo [NOTICE](../../NOTICE). En resumen:

- Puedes usar, estudiar, modificar, redistribuir e incluso ganar dinero con esta obra de forma gratuita, **siempre que** mantengas el código fuente completo disponible bajo la AGPL-3.0, incluido cualquier uso alojado, SaaS o en red (AGPL Sección 13), y conserves la atribución de autoría indicada abajo.
- Para usar esta obra en un producto propietario o de código cerrado, o para ejecutarla como un SaaS cerrado, necesitas una **licencia comercial escrita aparte**, que puede incluir regalías o reparto de ingresos. Consulta [NOTICE](../../NOTICE), Sección 8, y contacta conmigo.

### Atribución (obligatoria)

Según la Sección 7(b) de la AGPL-3.0, la siguiente atribución debe conservarse de forma visible y sin modificar en cualquier copia, bifurcación o despliegue de este proyecto:

> **Miabeyefendi (Mustafa Ihsan Albayrak)** - https://github.com/Miabeyefendi

### Descargo de responsabilidad

Este software se proporciona "tal cual", sin garantía de ningún tipo. Lo ejecutas por tu cuenta y riesgo y eres la única persona responsable de tu propio uso, incluido el cumplimiento de los términos de servicio de cualquier plataforma de terceros con la que interactúe, en particular Letterboxd. Letterboxd no está afiliado a este proyecto ni lo respalda; su nombre y sus marcas pertenecen a su propietario. El autor no acepta responsabilidad alguna por bloqueos de cuenta, pérdida de datos ni ningún otro daño, en la máxima medida permitida por la ley aplicable. Los términos completos están en los archivos [LICENSE](../../LICENSE) y [NOTICE](../../NOTICE).

---

## 📬 Contacto

- GitHub: [@Miabeyefendi](https://github.com/Miabeyefendi)
- Para licencias comerciales o consultas sobre reparto de ingresos, escríbeme a través de mi perfil de GitHub.

<div align="center">
<br/>
<img src="../../assets/divider.svg" width="100%" height="3" alt="">
<br/>
<sub>Creado por <b><a href="https://github.com/Miabeyefendi">Miabeyefendi</a></b></sub>
</div>

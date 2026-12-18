[README.md](https://github.com/user-attachments/files/36531401/README.md)
# MCPassthrough · GTA V × Minecraft

**Versión actual: 0.6.0**

Un puente en tiempo real que ejecuta **GTA V Legacy** y **Minecraft Java (Fabric 26.3)** al mismo tiempo y mezcla ambos mundos: lo que ocurre en uno afecta al otro. Los policías, las balas, el fuego y las explosiones de GTA V dañan a tu personaje de Minecraft, y los mobs, bloques y proyectiles de Minecraft interactúan dentro de GTA V.

Este proyecto está basado en [Universal Modder](https://github.com/rehan-remade/universal-modder) de rehan-remade (licencia MIT), con múltiples correcciones y funciones nuevas desarrolladas por [OmarMxcn](https://github.com/OmarMxcn). Ver [Créditos y licencias](#créditos-y-licencias).

> ⚠️ **Solo para modo historia / un jugador.** No lo uses en GTA Online ni en servidores de Minecraft. Es un proyecto no oficial y no está afiliado a Rockstar Games, Take-Two, Mojang ni Microsoft.

---

## Estado del proyecto

- ✅ **Teclado y ratón:** probado y funcional.
- ⚠️ **Mando (Xbox, y PlayStation traducido por Steam):** implementado con lectura nativa XInput, pero **aún sin verificar con un mando físico**. Si lo pruebas, cuéntame cómo funciona en la pestaña [Issues](https://github.com/OmarMxcn/MCPassthrough-GTAV-Minecraft/issues).
- 🧪 **En planeación (Fase 7):** entorno destructible por vóxeles y materiales para abrir huecos en estructuras de GTA V. Todavía no se sabe si es técnicamente posible.

---

## Novedades sobre la base original

- **Configurador visual** (`ConfiguradorMCPassthrough.exe`): edita teclas, botones de mando, distancias y parámetros de jugabilidad sin abrir archivos de texto.
- **Soporte para mando** (Xbox / PS vía Steam): botón modificador configurable (RB por defecto) con 12 combos predeterminados y navegación completa del inventario sin tocar el teclado.
- **Salud sincronizada y muerte real:** Minecraft actúa como barra de vida principal; al llegar a 0 corazones, Franklin muere en GTA V (Wasted + reaparición en hospital).
- **Modo Supervivencia y Policía activa:** nivel de búsqueda configurable en GTA V y Minecraft en Supervivencia con curación mediante manzanas doradas.
- **Modo Construcción en vivo:** construye sobre Los Santos con bloques de referencia y sincroniza las colisiones sólidas al salir.
- **Cohetes de ballesta explosivos:** generan explosiones reales en GTA V al impactar contra vehículos, paredes o bloques construidos.
- **Rendimiento ajustable:** límite de FPS (120 por defecto), distancia de renderizado y distancia de simulación configurables desde el `.exe` o el `.ini`.

<details>
<summary><b>Ver la lista completa de cambios</b></summary>

**Configurador y archivo de ajustes**
- Detección de controles duplicados y copia de seguridad automática (`.bak`).
- `MCPassthrough.ini` guarda todas las configuraciones y migra automáticamente las opciones nuevas en futuras actualizaciones, sin borrar tus ajustes ni tus comentarios.
- Los valores de FPS, `RenderDistance` y `SimulationDistance` se aplican al conectar el puente, sin modificar `options.txt`.

**Mando**
- Botón modificador configurable (LB no se puede usar porque el mod lo emplea para cambiar de arma), 12 combos predeterminados y bloqueo de los controles nativos de GTA V mientras se ejecuta un combo.
- Con mando (RB + Y), el inventario se navega, gestiona y cierra sin tocar el teclado.

**Correcciones**
- **Gatillos LT y RT:** ya no cambian accidentalmente la barra rápida al apuntar o disparar; actúan solo como atacar y usar.
- **Rueda del ratón:** cada paso físico avanza o retrocede exactamente un espacio del inventario (antes saltaba de dos en dos), con doble filtro anti-duplicados en C++ y Java.
- **Cambio de foco limpio:** abrir Inventario (I) o Chat (U) pasa el foco a Minecraft sin usar `AttachThreadInput` (evita congelamientos en DirectX) y lo devuelve a GTA V al cerrar.

**Modos de juego**
- **Construcción en vivo:** libera la cámara de GTA V, entrega bloques de Barrera como referencia visual del suelo mapeado y, al salir, devuelve el foco y sincroniza las colisiones sólidas.
- **Supervivencia y Policía activa:** habilita el nivel de búsqueda de GTA V (3 estrellas configurables) y pone Minecraft en Supervivencia con corazones, barra de comida y 32 manzanas doradas.
- **Salud sincronizada:** balas, fuego y explosiones de GTA V restan corazones proporcionalmente (`LifePoints`, `MinHitHearts`, `MaxHitHearts`). Al llegar a 0 se cancela la pantalla de carga de Minecraft para que Franklin muera en GTA V.
- **Ocultamiento automático del HUD** de Minecraft durante las cinemáticas de muerte, arresto y salida del hospital.
- **Cohetes de ballesta explosivos:** los fuegos artificiales disparados con ballesta generan explosiones reales en GTA V al impactar contra vehículos, paredes de Los Santos o bloques construidos en Minecraft, sin duplicar detonaciones.

**Atajos y mecánicas**
- Modificador de teclado opcional (None, Ctrl, Shift, Alt) para evitar choques con trainers como Menyoo.
- Vuelo con Élitros con su propia tecla, sincronización de bloques optimizada por ticks, Wither, Modo Infierno, Portal, Kit y Limpiar batalla.
- Notificaciones en el feed de GTA V durante 5 segundos: `Minecraft linked` / `Minecraft link lost` y activación de cada modo.

</details>

---

## Requisitos

Probado con estas versiones. **Otras versiones pueden no funcionar**, sobre todo en Minecraft Java (los mods de Fabric dependen de la versión exacta).

| Componente | Versión |
|---|---|
| GTA V Legacy (PC) | Versión Legacy compatible con Script Hook V |
| [Script Hook V](http://www.dev-c.com/gtav/scripthookv/) + ASI Loader (`dinput8.dll`) | Compatible con tu versión de GTA V Legacy |
| [ReShade](https://reshade.me) | 6.8.0, **con soporte para Add-ons** |
| Minecraft Java Edition | 26.3 |
| [Fabric Loader](https://fabricmc.net) | 0.19.5 o superior |
| [Fabric API](https://modrinth.com/mod/fabric-api) | 0.161.0+26.3 o superior |

No necesitas instalar Python ni otras librerías para usar el configurador: ya va empaquetado en `ConfiguradorMCPassthrough.exe`. Todo lo demás (DirectX 11, WinSock, XInput) viene incluido en Windows 10/11.

**Este repositorio no incluye** archivos de GTA V ni de Minecraft, ni Script Hook V ni ReShade. Descárgalos desde sus páginas oficiales.

---

## Instalación

1. Instala **GTA V Legacy**, **Script Hook V + ASI Loader** y **ReShade** (con soporte para Add-ons) en la carpeta raíz de GTA V.
2. Instala **Minecraft Java 26.3** con Fabric Loader y Fabric API.
3. Descarga el paquete de la última versión desde la sección [Releases](https://github.com/OmarMxcn/MCPassthrough-GTAV-Minecraft/releases).
4. Copia `MCPassthrough.asi`, `MCPassthrough.ini` y `ConfiguradorMCPassthrough.exe` a la carpeta raíz de GTA V Legacy.
5. Copia el shader `MCPassthrough.fx` a la carpeta `reshade-shaders\Shaders\` dentro de GTA V Legacy.
6. Copia el archivo `.jar` (`passthrough-0.1.0.jar`) a la carpeta `mods` de tu instancia de Minecraft.
   > El número del nombre del `.jar` lo genera el compilador automáticamente; la versión real del proyecto es **0.6.0**.
7. Abre `ConfiguradorMCPassthrough.exe` para revisar o personalizar tus controles. Si no detecta automáticamente la carpeta de GTA V, usa el botón **Cambiar carpeta**.
8. Inicia **Minecraft Java** (entra a un mundo) y después inicia **GTA V Legacy** en modo historia. Cuando el puente conecte, verás el aviso `Minecraft linked` en pantalla.

> Si usas mods adicionales de rendimiento en Minecraft (como Sodium o Lithium), su configuración corre por tu cuenta: no se incluyen en este paquete ni se garantiza compatibilidad.

---

## Controles predeterminados

Todos los controles se pueden personalizar desde `ConfiguradorMCPassthrough.exe`.

Con el botón modificador de mando pulsado (RB por defecto), GTA V y Minecraft bloquean el resto de entradas para evitar disparos o pausas accidentales. LT y RT siguen siendo atacar y usar, por eso no se pueden usar como modificador.

| Acción | Teclado | Mando (Xbox / PS vía Steam) |
|---|---|---|
| Activar / desactivar el puente | F7 | RB + Back |
| Renivelar el suelo | F8 | RB + LS |
| Modo Construcción (salir con Esc, Start o RB + X) | J | RB + X |
| Modo Supervivencia y Policía | N | RB + Start |
| Inventario (navegar y cerrar con mando) | I | RB + Y |
| Chat | U | (desactivado por defecto) |
| Modo Infierno / Nether | G | RB + B |
| Bloques sólidos / invisibles (traspasables) | F10 | RB + D-pad abajo |
| Vuelo con Élitros | F11 | RB + D-pad arriba |
| Invocar Wither | K | RB + D-pad derecha |
| Limpiar batalla | O | RB + D-pad izquierda |
| Crear y encender Portal | P | RB + RS |
| Restaurar Kit inicial | H | RB + A |
| Monitor de estado | F6 | (desactivado por defecto) |

---

## Problemas conocidos

- El soporte de mando aún no se ha verificado con un mando físico.
- Otras versiones de GTA V, Script Hook V o Minecraft pueden no funcionar. Si GTA V se actualiza, espera a que Script Hook V también lo haga.
- Mientras el puente está activo, ambos juegos consumen bastantes recursos en paralelo. Ajusta FPS y distancias desde el configurador según tu PC.

## Reportar errores o sugerencias

Abre un [Issue](https://github.com/OmarMxcn/MCPassthrough-GTAV-Minecraft/issues) e incluye:

- Versión de GTA V, Script Hook V, ReShade, Minecraft y Fabric.
- Qué estabas haciendo y qué pasó.
- Si usas mando o teclado.
- Si usas otros mods o trainers.

---

## Créditos y licencias

- Basado en el ejemplo **minecraft-gta5-passthrough** de **[Universal Modder](https://github.com/rehan-remade/universal-modder)** de rehan-remade, bajo licencia MIT.
- Modificaciones de las Fases 1–6 y configurador visual por **OmarMxcn**, bajo licencia MIT (ver `LICENSE`).
- Script Hook V es propiedad de Alexander Blade; ReShade, de crosire; Fabric, del equipo de FabricMC. Ninguno se redistribuye aquí.

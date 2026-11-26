# DJ Memo · Descargas

DJ automático con IA para tu negocio o tus fiestas: analiza tu música, la mezcla al ritmo como
un DJ, arma sesiones por género, recibe pedidos del público por QR y obedece órdenes en lenguaje
normal («pon una hora de champeta que vaya subiendo»).

## Instalar (Windows 10 u 11)

1. Baja **`DJMemo-Setup-X.Y.Z.exe`** de la [última versión](../../releases/latest).
   O entra a la página: https://jhoonero.github.io/dj-memo-descargas/
2. Ábrelo. Como el instalador no está firmado, Windows puede mostrar «Windows protegió su PC»:
   toca **Más información → Ejecutar de todas formas**.
3. Al terminar queda el ícono **DJ Memo** en el escritorio.
4. Dentro de DJ Memo, en **Ajustes → Conexión con Claude**, pega tu API key de
   [console.anthropic.com](https://console.anthropic.com) para que el DJ entienda órdenes.
   Sin clave funciona en modo básico.

La primera vez Windows pregunta por el firewall: permite **redes privadas** para que funcionen
los pedidos por QR y la pantalla de TV.

## Actualizaciones

DJ Memo revisa solo si hay versión nueva y muestra un aviso arriba. Con un clic se actualiza
y se vuelve a abrir. Tu música, tus ajustes y tu API key no se tocan.

## Desinstalar

Desde **Configuración de Windows → Aplicaciones → DJ Memo → Desinstalar**. Tu música y tus datos
quedan en `%LOCALAPPDATA%\DJ Memo\data` por si lo vuelves a instalar.

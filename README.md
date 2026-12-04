# Cleanfat
yo realice este trabajo me dio un poco de brega porque se me cerro bastante aveces no me abria o me dañaba los archivos pero ahi se los dejo fue un trabajo muy arduo y batallante pero gracias a #DIOS lo logre con mucha batalla y mas de 3 horas trabajandolo,

maestro deseo que todo le salga sin fallos no como ami me salio todo un poco mal al principio
# Inscripción en el Gimnasio Clean Fat (Windows Forms)

- **Estudiante:** Víctor M. Mejía
- **Matrícula:** 2025-1491
- **Asignatura:** Programación Básica
- **Profesor:** Gamalier Reyes del Carmen
- **Actividad:** Paneles y agrupamiento de controles en C# con Windows Forms

## Descripción del programa

Aplicación de escritorio desarrollada en **C# con Windows Forms (.NET 8.0)** para automatizar el registro mensual de inscripciones del gimnasio **Clean Fat**. Organiza sus controles mediante `Panel` y `GroupBox`, valida los datos obligatorios antes de calcular, habilita los servicios adicionales únicamente cuando se selecciona un plan y muestra el desglose del pago mensual con dos decimales.

## Datos de entrada, proceso y salida

### Entrada
- **Datos del cliente (`grpCliente`):**
  - Nombre completo (`txtNombre`) — obligatorio.
  - Teléfono (`txtTelefono`) — obligatorio.
  - Edad (`nudEdad`) — `NumericUpDown` con rango de `14` a `80`.
- **Plan mensual (`grpPlan`, elegir uno):**
  - Básico: RD$ 1,200.00
  - Estándar: RD$ 1,800.00
  - Premium: RD$ 2,500.00
- **Servicios adicionales (`grpServicios`, opcionales, habilitados al elegir plan):**
  - Entrenador personal: RD$ 1,000.00
  - Casillero: RD$ 300.00
  - Clases de spinning: RD$ 500.00
- **Forma de pago (`grpPago`, elegir una):**
  - Efectivo: 5 % de descuento
  - Tarjeta: 3 % de recargo
  - Transferencia: Sin cambio (0 %)

### Proceso
1. Al hacer clic en **Calcular** (`btnCalcular`), se valida que el nombre y el teléfono no estén vacíos y que exista un plan y una forma de pago seleccionados.
2. Se calcula el subtotal: `subtotal = plan + servicios adicionales`.
3. Según la forma de pago, se calcula el descuento (`5 %` en efectivo) o el recargo (`3 %` con tarjeta).
4. Se obtiene el total final: `total = subtotal - descuento + recargo`.
5. El panel `pnlResumen` se hace visible con los montos formateados a dos decimales (`RD$ #,##0.00`).

### Salida
- `lblSubtotal`: monto del subtotal con dos decimales.
- `lblDescuento`: monto descontado (si aplica).
- `lblRecargo`: monto del recargo (si aplica).
- `lblTotal`: `TOTAL A PAGAR` en pesos dominicanos.
- Mensajes de validación y confirmación de salida mediante `MessageBox`.

#### Ejemplo de verificación
- Plan Estándar (RD$ 1,800.00) + Casillero (RD$ 300.00) + Clases de spinning (RD$ 500.00) + Pago en efectivo (5 %):
  - **Subtotal:** RD$ 2,600.00
  - **Descuento:** RD$ 130.00
  - **Recargo:** RD$ 0.00
  - **TOTAL A PAGAR:** RD$ 2,470.00

## Contenedores y controles utilizados

| Contenedor | Nombre | Controles que agrupa |
| --- | --- | --- |
| Panel | `pnlEncabezado` | `lblTitulo`, `lblSubtitulo` |
| GroupBox | `grpCliente` | `txtNombre`, `txtTelefono`, `nudEdad` |
| GroupBox | `grpPlan` | `rbBasico`, `rbEstandar`, `rbPremium` |
| GroupBox | `grpServicios` | `chkEntrenador`, `chkCasillero`, `chkSpinning` |
| GroupBox | `grpPago` | `rbEfectivo`, `rbTarjeta`, `rbTransferencia` |
| Panel | `pnlResumen` | `lblSubtotal`, `lblDescuento`, `lblRecargo`, `lblTotal` |
| Panel | `pnlBotones` | `btnCalcular`, `btnLimpiar`, `btnSalir` |

## Cómo ejecutar el proyecto

1. Abrir `CleanFatInscripcion.sln` en **Visual Studio Community** (2022 o 2026), con la carga de trabajo *Desarrollo de escritorio de .NET* instalada.
2. Presionar **F5** o **Ctrl + F5** para compilar y ejecutar.
3. También se puede compilar desde la consola en Windows con:
   ```bash
   dotnet build
   dotnet run --project CleanFatInscripcion
   ```

## Si Visual Studio muestra un error al compilar

- **No encuentra `net8.0-windows` o el SDK:** abrir el archivo `CleanFatInscripcion.csproj` y cambiar `<TargetFramework>net8.0-windows</TargetFramework>` por `<TargetFramework>net10.0-windows</TargetFramework>`.
- **Pide instalar el ".NET Desktop Runtime 8.0":** el proyecto incluye `<RollForward>LatestMajor</RollForward>`, que permite ejecutarlo con el .NET más nuevo que tengas instalado.
- **Falta el diseñador de Windows Forms:** en *Visual Studio Installer* → *Modificar*, marcar la carga de trabajo *Desarrollo de escritorio de .NET*.

Los pasos completos están en `COMO-ABRIR-EN-VISUAL-STUDIO.txt`.

## Repositorio en GitHub

1. Guarda las 3 capturas dentro de `capturas/` con los nombres indicados arriba.
2. Crea un repositorio nuevo en https://github.com (botón **+** → *New repository*, nombre `CleanFatInscripcion`, visibilidad *Public*).
3. En el repositorio, **Add file → Upload files** y arrastra el contenido de la carpeta del proyecto: `README.md`, `.gitignore`, `CleanFatInscripcion.sln`, la carpeta `CleanFatInscripcion` y la carpeta `capturas`.
4. Pulsa **Commit changes** y entrega la URL `https://github.com/tu-usuario/CleanFatInscripcion`.

Los pasos completos, incluida la alternativa con comandos `git`, están en `COMO-SUBIR-A-GITHUB.txt`.

## Capturas de pantalla

> Guardar las 3 capturas tomadas desde Visual Studio dentro de la carpeta `capturas/` antes de entregar el enlace del repositorio.

### 1. Estado inicial del formulario
![Estado inicial](capturas/estado-inicial.png)

### 2. Formulario con un cálculo realizado
![Cálculo realizado](capturas/calculo-realizado.png)

### 3. Mensaje de validación
![Mensaje de validación](capturas/mensaje-validacion.png)


# 🧾 TestQuadient – Generador PDF con InspireCLI

Aplicación Spring Boot que permite ejecutar Quadient Inspire Designer desde una API REST para generar documentos PDF dinámicos a partir de archivos JSON. 

---

## ✅ Requisitos

| Componente              | Versión recomendada    |
|-------------------------|------------------------|
| Java JDK               | 17          |
| Maven                  | 3.9.9 bin       |
| Spring Boot            | 3.4.4                  |
| Git                    | Última versión         |
| IDE (recomendado)      | IntelliJ IDEA o VSCode |
| Sistema operativo      | Windows (recomendado)  |

> ⚠️ El uso de InspireCLI.exe requiere entorno Windows y que el binario esté accesible por el sistema.

---

## 📦 Estructura del proyecto

```
testquadient/
├── src/
│   ├── main/java/es/testquadient/
│   │   ├── controller/
│   │   ├── service/
│   └── test/java/es/testquadient/
├── pom.xml
└── README.md
```

---

## 🔧 Instalación

1. **Clonar el repositorio**
```bash
git clone https://github.com/tuusuario/testquadient.git
cd testquadient
```

2. **Configurar variables de entorno para Maven (Windows)**
- Ve a `Panel de Control > Sistema > Configuración avanzada del sistema > Variables de entorno`.
- Crea una nueva variable de sistema:
  - Nombre: `MAVEN_HOME`
  - Valor: Ruta donde instalaste Maven (por ejemplo: `C:\Program Files\Apache\maven-3.8.8`)
- Edita la variable `Path` y agrega:
  - `%MAVEN_HOME%\bin`
- Verifica:
```bash
mvn -v
```

3. **Compilar el proyecto**
```bash
mvn clean install
```

---

## 🚀 Ejecución

```bash
mvn spring-boot:run
```

Accede al servicio en `http://localhost:8080`

---

## 📥 Endpoints REST disponibles

### `POST /generar-pdf`
- Sube un archivo JSON (`MultipartFile`) que se pasará como entrada a InspireCLI.
- Respuesta: mensaje textual con el resultado de la ejecución.

### `GET /descargar-pdf`
- Descarga el archivo generado `Output1.pdf` desde la carpeta de descargas.
- Devuelve código `404` si el archivo no existe.

---

## ⚙️ Configuración requerida

- Asegúrate de que `InspireCLI.exe` esté en alguna carpeta del `PATH` del sistema.
- El servicio utilizará las siguientes rutas por defecto:
  - Plantilla WFD: `C:\Users\<usuario>\Downloads\PRACTICAS\Vital_SalesBaseTemplate.wfd`
  - JSON de entrada: `C:\Users\<usuario>\Downloads\input_dinamico.json`
  - PDF de salida: `C:\Users\<usuario>\Downloads\Output1.pdf`

---

## 🧪 Ejecutar pruebas

```bash
mvn test
```

Incluye pruebas con JUnit y Mockito:
- `InspireServiceTest`
- `InspireControllerTest`

---

## 📌 Checklist post-instalación

- [ ] Java funciona: `java -version`
- [ ] Maven funciona: `mvn -v`
- [ ] InspireCLI está en el `PATH`
- [ ] Proyecto levanta correctamente: `mvn spring-boot:run`
- [ ] Pruebas pasan sin errores


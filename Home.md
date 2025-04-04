# 🧾 TestQuadient – Generador PDF con InspireCLI

Aplicación Spring Boot que permite ejecutar Quadient Inspire Designer desde una API REST para generar documentos PDF dinámicos a partir de archivos JSON. 

---

## ✅ Requisitos

| Componente              | Versión recomendada    |
|-------------------------|------------------------|
| Java JDK               | 17 o superior          |
| Maven                  | 3.8.x o superior       |
| Spring Boot            | 3.4.x                  |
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

2. **Compilar el proyecto**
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

---

## 🛠️ Mejora futura

- Externalizar rutas y configuraciones en `application.properties`
- Añadir logging con `SLF4J`
- Documentar API con Swagger
- Añadir pruebas de integración con `MockMvc`

---

## 🧑‍💻 Contribuciones

Pull requests son bienvenidas.
Por favor abre un issue para reportar errores o sugerencias.

---

## © Licencia

MIT License. Proyecto creado con fines formativos.

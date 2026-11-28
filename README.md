# 🎟️ Venta de Entradas — API REST con Spring Boot

API REST de venta de entradas para un estadio, hecha con Spring Boot. Es un proyecto de aprendizaje: lo programé para entender cómo gestiona Spring los objetos de la aplicación (beans), los distintos ámbitos que pueden tener y cómo evitar vender más entradas de las disponibles cuando llegan varias compras a la vez.

El aforo se guarda en memoria (5 butacas), sin base de datos.

## Tecnologías

- **Lenguaje:** Java 25
- **Framework:** Spring Boot 4.1 (Spring Web MVC)
- **Gestión del proyecto:** Maven (incluye Maven Wrapper)

## Endpoints

| Método | Ruta | Descripción | Respuesta |
|---|---|---|---|
| POST | `/compras` | Compra una entrada | 201 Created / 409 Conflict si no quedan |
| GET | `/aforo` | Consulta las butacas libres | 200 |
| GET | `/hola` | Comprueba que el servidor funciona | 200 |
| GET | `/sin-inyeccion` | Crea los objetos con `new`, sin Spring, para comparar | 200 |

Compra correcta (`201 Created`):

```json
{ "mensaje": "Entrada comprada", "butacasLibres": 4, "carrito": "a1b2c", "qr": "d3e4f" }
```

Entradas agotadas (`409 Conflict`):

```json
{ "mensaje": "Entradas agotadas", "butacasLibres": 0, "carrito": null, "qr": null }
```

## Ámbitos de los beans

El proyecto usa tres beans, cada uno con un ámbito distinto:

| Clase | Ámbito | Qué significa |
|---|---|---|
| `AforoEstadio` | `singleton` | Una única instancia compartida por todas las peticiones: el aforo del estadio. |
| `CarritoCompra` | `@RequestScope` | Un carrito nuevo en cada petición HTTP, que se descarta al terminar. |
| `GeneradorQR` | `prototype` | Una instancia nueva cada vez que se pide: un QR por compra. |

`CompraService` (singleton) recibe los tres por constructor:

- `CarritoCompra` se puede inyectar directamente porque `@RequestScope` hace que Spring inyecte un **proxy** que, en cada petición, apunta al carrito de esa petición.
- `GeneradorQR` no tiene proxy: si se inyectara directamente se crearía una sola vez. Por eso se pide con `ObjectProvider<GeneradorQR>` y `getObject()`, que crea uno nuevo en cada compra.

Cada bean escribe un mensaje en la consola al crearse (`>>> Ha nacido un ...`), así se puede ver cuándo crea Spring cada uno.

## Cómo se evita la sobreventa

`AforoEstadio` es la única instancia que guarda las butacas, y sus métodos son `synchronized`:

```java
public synchronized boolean venderButaca() {
    if (butacasLibres > 0) {
        butacasLibres--;
        return true;
    }
    return false;
}
```

Así, dos peticiones simultáneas no pueden comprobar a la vez que queda una butaca y venderla las dos: la comprobación y la resta se hacen de una sola vez. Esto funciona porque la aplicación corre en un único proceso; con varias instancias haría falta controlar el aforo en una base de datos.

## Cómo ejecutarlo en local

Requisitos: **Java 25**. No hace falta instalar Maven, el proyecto incluye el wrapper.

```bash
git clone https://github.com/pesquinascordero-it/venta-entradas-spring.git
cd venta-entradas-spring
./mvnw spring-boot:run        # en Windows: mvnw.cmd spring-boot:run
```

El servidor arranca en `http://localhost:8080`.

```bash
curl http://localhost:8080/aforo
curl -X POST http://localhost:8080/compras
```

Al reiniciar el servidor, el aforo vuelve a 5 butacas.

## Estructura

```
src/main/java/com/pesquinascordero/entradas/
├── EntradasApplication.java   # punto de entrada
├── CompraController.java      # POST /compras y GET /sin-inyeccion
├── AforoController.java       # GET /aforo
├── HolaController.java        # GET /hola
├── CompraService.java         # lógica de la compra
├── AforoEstadio.java          # aforo (singleton, synchronized)
├── CarritoCompra.java         # carrito (request scope)
├── GeneradorQR.java           # QR (prototype)
├── RespuestaCompra.java       # respuesta de la compra (record)
└── EstadioAforo.java          # respuesta del aforo (record)
```

## Qué he aprendido

- Qué es la inyección de dependencias y por qué es mejor que crear los objetos con `new`.
- Los ámbitos de los beans: qué estado se comparte (singleton) y cuál es propio de cada petición (request) o de cada uso (prototype).
- Cómo usar beans de ámbito más corto dentro de un singleton: proxy con `@RequestScope` y `ObjectProvider` con `prototype`.
- Proteger el estado compartido con `synchronized` y sus límites.
- Usar códigos HTTP con significado: 201 Created y 409 Conflict.

## Próximos pasos

- [ ] Guardar el aforo en una base de datos y controlar la concurrencia ahí (bloqueo pesimista u optimista).
- [ ] Añadir un test que lance muchas compras a la vez y compruebe que nunca se venden más de 5.
- [ ] Devolver las butacas restantes desde el propio `venderButaca()`, para que el número sea exacto con compras simultáneas.
- [ ] Usar una excepción u `Optional` en lugar de devolver `null` cuando se agotan las entradas.

---
Autor: **Pablo Esquinas Cordero** · [LinkedIn](https://www.linkedin.com/in/pablo-esquinas-cordero)

# Del wireframe al almacenamiento de películas con SQLite

## Objetivo

Aprender a relacionar las pantallas de CineExplorer con una base de datos local y comprender las operaciones de creación, consulta, actualización y eliminación de registros.

## Requisitos

- Android Studio y un proyecto Android.
- Conocimientos básicos de Java y SQL.
- Emulador o dispositivo de pruebas.
- Boceto físico y wireframe digital de la aplicación.

Esta guía presenta una práctica propuesta. Los resultados se documentarán después de realizar las pruebas.

## 1. Relacionar las pantallas con los datos

El wireframe permite identificar qué información necesita cada pantalla:

- **Géneros:** identificador y nombre de cada categoría.
- **Lista de películas:** identificador, título y año de las películas del género seleccionado.
- **Detalles:** título, año, sinopsis y directores de la película elegida.

También deben representarse los estados de carga, ausencia de resultados y error de conexión.

## 2. Diseñar las tablas y relaciones

Para comenzar, se utilizarán tres tablas:

- **pelicula:** almacena los datos principales de cada película.
- **genero:** almacena las categorías cinematográficas.
- **pelicula_genero:** relaciona películas y géneros.

Una película puede tener varios géneros y un género puede contener muchas películas. La tabla intermedia representa esta relación sin duplicar toda la información.

Los directores podrán incorporarse posteriormente mediante una tabla `director` y otra `pelicula_director`.

## 3. Crear la base de datos

Crear una clase llamada `PeliculasDbHelper` que extienda `SQLiteOpenHelper`.

Su constructor debe indicar el nombre de la base y su versión:

```java
public PeliculasDbHelper(Context context) {
    super(context, "cineexplorer.db", null, 1);
}
```

En `onCreate(SQLiteDatabase db)`, ejecutar cada instrucción SQL por separado mediante `db.execSQL()`:

```sql
CREATE TABLE pelicula (
    id INTEGER PRIMARY KEY,
    titulo TEXT NOT NULL,
    anio INTEGER,
    sinopsis TEXT
);

CREATE TABLE genero (
    id INTEGER PRIMARY KEY,
    nombre TEXT NOT NULL UNIQUE
);

CREATE TABLE pelicula_genero (
    pelicula_id INTEGER NOT NULL,
    genero_id INTEGER NOT NULL,
    PRIMARY KEY (pelicula_id, genero_id),
    FOREIGN KEY (pelicula_id)
        REFERENCES pelicula(id) ON DELETE CASCADE,
    FOREIGN KEY (genero_id)
        REFERENCES genero(id) ON DELETE CASCADE
);
```

Activar las restricciones de claves foráneas dentro de la clase:

```java
@Override
public void onConfigure(SQLiteDatabase db) {
    super.onConfigure(db);
    db.setForeignKeyConstraintsEnabled(true);
}
```

También debe implementarse `onUpgrade()`. En futuras versiones, este método deberá incluir migraciones que conserven los datos necesarios. No se deben borrar las tablas automáticamente como solución general.

Los ejemplos siguientes son fragmentos para integrar en la capa de datos; no constituyen una aplicación completa.

## 4. Insertar información de prueba

Abrir la base con `getWritableDatabase()` y utilizar datos ficticios.

Suponiendo que `db` representa la base abierta:

```java
ContentValues datos = new ContentValues();
datos.put("id", 101);
datos.put("titulo", "Rumbo al horizonte");
datos.put("anio", 2024);
datos.put("sinopsis", "Película ficticia para la práctica.");

long resultado = db.insert("pelicula", null, datos);
```

Un resultado de `-1` indica que la inserción falló.

Registrar también un género y su relación:

```java
ContentValues genero = new ContentValues();
genero.put("id", 1);
genero.put("nombre", "Aventura");
db.insertOrThrow("genero", null, genero);

ContentValues relacion = new ContentValues();
relacion.put("pelicula_id", 101);
relacion.put("genero_id", 1);
db.insertOrThrow("pelicula_genero", null, relacion);
```

Ejecutar esta carga una sola vez sobre una base de pruebas vacía. Si estas inserciones forman una única operación, agruparlas en una transacción para evitar registros parciales.

## 5. Consultar películas por género

Utilizar una consulta con parámetros:

```java
String sql =
    "SELECT p.id, p.titulo, p.anio " +
    "FROM pelicula p " +
    "JOIN pelicula_genero pg ON p.id = pg.pelicula_id " +
    "WHERE pg.genero_id = ? ORDER BY p.titulo";

try (Cursor cursor =
         db.rawQuery(sql, new String[]{"1"})) {
    while (cursor.moveToNext()) {
        String titulo = cursor.getString(
            cursor.getColumnIndexOrThrow("titulo")
        );
        // Agregar el resultado al modelo del listado.
    }
}
```

Los parámetros evitan concatenar directamente valores externos en la consulta. El bloque `try` cierra el Cursor al terminar.

Realizar el acceso a la base de datos en segundo plano y actualizar los elementos visuales desde el hilo principal.

Al seleccionar una película, utilizar su identificador para consultar sus detalles.

## 6. Actualizar y eliminar registros

Actualizar el título de la película de prueba:

```java
ContentValues cambios = new ContentValues();
cambios.put("titulo", "Rumbo al horizonte: edición revisada");

int actualizadas = db.update(
    "pelicula",
    cambios,
    "id = ?",
    new String[]{"101"}
);
```

Eliminar únicamente ese registro:

```java
int eliminadas = db.delete(
    "pelicula",
    "id = ?",
    new String[]{"101"}
);
```

Verificar cuántas filas fueron afectadas. Para este ejemplo se espera una.

Estas operaciones enseñan CRUD; no implican que el usuario de CineExplorer vaya a editar el catálogo obtenido de la API.

## 7. Realizar las pruebas

Comprobar lo siguiente:

1. La película aparece al consultar el género Aventura.
2. El registro permanece después de cerrar y abrir la aplicación.
3. La clave primaria impide repetir el mismo identificador.
4. Las claves foráneas impiden crear relaciones con películas inexistentes.
5. La actualización cambia únicamente el registro seleccionado.
6. La eliminación retira la película y sus relaciones de género.
7. Una consulta sin resultados muestra un mensaje comprensible.

Registrar los resultados reales. No marcar como superada una prueba que todavía no se haya ejecutado.

SQLite conserva datos locales, pero no sincroniza automáticamente la información con una API. Esa actualización requiere lógica adicional.

## 8. Documentar la práctica y relacionarla con la informática forense

Adjuntar:

- Fotografía del boceto físico.
- Wireframe digital.
- Esquema de las tablas.
- Capturas de las pruebas.
- Explicación de los errores encontrados y sus soluciones.

Las bases de datos pueden contener información útil para analizar acontecimientos. Sin embargo, cada campo debe interpretarse según su finalidad.

Por ejemplo, la fecha en que se guardó una película no demuestra que el usuario la haya visto.

Moreno et al. (2018) explican la importancia de preservar, verificar y documentar las evidencias digitales. Revisar una base durante el desarrollo no equivale a realizar una adquisición forense.

## Relación con la arquitectura

La interfaz presenta la información y recibe las acciones del usuario. La capa de datos administra las consultas y el almacenamiento.

Esta separación permite mantener el código organizado y evita concentrar toda la lógica en una Activity (Android Developers, s. f.-b).

Para estudiar los fundamentos se utiliza SQLite directamente. La documentación recomienda Room como una capa de abstracción para trabajar con SQLite en aplicaciones Android (Android Developers, s. f.-a).

## Referencias

Android Developers. (s. f.-a). *Cómo guardar datos con SQLite*. Google.
https://developer.android.com/training/data-storage/sqlite?hl=es-419

Android Developers. (s. f.-b). *Guía de arquitectura de apps*. Google.
https://developer.android.com/topic/architecture?hl=es-419

Moreno, J., Leguias, I., & Vargas-Lombardo, M. (2018). Revisión sobre la forensía digital en dispositivos móvil con sistemas operativos Android. *I+D Tecnológico, 14*(2), 74–83.
https://doi.org/10.33412/idt.v14.2.2076
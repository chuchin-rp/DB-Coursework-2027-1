# Reporte de vulneración (versión académica)

> **Nota del repositorio:** Este reporte se publica con fines educativos. El
> sitio real auditado, su dominio, y cualquier credencial, correo o ruta de
> acceso se omitieron de forma deliberada para no exponer datos de terceros.
> Lo que se conserva es la metodología y la lección de seguridad.

El proceso de auditoría se documentó de la siguiente manera.

## 1. Preparación de herramientas

- Se verificó con `python --version` que Python estuviera instalado (sqlmap está escrito en Python).
- Se instaló **sqlmap** para probar inyección SQL en formularios.
- Se instaló **wafw00f** para identificar si un WAF protege al sitio objetivo.
- Se instaló **Go** y luego **Nuclei** para un escaneo de vulnerabilidades por plantillas.

## 2. Selección del sitio objetivo

Se buscó un sitio web público con un formulario de inicio de sesión
(usuario y contraseña), similar al que se construyó en las prácticas 6, 7 y 8,
para practicar una inyección SQL. **El sitio real se mantiene anónimo.**

Se escaneó el formulario con sqlmap:

```
sqlmap -u "<URL-OBJETIVO>" --batch --forms --crawl=2
```

- `--batch`: responde automáticamente a las preguntas en lugar de detenerse en cada una.
- `--forms`: busca y prueba los campos de formularios HTML como posibles puntos de inyección.
- `--crawl=2`: rastrea enlaces hasta una profundidad de 2 para descubrir más rutas y formularios.

**Resultado:** ningún parámetro resultó inyectable.

Se usó wafw00f para detectar un WAF:

```
wafw00f -a -v <URL-OBJETIVO>
```

- `-a`: busca todos los WAF posibles en vez de detenerse en el primero.
- `-v`: salida detallada.

**Resultado:** no se detectó un WAF (lo que no garantiza que no exista uno en modo "stealth").

Se probó con Nuclei:

```
nuclei -u <URL-OBJETIVO> -rl 20 -o salida.txt
```

**Resultado:** 49 coincidencias de severidad "info" y "low".

## 3. Hallazgo principal y lección

Nuclei marcó una advertencia de **nivel medio** con la plantilla `git-config`:
detecta cuando el archivo `.git/config` de un servidor es accesible
públicamente por HTTP.

Cuando el directorio `.git/` queda expuesto, una persona puede reconstruir el
repositorio completo (código fuente, historial de commits y ramas) con
herramientas como **git-dumper**. Esto no da ejecución de código ni control del
servidor por sí mismo, pero **sí es una filtración de información sensible**: en
el historial pueden quedar credenciales de base de datos, llaves de API, tokens
o contraseñas "borradas" en un commit posterior que siguen en el historial.

> Los datos reales encontrados en el repositorio del sitio auditado (dominios,
> correos, servidores, puertos y credenciales) **se omiten de este reporte** por
> responsabilidad y para no exponer a un tercero.

## 4. Buenas prácticas (conclusión)

- Nunca dejar el directorio `.git/` accesible por HTTP en un servidor en producción.
- Nunca escribir credenciales en texto plano en el código ni en comentarios; usar variables de entorno y rotarlas con regularidad.
- Revisar el historial de commits para eliminar secretos que se hayan filtrado alguna vez.
- Cerrar o filtrar los puertos de base de datos que no deban ser públicos.

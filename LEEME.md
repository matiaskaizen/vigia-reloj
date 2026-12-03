# Reloj del vigía

Le da la hora al vigía de sitios, que está en un repositorio privado. GitHub no corre los horarios de los repositorios privados en cuentas gratis; este repositorio público sí, y lo único que hace es pedirle al vigía que corra: cada hora el control rápido y a las 7:40 (Uruguay) el completo.

Acá no hay sitios ni resultados. Usa el secreto `VIGIA_PAT`: un token de GitHub que solo puede correr las acciones de `vigia-sitios`. Cuando el token vence, este flujo falla y GitHub manda el mail del error: hay que crear uno nuevo y guardarlo con `gh secret set VIGIA_PAT --repo matiaskaizen/vigia-reloj`.

# Evidencias de validación

Sello Libertador, ampliación individual de automatización y seguridad.

**Fecha de observación:** 17 de diciembre de 2026.  
**Entorno:** GitHub Actions, rama principal del repositorio de desarrollo privado.  
**Ejecución:** Blockchain CI, número 6.  
**Estado:** completada con éxito.

## Foundry

Resultados registrados en la ejecución posterior a la integración:

| Conjunto | Aprobadas | Fallidas | Omitidas |
| --- | ---: | ---: | ---: |
| Módulo A: multifirma y emisores | 8 | 0 | 0 |
| Módulo B: emisión y registro | 9 | 0 | 0 |
| Módulo C: verificación y Merkle | 8 | 0 | 0 |
| Integración real A, B y C | 4 | 0 | 0 |
| Total | 29 | 0 | 0 |

Extracto del resultado de Foundry, sin datos internos de ejecución:

```text
Ran 4 test suites
29 tests passed, 0 failed, 0 skipped (29 total tests)
```

Las 25 pruebas académicas se ejecutan mediante adaptadores de Foundry. Las cuatro pruebas de integración adicionales ejercitan las implementaciones reales, no los simulacros, en una máquina virtual local.

## Slither

| Indicador | Resultado |
| --- | --- |
| Contratos analizados | 19 |
| Detectores ejecutados | 100 |
| Observaciones reportadas | 10 |
| Hallazgos bloqueantes de impacto alto | Ninguno según el umbral configurado |
| Estado del trabajo | Aprobado |

Las observaciones incluyen el uso de marcas temporales, llamadas de bajo nivel, operaciones en bucles, ensamblador, comparaciones estrictas, eventos relacionados con llamadas externas y posibles variables inmutables. Estas categorías requieren revisión técnica; no se afirma que todos los hallazgos sean falsos positivos.

El análisis contempla filtros para excluir hallazgos exclusivamente relacionados con dependencias de terceros y componentes de prueba.

## SonarCloud

| Alcance | Quality Gate | Observaciones nuevas reportadas |
| --- | --- | ---: |
| Pull request de la mejora individual | Aprobado | 0 |
| Rama principal después de la integración | Aprobado | 45 |

SonarCloud reportó cero Security Hotspots en ambas comprobaciones. En la rama principal hay incidencias pendientes de revisión. SonarCloud muestra 0,0 % de cobertura en el código nuevo porque no se presentó una métrica de cobertura compatible en su análisis; las 29 pruebas aprobadas representan casos ejecutados, no porcentaje de cobertura.

## Límites de la evidencia

Los resultados proceden de la consulta de los trabajos de GitHub Actions y del estado de los controles de SonarCloud. Se publican como transcripción resumida, sin copiar logs, informes privados completos ni enlaces que requieran autorización de acceso. El repositorio público no ejecuta estas pruebas porque no contiene los contratos grupales.

La aprobación de las verificaciones no demuestra ausencia de vulnerabilidades ni sustituye una auditoría independiente. Las pruebas de integración de Foundry tampoco sustituyen el escenario JavaScript de Remix para el cifrado, el procesamiento de enlaces y el comportamiento fuera de cadena.

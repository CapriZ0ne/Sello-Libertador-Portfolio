# Diseño de pruebas y metodología de seguridad

La ampliación conserva los contratos originales y separa la ejecución automatizada de la lógica de negocio.

## Estrategia de pruebas

El diseño combina dos niveles:

1. Pruebas unitarias aisladas para los componentes de multifirma, registro, verificación y Merkle.
2. Pruebas de integración con las dependencias reales de los módulos A, B y C para detectar errores de interacción que podrían pasar inadvertidos al usar simulacros.

### Casos de integración incorporados

| Caso | Comprobaciones |
| --- | --- |
| Autorización, emisión, verificación y revocación | Impedir emisión sin autorización; emitir y verificar; detectar modificación del documento; comprobar suspensión, reactivación y revocación. |
| Revocación de un emisor | Impedir nuevas emisiones después de revocar los permisos; conservar la validez histórica de títulos previamente emitidos. |
| Lotes Merkle | Anclar una raíz de lote, comprobar la inclusión de una credencial, rechazar un compromiso alterado y confirmar que no se creó un registro individual. |
| Pausa de emergencia | Rechazar pausa por un emisor sin privilegios, aprobar pausa por multifirma, bloquear la emisión durante la pausa y comprobar la reanudación. |

Las pruebas no utilizan credenciales reales de estudiantes ni una red blockchain pública.

## Ejecución en el repositorio privado

Las versiones utilizadas son Solidity 0.8.20, Foundry v1.3.6, OpenZeppelin Contracts 5.1.0 y Slither 0.11.3. Para evitar la ejecución de scripts de compilación durante la instalación de paquetes de Python, el pipeline utiliza paquetes binarios precompilados.

Fragmentos de comandos representativos del flujo de automatización:

```bash
forge test -vv
python -m pip install --only-binary :all: slither-analyzer==0.11.3
slither . --fail-high --json slither-report.json
```

El comando de análisis real añade filtros de alcance para las dependencias externas y los componentes exclusivos de prueba. Estos comandos describen el trabajo técnico y requieren el repositorio de desarrollo autorizado; no son instrucciones para ejecutar el portafolio documental.

## Integración y seguimiento

- Los cambios se trabajan en una rama separada.
- La solicitud de integración activa pruebas y verificaciones de seguridad.
- Los trabajos generan artefactos de evidencia.
- Las observaciones se revisan antes de incorporar los cambios a la rama principal.
- Los scripts originales de Remix permanecen disponibles para realizar comprobaciones complementarias.

La automatización no modifica los contratos académicos, el modelo de autorización ni los datos almacenados en cadena.

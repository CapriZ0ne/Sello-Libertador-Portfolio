# Sello Libertador | Portafolio Blockchain

**Matías León Schnettler** · Ingeniería Informática

Caso de estudio de un proyecto académico colaborativo de la Universidad Bernardo O'Higgins para verificar credenciales académicas mediante contratos inteligentes. Esta presentación destaca mi participación en el Bloque C y la ampliación individual posterior de pruebas automatizadas y seguridad.

El repositorio público documenta el trabajo sin distribuir el código fuente de la entrega grupal. No corresponde a un servicio oficial en producción ni utiliza títulos reales.

## Resultados verificados

Validación realizada el 17 de diciembre de 2026 en la rama principal del repositorio privado de desarrollo.

| Comprobación | Resultado |
| --- | --- |
| Compilación Solidity 0.8.20 | Aprobada |
| Pruebas unitarias | 25 de 25 |
| Pruebas de integración adicionales | 4 de 4 |
| Total Foundry | 29 de 29 |
| Slither | Aprobado según el umbral de impacto alto |
| SonarCloud | Quality Gate aprobado |

Los resultados son un resumen de las ejecuciones reales de CI, no una certificación de seguridad. Slither reportó 10 observaciones no bloqueantes. Más detalles en [evidencias de validación](docs/Evidencias.md).

## Arquitectura conceptual

```mermaid
flowchart LR
    A["A: Multifirma y emisores"]
    B["B: Registro de credenciales"]
    C["C: Verificador"]
    D["C: Anclaje de lotes Merkle"]
    E["Persona verificadora"]
    A -->|"Autoriza emisores"| B
    A -->|"Consulta histórica"| C
    A -->|"Autoriza anclajes"| D
    B -->|"Estado y compromiso"| C
    E -->|"Verifica credencial"| C
    E -->|"Verifica inclusión"| D
```

Los contratos manejan identificadores, compromisos criptográficos y estados de credenciales. El documento de ejemplo se procesa fuera de la cadena. El uso de árboles de Merkle permite comprobar la inclusión de una credencial en un lote sin registrar individualmente cada título en ese esquema.

## Participación

### Proyecto académico colaborativo

- Bloque C: verificación de credenciales y escenarios de integración.
- Trabajo con compromisos criptográficos, pruebas de inclusión mediante Merkle y conexión con los módulos de administración y registro.
- Los bloques A, B y C forman parte del trabajo colectivo y no se atribuyen individualmente.

### Ampliación individual posterior

- Adaptación de las 25 pruebas unitarias originales de Remix a la ejecución automatizada con Foundry.
- Incorporación de cuatro pruebas de integración sobre las implementaciones reales de los módulos.
- Configuración de un pipeline de integración continua con GitHub Actions.
- Análisis estático con Slither y verificación adicional con SonarCloud.
- Generación de informes de CI y corrección de observaciones en la configuración del pipeline.

El desarrollo posterior se realizó con apoyo de herramientas de IA, manteniendo la lógica original de los contratos.

## Integración continua

```mermaid
flowchart TD
    P["Cambio o pull request"] --> F["Compilar con Foundry"]
    P --> S["Análisis estático con Slither"]
    F --> T["Pruebas unitarias e integración"]
    T --> R["Resultados de pruebas"]
    S --> Q["Informe de seguridad"]
    P --> N["Quality Gate SonarCloud"]
    R --> V["Revisión antes de integrar"]
    Q --> V
    N --> V
```

El pipeline bloquea el trabajo si fallan las pruebas o si Slither detecta hallazgos de impacto alto. Los informes se guardan como artefactos de GitHub Actions. El análisis de SonarCloud complementa las verificaciones.

**Tecnologías:** Solidity, Ethereum, Foundry, Remix IDE, OpenZeppelin, JavaScript, Git, GitHub Actions, Slither y SonarCloud.

## Documentación

- [Evidencias de las ejecuciones verificadas](docs/Evidencias.md)
- [Diseño de pruebas y metodología de seguridad](docs/Metodologia.md)

## Alcance y autoría

El proyecto original se desarrolló en equipo a partir del [repositorio base académico](https://github.com/ser-web/sello-libertador). Ese enlace corresponde al material inicial y no a nuestra entrega final.

El repositorio de desarrollo completo se mantiene privado por respeto a la autoría y las condiciones de publicación del trabajo académico. Esta copia pública contiene exclusivamente documentación del caso de estudio y resultados resumidos, sin contratos, datos personales de terceros, credenciales, artefactos privados ni historial Git del código grupal.

Contacto profesional: a través del perfil de GitHub asociado a este repositorio.

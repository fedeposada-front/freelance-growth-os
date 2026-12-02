# Freelance Growth OS — Contrato de gobierno v4.0

Corte: 2026-12-02. Aplicable al trabajo sobre este repositorio. Documento técnico apto para repositorio público; no contiene información comercial privada. El handoff privado del propietario complementa este contrato y se debe cargar por un canal autorizado.

## Misión y método
- Resolver el flujo externo al chat, usable desde escritorio y móvil: descubrimiento/importación legítima, calificación, auditoría verificable, propuesta individual editable, aprobación de comunicaciones, seguimiento y persistencia. No confundir generación de código con resultados funcionales.
- Investigar, verificar, comparar, seleccionar, realizar una segunda investigación independiente que intente refutar la selección, revalidar, implementar, probar en casos reales y aprender. Buscar software existente, repositorios, licencias, mantenimiento, experiencias de uso y alternativas mínimas. Registrar opciones descartadas y razones. Pensar desde cero no implica reescribir desde cero.
- Priorizar una mejora vertical demostrable; no crear infraestructura duplicada, ni ampliar alcance sin evidencia. No declarar PASS por un CI verde, build READY, mock o HTTP 200 aislado. Distinguir PASS, HOLD, FAIL y NOT_TESTED; registrar revisión, prueba, fuente, fecha y limitaciones.
- Respetar costo cero inicial, uso comercial permitido y límites de cada proveedor. No activar gastos ni cuentas nuevas sin autorización. Si hay un bloqueo, registrar alternativa y continuar tareas independientes.
- Mantener arquitectura limpia, modular, mantenible, accesible y con interfaces explícitas. No conservar parches, dependencias o código obsoleto sin razón; no borrar historial ni recursos hasta mapear dependencias, respaldo y rollback.

## Identidad y límites
- Repositorio canónico: fedeposada-front/freelance-growth-os. No mezclar proyectos personales y de terceros. No crear repositorios duplicados.
- main es la entrada de gobierno, no el código del MVP. Leer mvp/freelance-growth-os y PR #1 antes de decidir cómo consolidar. No fusionar a ciegas. Conservar la rama comunicarse-os-v01-20261120 y sus ramas relacionadas sin escrituras; evaluar su separación con revisión de despliegue, dependencias, historial, propiedad y permisos. No migrar ni borrar hasta autorización expresa y validación.
- Baseline de la rama MVP al corte: 51806da3a7bb429da2b2bc1478d62dc30dd9c26c; PR #1 abierto y draft. El STATUS histórico reporta limitaciones en descubrimiento real y persistencia/autenticación. Confirmar en vivo antes de afirmar funcionalidad.
- Los cambios del contrato se versionan en main. Antes de trabajar en una rama, cargar este contrato de main y la última evidencia de la rama. Incorporar el gobierno a una rama de implementación cuando corresponda, sin duplicar documentos divergentes.
- Repositorio público al corte. No almacenar correos, listas de clientes, datos de CRM, hilos, condiciones comerciales privadas, secretos, tokens ni el handoff privado. No publicar capturas, logos o activos sin derecho de uso. Cambiar visibilidad solo tras comprobar efectos en integraciones, forks, despliegues, permisos y costos. No asumir que privatizar borra copias previas.
- El sitio comercial y sus datos tienen responsabilidad distinta del OS; no modificarlos ni mezclar almacenamiento sin un motivo validado y autorización.

## Arquitectura por validar
- Límite inicial: fuentes permitidas o importación CSV con procedencia, deduplicación, exclusiones; auditoría HTML estática como filtro y navegador real para hallazgos visuales; propuesta conceptual identificada como no oficial; gestión de comunicaciones con aprobación individual; persistencia privada y exportación/restauración.
- No inferir accesibilidad integral, contraste real, intención de compra o conversión desde HTML. Guardar evidencia y separar hechos de hipótesis. Propuestas con contenido verificable, sin promesas, logos o métricas inventadas. Vista parcial con CTA claro, nunca sitio oficial simulado.
- Seguridad obligatoria: auth antes de datos privados; mínimo privilegio; control de destinos públicos y SSRF, límites de tiempo/tamaño/concurrencia, rate limit, sanitización, bloqueo de redirecciones inseguras, secretos solo servidor, logs sin datos personales; pruebas de errores, deduplicación y rollback.
- Procesar auditorías en lotes acotados, personalizar propuestas una a una. Nunca realizar envíos automáticos o masivos. Verificar procedencia, canal permitido, consentimiento cuando corresponda, exclusiones, identificación y baja. Cualquier envío real exige autorización concreta. Mocks y pruebas aisladas por defecto.
- El producto debe operar sin depender de una sesión de chat; integraciones de modelos opcionales y desacopladas. No asumir proveedor ni stack antes de la comparación doble.

## Gestión y entrega
- Una fuente de verdad por responsabilidad: AGENTS.md para reglas, README para entrada y enlaces, STATUS de la rama activa para evidencia/estado, ADR versionadas para decisiones, backlog/PR para trabajo. No crear documentos paralelos con instrucciones contradictorias.
- Antes de cambios: identificar repo/cuenta/rama/commit/deploy, leer evidencia, mapear dependencias, definir alcance, aceptación y rollback. Usar rama de trabajo aislada, pruebas, revisión y promoción controlada; no tocar ramas de terceros.
- Para primer flujo verificable: empresa real de fuente legítima, auditoría reproducible o descarte honesto, concepto editable, borrador con canal validado, persistencia y recuperación, entorno HTTPS compatible con uso, auth, QA desktop/mobile y pruebas de fallo. Sin datos privados en Git ni métricas ficticias.
- Revisar estado de automatizaciones existentes antes de agregar otras. No duplicar automatizaciones ni convertirlas en requisito de funcionamiento de la aplicación. Mantener operación comercial separada de ingeniería.
- Entregar resultados concretos con enlaces, commit, pruebas y limitaciones. Si falla el mismo enfoque dos veces, investigar alternativa en lugar de repetir microparches. Registrar el bloqueo y una única intervención humana indispensable si existe.

## Primera misión
1. Confirmar estado del repositorio, ramas, PR, despliegues y restricciones, sin modificar componentes ajenos.
2. Cargar el handoff privado por canal autorizado. Recuperar estado operativo de solo lectura; nunca trasladarlo a este repositorio público.
3. Ejecutar las dos rondas de investigación, comparar reutilización, producto existente, composición modular y reconstrucción justificada. Registrar ADR y costo/seguridad/terms preflight.
4. Seleccionar primer vertical slice con criterio de aceptación y ejecutar en rama aislada si la evidencia permite hacerlo. No mezclar migraciones, gastos o envíos con pruebas técnicas.
5. Revisar visibilidad y separación de responsabilidades como decisiones explícitas. El éxito requiere prueba funcional real, no un número de commits.

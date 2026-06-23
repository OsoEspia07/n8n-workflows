# n8n Automation Workflows

Coleccion de flujos de trabajo para automatizacion de procesos, integracion de APIs y orquestacion de agentes de IA construidos en n8n.

## Descripcion

Este repositorio centraliza automatizaciones listas para importar, demostrando el uso de:
- Mensajeria instantanea (WhatsApp Cloud API).
- Automatizacion de correo (Gmail API).
- Conexion de bases de datos relacionales con endpoints REST.
- Orquestacion de agentes con Modelos de Lenguaje (OpenAI).

## Flujos de Trabajo Incluidos

1. WhatsApp Stickynote y Agente IA (whatsapp-stickynote-automation.json)
   - Automatiza un agente de soporte e informacion mediante WhatsApp, gestiona persistencia en Supabase/PostgreSQL y responde consultas utilizando IA basada en datos web.
2. Agente Conversacional Avanzado (agent-n8n-conversational.json)
   - Asistente conversacional con memoria y flujos logicos condicionales para consultas de clientes.
3. Envio y Encolado en Gmail (gmail-manual-sender.json)
   - Gestiona el envio secuencial de correos desde base de datos, implementando colas y retrasos preventivos.
4. Integraciones Comerciales (Lc-app)
   - lc-app-core-workflow.json: Procesa correos entrantes, extrae datos de pedidos en PDF y gestiona soporte.
   - lc-app-endpoints-integration.json: Sincroniza inventario y CRM mediante endpoints REST en Spring Boot.
   - lc-app-direct-connection.json: Disparadores HTTP y Webhooks directos hacia PostgreSQL.

## Como Utilizar

Todos los flujos estan en formato JSON estándar:
1. En n8n, crea un nuevo flujo de trabajo.
2. Selecciona Import from File e importa el archivo JSON deseado.
3. Configura tus propias credenciales en los nodos correspondientes.

Nota de Seguridad: Todos los archivos han sido sanitizados y no contienen claves privadas, tokens ni contraseñas.

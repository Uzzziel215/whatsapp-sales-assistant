# Cecosur — Asistente Conversacional de Ventas por WhatsApp

Asistente conversacional de ventas por WhatsApp para una comercializadora industrial de capacitación y seguridad industrial. El bot cualifica clientes, responde dudas del catálogo y hace handoff a agentes humanos cuando detecta intención de compra o necesidad de soporte.

## Arquitectura

- **Orquestación:** n8n (flujos de trabajo automatizados)
- **IA:** Google Vertex AI (Gemini) para generación de respuestas conversacionales
- **CRM:** Chatwoot para gestión de conversaciones y handoff humano
- **Mensajería:** WhatsApp Cloud API (Meta Graph API)
- **Notificaciones:** Email HTML para alertas de compra y soporte

## Flujos incluidos

| Archivo | Descripción |
|---------|-------------|
| `Flujo Principal Chatbot Ventas.json` | Flujo principal: recebe mensaje → Gemini genera respuesta → envía a WhatsApp + guarda en Chatwoot |
| `CRON_ Alarma Soporte V5 (Anti-Ghost).json` | Cron anti-ghosting: alerta si un cliente espera respuesta humana > N minutos |
| `CRON_ Nudge Abandonados.json` | Re-engagement de conversaciones abandonadas |
| `Chatwoot Listener_ Reset Bot.json` | Webhook listener para resetear el estado del bot |
| `Snooze Listener V3.3_ Chatwoot -_ WhatsApp (Voz).json` | Snooze/pausa del bot para intervención humana |

## Notas

- Todos los nombres de empresa, URLs, emails y datos de catálogo fueron anonimizados para publicación en portafolio. Los flujos usan placeholders como `[EMPRESA]`, `[ASESOR]`, `[DIRECCION]`.
- Los flujos JSON son exportaciones de n8n — importar directamente en una instancia de n8n para revisar la lógica.

## Licencia

Uso personal — todos los derechos reservados.

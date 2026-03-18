# AI Sales Assistant - Odoo CRM & RAG Architecture

Este repositorio contiene la arquitectura lógica de un **Agente Inteligente de Ventas** diseñado para optimizar el análisis de oportunidades dentro de **Odoo Enterprise CRM**.

## 🛡️ Aviso de Privacidad y Seguridad
Este proyecto es una **Arquitectura de Referencia**. 
- **Privacidad:** Toda la información confidencial, nombres de clientes reales, IDs de usuario y datos financieros han sido eliminados o sustituidos por placeholders genéricos.
- **Seguridad:** El archivo JSON del flujo no contiene credenciales activas, tokens de API ni URLs de instancias privadas.
- **Propiedad Intelectual:** La terminología estratégica ha sido anonimizada utilizando conceptos estándar de la industria (MEDDIC/SPIN) para proteger la metodología interna de la empresa.

## 🚀 Propósito del Proyecto
El objetivo es eliminar la fricción en ventas consultivas complejas. El agente audita automáticamente las oportunidades en el CRM, analiza el contexto del historial de mensajes (Chatter) y sugiere el próximo **Objetivo Estratégico** para avanzar al cierre, identificando riesgos de estancamiento de forma inmediata.

## 🛠️ Stack Tecnológico
- **Orquestador:** n8n (Flujo de ~35 nodos lógicos).
- **IA Generativa:** Google Gemini Pro (Modelo de lenguaje y Embeddings).
- **Memoria Vectorial (RAG):** Supabase Vector Store (Configuración de base de datos por Luis Noguera).
- **ERP:** Odoo CRM (Integración vía API para lectura y escritura).

## 🧠 Características Principales
1. **Análisis de Sentimiento:** Procesa el Chatter de Odoo para detectar la evolución del interés del cliente.
2. **Auditoría Metodológica:** Compara el estado de la venta contra el Sales Playbook cargado en la memoria vectorial.
3. **Salida Estructurada:** Genera un diagnóstico visual en HTML directamente en el muro de la oportunidad en Odoo.
4. **Manejo de Errores:** Rutas lógicas para casos con información insuficiente o errores de conexión.

## 📋 Cómo utilizar este repositorio
1. Importa el archivo `workflow.json` en tu instancia de n8n.
2. Configura tus propias credenciales para Google Gemini, Supabase y Odoo.
3. Asegúrate de mapear los IDs de los campos personalizados de tu CRM en los nodos de configuración.

---
**Autor:** Emilio Iñaki Jiménez Guarneros  
**Colaboración en DB:** Luis Noguera
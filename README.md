[Uploading README(MVP).md…]()
# Analizador de CV con IA

Proyecto MVP desarrollado como entregable del bootcamp de Data Science & Machine Learning en **4Geeks Academy** (Junio 2026).

## Descripción

Una herramienta web que analiza la compatibilidad entre un CV y una oferta de trabajo usando inteligencia artificial. El usuario pega su CV y la descripción del puesto, y recibe un score de compatibilidad del 0 al 100 junto con sugerencias concretas de mejora.

## Problema que resuelve

Los candidatos junior de tecnología no saben si su CV está bien orientado para una oferta específica, lo que lleva a postulaciones genéricas que rara vez pasan los filtros iniciales de selección.

## Demo rápida

1. Abre `analizador_cv.html` en tu navegador
2. Ingresa tu API Key de Anthropic
3. Pega tu CV y la oferta de trabajo
4. Haz clic en **Analizar compatibilidad**
5. Revisa el score y las sugerencias

## Archivos del proyecto

```
├── analizador_cv.html     # Aplicación web (abrir directo en el navegador)
├── Planificador_MVP.docx  # Planificador de producto completado
├── Requisitos_MVP.docx    # Documento de requisitos generado con IA
└── README.md              # Este archivo
```

## Stack tecnológico

| Componente | Tecnología |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (Vanilla) |
| IA | Anthropic Claude API (`claude-sonnet-4-6`) |
| Despliegue | Archivo estático — no requiere servidor |

## Cómo usar

### Requisitos

- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Una API Key de Anthropic → [console.anthropic.com](https://console.anthropic.com)

### Pasos

```bash
# No requiere instalación. Solo abre el archivo:
open analizador_cv.html
```

Ingresa tu API Key en el campo correspondiente (no se almacena en ningún lado, solo se usa en memoria durante la sesión).

## Características del MVP

- Campo de texto para pegar el CV completo
- Campo de texto para pegar la descripción de la oferta
- Score de compatibilidad visual con código de color (verde / amarillo / rojo)
- Mínimo 3 sugerencias concretas y accionables por análisis
- Análisis completado en menos de 30 segundos

## Fuera del alcance (no incluido en el MVP)

- Carga de archivos PDF o DOCX
- Historial de análisis
- Autenticación o cuentas de usuario
- Exportación de resultados

## Autor

**Steffano** — 4Geeks Academy, Chile  
Bootcamp Data Science & Machine Learning · 2026

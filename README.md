# 🌸 Invitaciones Digitales

Proyecto de invitaciones digitales interactivas para eventos.

## Estructura

```
invitaciones-digitales/
├── index.html              ← Menú principal
├── valentina-15/
│   └── index.html          ← Invitación 15 años Valentina
├── sofia-babyshower/
│   └── index.html          ← Baby Shower Sofía
└── README.md
```

## Links en producción

- Menú: `https://invitaciones-digitales.vercel.app`
- 15 años: `https://invitaciones-digitales.vercel.app/valentina-15`
- Baby shower: `https://invitaciones-digitales.vercel.app/sofia-babyshower`

## Agregar una nueva clienta

1. Crear carpeta: `nombre-evento/`
2. Poner el archivo como `index.html` dentro
3. Agregar la tarjeta en el `index.html` raíz
4. Push a GitHub → Vercel despliega automático

## Personalización por clienta

Buscar y reemplazar en el `index.html` de cada carpeta:
- `Valentina` → nombre real
- `14 de Junio, 2025` → fecha real
- `Salón Versailles` → lugar real
- `Av. Belgrano 1250` → dirección real
- `5493814000000` → número de WhatsApp real
- `2025-06-14T20:30:00` → fecha/hora para el countdown

## Stack

- HTML + CSS + JS puro (sin frameworks)
- Web Audio API para música
- Google Maps embed para ubicación
- WhatsApp API para RSVP y confirmaciones

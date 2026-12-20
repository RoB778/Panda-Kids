# Panda Kids · Churriana de la Vega (Granada)

Web de catálogo y reserva por WhatsApp (sin pasarela de pago). Hecha por Reselia Studio.

## Ficha del cliente
- Negocio: Panda Kids, tienda de ropa infantil y mochilas personalizadas
- Estado: DEMO (pendiente de cierre)
- Plan contratado: _por definir_
- Alta / cuota: _por definir_
- Dominio: _por definir_
- Facebook: https://www.facebook.com/PandakidsChurrianadelaVega/

## Datos pendientes de confirmar con el cliente
- WhatsApp real (en la web ahora: 722 180 111, el de Reselia Studio; en su cartel parece el 618 96 73 35)
- Horario, dirección exacta y precios (los actuales son de ejemplo)
- Fotos de la ropa (ahora son ilustraciones)

## Cómo editar
- WhatsApp y nombre: constantes `WHATSAPP` y `NEGOCIO` al inicio del `<script>` de `index.html`.
- Productos: array `PRODUCTS` (campos `n`, `p` precio, `img`, `s` tallas, `pers:true` si lleva nombre).
- Imágenes en `img/`, fuentes en `fonts/`.
- Mientras sea demo lleva `noindex`; al publicar con dominio, quitar la etiqueta `robots` del `<head>`.

# Recanto Divô e Divó: prévia do site

Site estático, sem build nem dependências: HTML, CSS e JavaScript em `index.html`, fotos em `img/`.

## Rodar

    npx serve .

Ou abra `index.html` direto no navegador. Para publicar na Vercel: `npx vercel` nesta pasta.

## Onde mexer (no `<script>` do fim do arquivo)

- `R`: cômodos (nome, foto, descrição)
- Lista de distâncias: logo abaixo de `// distâncias`
- Créditos das fotos: logo abaixo de `// créditos`
- `$("#go").onclick`: monta a mensagem do pedido de reserva

Para abrir no WhatsApp, no fim dessa função:

    location.href = "https://wa.me/55DDDNUMERO?text=" + encodeURIComponent($("#tx").textContent);

## Pendências antes do site final

- WhatsApp dos anfitriões e valor da diária
- Disponibilidade real (hoje o calendário é demonstrativo)
- Fotos originais da casa e autorização dos donos para usá-las
- Confirmar os nomes dos anfitriões

## Licenças

As fotos de Ouro Preto são do Wikimedia Commons. Mantenha os créditos do rodapé.
As fotos da casa vieram do anúncio no Booking.
Fontes: Rosarivo e Albert Sans, via Google Fonts.
